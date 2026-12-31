# VKS 3.7 IRSA → GCP Workload Identity Federation

Lets pods on the VKS cluster **workload-vsphere-vks1** call Google Cloud APIs in project **abc-1221212** with short-lived credentials and no static keys.

**How it works:** kube-apiserver signs ServiceAccount tokens with a configured *issuer*. GCP trusts that issuer (using an uploaded copy of the cluster's public keys), exchanges a pod's projected token at STS for a Google access token, and optionally impersonates a GCP service account.

Sources: [Google: WIF with Kubernetes](https://docs.cloud.google.com/iam/docs/workload-identity-federation-with-kubernetes), Broadcom VKS 3.7 release notes and the VKS IRSA (AWS) example, which this follows for the VKS-side setting.

## 0. Variables

Source this in every shell you use. Edit the placeholders.

```bash
# --- GCP ---
export PROJECT_ID="abc-1221212"
export PROJECT_NUMBER="$(gcloud projects describe "$PROJECT_ID" --format='value(projectNumber)')"
export POOL_ID="vks-pool"
export PROVIDER_ID="workload-vsphere-vks1"
export IAM_SA_NAME="vks-workload-sa"
export IAM_SA_EMAIL="${IAM_SA_NAME}@${PROJECT_ID}.iam.gserviceaccount.com"
export GCP_ROLE="roles/storage.objectViewer"   # role the pods need; change as needed

# --- VKS / Kubernetes ---
export CLUSTER_NAME="workload-vsphere-vks1"
export SUPERVISOR_NAMESPACE="demo1"             # vSphere namespace hosting the cluster
export ISSUER_URL="https://workload-vsphere-vks1.example.com"   # identifier only; see note below
export APP_NAMESPACE="default"                 # namespace of the workload
export KSA_NAME="gcp-workload"                 # Kubernetes ServiceAccount used by pods
```

> **Issuer URL:** GCP never fetches it, because the JWKS is uploaded in step 4. It must still be an `https://` URL, be stable, and **exactly match** the value in the cluster and in the GCP provider. Changing it later rolls the control plane and breaks existing tokens.

## 1. Prerequisites
- VKS 3.7+ with the `builtin-generic-v3.7.0` ClusterClass. The `AdvancedIssuerAndBackendConfig` feature gate must be on.
- `gcloud` authenticated with **Workload Identity Pool Admin** and **Service Account Admin** on the project, and rights to grant IAM roles.
- `kubectl` access to the Supervisor (for step 2) and to the workload cluster (steps 3+).
- Pods can reach `sts.googleapis.com` and `iamcredentials.googleapis.com` over HTTPS.

```bash
gcloud config set project "$PROJECT_ID"
gcloud services enable iam.googleapis.com cloudresourcemanager.googleapis.com \
  sts.googleapis.com iamcredentials.googleapis.com
```

## 2. VKS: set the service account issuer (Supervisor context)

### New cluster
Apply this to the Supervisor namespace. Adjust `vmClass`, `storageClass`, `version` and replicas to match your environment.

```yaml
# cluster.yaml
apiVersion: cluster.x-k8s.io/v1beta2
kind: Cluster
metadata:
  name: workload-vsphere-vks1
  namespace: demo1                # = $SUPERVISOR_NAMESPACE
spec:
  clusterNetwork:
    services:
      cidrBlocks: ["198.51.100.0/12"]
    pods:
      cidrBlocks: ["192.0.2.0/16"]
    serviceDomain: cluster.local
  topology:
    classRef:
      name: builtin-generic-v3.7.0
    version: v1.36.1+vmware.4-vkr.5      # pick a VKr available on your Supervisor
    variables:
    - name: kubernetes
      value:
        apiServerConfiguration:
          oidc:
            serviceAccountIssuerURL: "https://workload-vsphere-vks1.example.com"   # = $ISSUER_URL
    - name: vmClass
      value: best-effort-medium
    - name: storageClass
      value: vsan-default-storage-policy
    controlPlane:
      replicas: 1
    workers:
      machineDeployments:
      - class: node-pool
        name: md-0
        replicas: 2
```

```bash
kubectl apply -f cluster.yaml
kubectl get cluster "$CLUSTER_NAME" -n "$SUPERVISOR_NAMESPACE" -w     # wait for Provisioned (~10-15 min)
```

### Existing cluster
Add the same `kubernetes.apiServerConfiguration.oidc.serviceAccountIssuerURL` variable to the cluster's `spec.topology.variables`. **This rolls the control plane.** If a `kubernetes` variable already exists, merge into it instead of adding a second one.

Optional on ClusterClass 3.9.0+ (not needed for a fresh setup):
```yaml
oidc:
  serviceAccountIssuerURL: "https://workload-vsphere-vks1.example.com"
  additionalServiceAccountIssuerURLs: ["https://old-issuer.example.com"]   # accepted-only, for migration
  includeDefaultServiceAccountIssuer: true     # also accept https://kubernetes.default.svc.cluster.local
```

### Verify the flag
```bash
kubectl get kcp -n "$SUPERVISOR_NAMESPACE" -o yaml | grep -A2 service-account-issuer
```

## 3. Workload cluster: get kubeconfig and export the JWKS

```bash
kubectl get secret "${CLUSTER_NAME}-kubeconfig" -n "$SUPERVISOR_NAMESPACE" \
  -o jsonpath='{.data.value}' | base64 -d > "./${CLUSTER_NAME}.kubeconfig"
export KUBECONFIG="$PWD/${CLUSTER_NAME}.kubeconfig"

# The issuer reported by the cluster must equal $ISSUER_URL
kubectl get --raw /.well-known/openid-configuration | jq -r .issuer

# Public signing keys, uploaded to GCP in step 4
kubectl get --raw /openid/v1/jwks > cluster-jwks.json
```

> GCP does not validate `cluster-jwks.json` at upload. A stale or wrong file later fails with `Error connecting to the given credential's issuer`. **Repeat this and step 4's update command after any signing-key change or cluster rebuild.**

## 4. GCP: pool and provider

```bash
gcloud iam workload-identity-pools create "$POOL_ID" \
  --project="$PROJECT_ID" --location=global \
  --display-name="VKS clusters"

gcloud iam workload-identity-pools providers create-oidc "$PROVIDER_ID" \
  --project="$PROJECT_ID" --location=global \
  --workload-identity-pool="$POOL_ID" \
  --issuer-uri="$ISSUER_URL" \
  --jwk-json-path=cluster-jwks.json \
  --attribute-mapping="google.subject=assertion.sub,attribute.namespace=assertion['kubernetes.io']['namespace'],attribute.service_account_name=assertion['kubernetes.io']['serviceaccount']['name']" \
  --attribute-condition="assertion['kubernetes.io']['namespace'] in ['${APP_NAMESPACE}']"
```

Update the keys later:
```bash
gcloud iam workload-identity-pools providers update-oidc "$PROVIDER_ID" \
  --project="$PROJECT_ID" --location=global \
  --workload-identity-pool="$POOL_ID" \
  --jwk-json-path=cluster-jwks.json
```

Check the provider:
```bash
gcloud iam workload-identity-pools providers describe "$PROVIDER_ID" \
  --project="$PROJECT_ID" --location=global --workload-identity-pool="$POOL_ID"
```

## 5. GCP: grant access (choose ONE option)

The Kubernetes identity that GCP sees is:
`principal://iam.googleapis.com/projects/$PROJECT_NUMBER/locations/global/workloadIdentityPools/$POOL_ID/subject/system:serviceaccount:$APP_NAMESPACE:$KSA_NAME`

### Option B (recommended): impersonate a GCP service account
Works with every Google API.

```bash
gcloud iam service-accounts create "$IAM_SA_NAME" --project="$PROJECT_ID" \
  --display-name="VKS workload"

gcloud projects add-iam-policy-binding "$PROJECT_ID" \
  --member="serviceAccount:${IAM_SA_EMAIL}" \
  --role="$GCP_ROLE"

gcloud iam service-accounts add-iam-policy-binding "$IAM_SA_EMAIL" \
  --project="$PROJECT_ID" \
  --role="roles/iam.workloadIdentityUser" \
  --member="principal://iam.googleapis.com/projects/${PROJECT_NUMBER}/locations/global/workloadIdentityPools/${POOL_ID}/subject/system:serviceaccount:${APP_NAMESPACE}:${KSA_NAME}"
```

### Option A: direct resource access
No GCP service account. Not every Google service accepts federated principals directly.

```bash
gcloud projects add-iam-policy-binding "projects/${PROJECT_ID}" \
  --role="$GCP_ROLE" \
  --member="principal://iam.googleapis.com/projects/${PROJECT_NUMBER}/locations/global/workloadIdentityPools/${POOL_ID}/subject/system:serviceaccount:${APP_NAMESPACE}:${KSA_NAME}" \
  --condition=None
```

## 6. GCP: credential configuration file

```bash
# Option B (impersonation)
gcloud iam workload-identity-pools create-cred-config \
  "projects/${PROJECT_NUMBER}/locations/global/workloadIdentityPools/${POOL_ID}/providers/${PROVIDER_ID}" \
  --service-account="$IAM_SA_EMAIL" \
  --credential-source-file=/var/run/service-account/token \
  --credential-source-type=text \
  --output-file=credential-configuration.json

# Option A (direct): same command WITHOUT --service-account
```

The file contains no secrets.

## 7. Workload cluster: ServiceAccount, ConfigMap, test pod
Run with `KUBECONFIG` pointing at the workload cluster.

```bash
kubectl create serviceaccount "$KSA_NAME" -n "$APP_NAMESPACE"

kubectl create configmap gcp-wif-credential-config \
  -n "$APP_NAMESPACE" --from-file=credential-configuration.json
```

```yaml
# test-pod.yaml  (replace PROJECT_NUMBER with the output of: echo $PROJECT_NUMBER)
apiVersion: v1
kind: Pod
metadata:
  name: gcp-wif-test
  namespace: default             # = $APP_NAMESPACE
spec:
  serviceAccountName: gcp-workload   # = $KSA_NAME
  containers:
  - name: gcloud
    image: google/cloud-sdk:alpine
    command: ["/bin/sh", "-c", "gcloud auth login --cred-file=$GOOGLE_APPLICATION_CREDENTIALS && gcloud auth list && sleep 3600"]
    env:
    - name: GOOGLE_APPLICATION_CREDENTIALS
      value: /etc/workload-identity/credential-configuration.json
    volumeMounts:
    - name: token
      mountPath: /var/run/service-account
      readOnly: true
    - name: wif-config
      mountPath: /etc/workload-identity
      readOnly: true
  volumes:
  - name: token
    projected:
      sources:
      - serviceAccountToken:
          audience: https://iam.googleapis.com/projects/PROJECT_NUMBER/locations/global/workloadIdentityPools/vks-pool/providers/workload-vsphere-vks1
          expirationSeconds: 3600
          path: token
  - name: wif-config
    configMap:
      name: gcp-wif-credential-config
```

```bash
sed "s/PROJECT_NUMBER/${PROJECT_NUMBER}/" test-pod.yaml | kubectl apply -f -
kubectl wait --for=condition=Ready pod/gcp-wif-test -n "$APP_NAMESPACE" --timeout=120s
```

For your own apps, use the same `volumes`, `volumeMounts` and `GOOGLE_APPLICATION_CREDENTIALS` env. Google client libraries pick up the credential file automatically.

## 8. Verify

```bash
kubectl exec gcp-wif-test -n "$APP_NAMESPACE" -- gcloud auth print-access-token | cut -c1-20
kubectl exec gcp-wif-test -n "$APP_NAMESPACE" -- gcloud storage buckets list --project="$PROJECT_ID"   # needs a suitable role
```

Compare the token's issuer and key ID with what GCP has:
```bash
TOKEN=$(kubectl exec gcp-wif-test -n "$APP_NAMESPACE" -- cat /var/run/service-account/token)
echo "$TOKEN" | cut -d. -f2 | base64 -d 2>/dev/null | jq '{iss, aud, sub}'
echo "$TOKEN" | cut -d. -f1 | base64 -d 2>/dev/null | jq .kid
jq '.keys[].kid' cluster-jwks.json
```

## 9. Troubleshooting

| Symptom | Likely cause / fix |
|---|---|
| `Error connecting to the given credential's issuer` | JWKS stale or malformed. Redo step 3 and the step 4 update command. |
| `The audience in ID Token ... does not match` | Pod token `audience` is not exactly the provider resource URL. |
| `Invalid issuer` / issuer mismatch | `--issuer-uri` ≠ token `iss`. All three must match: cluster variable, `kubectl get --raw` output, GCP provider. |
| `Permission 'iam.serviceAccounts.getAccessToken' denied` | Missing `roles/iam.workloadIdentityUser` binding, or `$APP_NAMESPACE` / `$KSA_NAME` differ from what the pod runs as. |
| Token rejected by attribute condition | The pod's namespace is not in the provider's `--attribute-condition`. |
| `kid` in token not in `cluster-jwks.json` | Keys rotated or the cluster was rebuilt. Re-export and update the provider. |
| Issuer flag missing in `kubectl get kcp` | Variable not applied. Check `kubernetes.apiServerConfiguration.oidc` and the feature gate. |

## 10. Cleanup

```bash
kubectl delete pod gcp-wif-test -n "$APP_NAMESPACE"
gcloud iam service-accounts delete "$IAM_SA_EMAIL" --project="$PROJECT_ID"
gcloud iam workload-identity-pools providers delete "$PROVIDER_ID" \
  --project="$PROJECT_ID" --location=global --workload-identity-pool="$POOL_ID"
gcloud iam workload-identity-pools delete "$POOL_ID" --project="$PROJECT_ID" --location=global
```
