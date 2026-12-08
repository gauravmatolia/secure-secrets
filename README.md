# Container Image Signing & Verification Pipeline

A DevSecOps project that secures the container supply chain. Images are **signed** with [Cosign](https://docs.sigstore.dev) at release time, and a [Kyverno](https://kyverno.io) admission policy **verifies** the signature in Kubernetes before any pod is allowed to run. Unsigned or tampered images are rejected automatically.

![Cosign](https://img.shields.io/badge/Signing-Cosign-blue)
![Kyverno](https://img.shields.io/badge/Policy-Kyverno-orange)
![Kubernetes](https://img.shields.io/badge/Cluster-kind-326CE5)
![Docker](https://img.shields.io/badge/Registry-Docker%20Hub-2496ED)

## Overview

Container tags such as `:1.0` or `:latest` are mutable. Anyone with push access to a registry can repoint a tag at a different image, and a cluster that pulls by tag cannot tell. This project closes that gap by adding a trust check to the delivery pipeline:

- **Build:** create the container image
- **Release:** push to the registry and sign the image digest with Cosign
- **Deploy:** Kyverno verifies the signature at admission time and allows or denies the pod

## Architecture

```
 Release                                           Deploy
 ┌───────────┐   ┌────────┐   ┌────────────┐   ┌─────────┐   ┌────────────┐   ┌─────────┐   ┌──────────────┐
 │ Developer │──▶│ Build  │──▶│ Docker Hub │   │ kubectl │──▶│ API Server │──▶│ Kyverno │──▶│ ALLOW / DENY │
 └───────────┘   └────────┘   └─────┬──────┘   └─────────┘   └────────────┘   └────┬────┘   └──────────────┘
                                    │                                               │
                                    └─────▶ Cosign signs digest ◀── verifies ───────┘
```

## Tech Stack

| Component | Purpose |
|---|---|
| Docker | Build and push images |
| Docker Hub | Container registry (stores images and signatures) |
| Cosign v2.4.1 | Sign and verify image digests |
| kind | Local Kubernetes cluster |
| Helm | Install Kyverno |
| Kyverno | Admission policy engine (`verifyImages`) |

## Project Structure

```
.
├── Dockerfile            # Sample nginx application image
├── cosign.pub            # Public key used to verify signatures
├── verify-policy.yaml    # Kyverno ClusterPolicy (Enforce mode)
├── good-digest.txt       # Digest of the signed image
└── README.md
```

`cosign.key` (the private key) is generated locally and must never be committed. Add it to `.gitignore`:

```gitignore
cosign.key
*.key
```

## Prerequisites

- Docker (Docker Desktop with WSL2 integration on Windows)
- `kubectl`, `kind`, `helm`, `cosign` (v2.4.1), `jq`
- A Docker Hub account and a Read & Write access token
- 8 GB RAM or more

## Getting Started

### 1. Set variables

```bash
export DHUSER=<your-dockerhub-username>
export IMG=docker.io/$DHUSER/demo-app
```

### 2. Create the cluster and install Kyverno

```bash
kind create cluster --name supplychain
kubectl wait --for=condition=Ready node/supplychain-control-plane --timeout=180s

helm repo add kyverno https://kyverno.github.io/kyverno/
helm repo update
helm install kyverno kyverno/kyverno -n kyverno --create-namespace
kubectl get pods -n kyverno      # wait until all pods are Running
```

### 3. Build and push the image

```bash
docker login -u $DHUSER
docker build -t $IMG:1.0 .
docker push $IMG:1.0

export DIGEST=$(docker inspect --format='{{index .RepoDigests 0}}' $IMG:1.0)
echo $DIGEST > good-digest.txt
```

### 4. Generate keys and sign the digest

```bash
cosign generate-key-pair
cosign sign --key cosign.key --tlog-upload=false $DIGEST
```

Always sign the digest (`@sha256:...`), not the tag.

### 5. Verify the signature

```bash
cosign verify --key cosign.pub --insecure-ignore-tlog=true $DIGEST | jq .
```

> `--tlog-upload=false` and `--insecure-ignore-tlog=true` skip the Rekor transparency log. They are used here because Rekor may be unreachable on some networks. If your network can reach `rekor.sigstore.dev`, you can omit them.

### 6. Apply the admission policy

```bash
PUBKEY=$(sed 's/^/              /' cosign.pub)
cat > verify-policy.yaml <<EOF
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: verify-image-signature
spec:
  validationFailureAction: Enforce
  background: false
  webhookTimeoutSeconds: 30
  rules:
  - name: check-cosign-signature
    match:
      any:
      - resources:
          kinds:
          - Pod
    verifyImages:
    - imageReferences:
      - "docker.io/$DHUSER/demo-app*"
      mutateDigest: true
      verifyDigest: true
      required: true
      attestors:
      - entries:
        - keys:
            publicKeys: |-
$PUBKEY
            rekor:
              ignoreTlog: true
EOF

kubectl apply -f verify-policy.yaml
kubectl get clusterpolicy
```

### 7. Simulate an attack

Overwrite the tag with a malicious image and push a separate unsigned image:

```bash
cat > Dockerfile <<'EOF'
FROM nginx:alpine
RUN echo "<h1>HACKED $(date)</h1>" > /usr/share/nginx/html/index.html
EOF

docker build --no-cache -t $IMG:1.0 .
docker push $IMG:1.0
docker tag $IMG:1.0 $IMG:unsigned
docker push $IMG:unsigned

cosign verify --key cosign.pub --insecure-ignore-tlog=true $IMG:1.0    # fails
```

### 8. Test admission control

```bash
kubectl run good --image=$(cat good-digest.txt)     # allowed
kubectl run unsigned --image=$IMG:unsigned          # denied
kubectl run tampered --image=$IMG:1.0               # denied
```

## Results

| Scenario | Image | Outcome |
|---|---|---|
| Signed digest | `demo-app@sha256:<signed>` | Allowed |
| Unsigned image | `demo-app:unsigned` | Denied by Kyverno |
| Tampered tag | `demo-app:1.0` (overwritten) | Denied by Kyverno |
| Audit mode | `demo-app:unsigned` | Allowed, violation recorded in a policy report |

Tags can be poisoned, but a digest with a valid signature cannot be forged.

### Audit mode

To roll the policy out safely, switch it to log violations without blocking:

```bash
kubectl patch clusterpolicy verify-image-signature --type merge \
  -p '{"spec":{"validationFailureAction":"Audit"}}'
kubectl get policyreport -A
```

Switch back with `"Enforce"` when ready.

## Why Cosign + Kyverno

| Criteria | Cosign | Notation | Docker Content Trust |
|---|---|---|---|
| Signature storage | Same OCI registry | Same OCI registry | Separate Notary server |
| Key options | Keys, KMS, keyless (OIDC) | Certificates / PKI | TUF keys |
| Transparency log | Yes (Rekor) | No | No |

| Criteria | Kyverno | OPA Gatekeeper |
|---|---|---|
| Policy language | YAML | Rego |
| Built-in signature verification | Yes | Needs external data |
| Mutate tag to digest | Yes | No |

## Limitations

- A signature proves origin and integrity, not that an image is free of vulnerabilities. Pair it with a scanner such as Trivy and with SBOMs.
- Private key management is the main operational risk. Use a KMS or keyless signing in production.
- The admission webhook adds latency and depends on registry availability.
- This setup ignores the transparency log, so there is no public audit record of signing events.

## Roadmap

- GitHub Actions workflow for build, scan, sign and push on every commit
- Keyless signing with OIDC identity and Rekor
- Vulnerability scanning with Trivy and SBOM generation
- Policy coverage for Deployments, StatefulSets and CronJobs

## Troubleshooting

| Problem | Fix |
|---|---|
| Policy apply times out | Wait until all Kyverno pods are Running |
| Signed image denied with a Rekor or TLS error | Add `rekor.ignoreTlog: true` to the policy, then `kubectl rollout restart deployment -n kyverno kyverno-admission-controller` |
| `UNAUTHORIZED` when signing | Run `docker login` again with a Read & Write token |
| `invalid image name ":1.0"` | `$IMG` is empty; re-export `DHUSER` and `IMG` |
| Tampered image unexpectedly allowed | Check that `docker buildx imagetools inspect $IMG:1.0` shows a digest different from `good-digest.txt` |

## Cleanup

```bash
kubectl delete pod good tampered unsigned --ignore-not-found
kind delete cluster --name supplychain
```

## References

- [Sigstore Cosign](https://docs.sigstore.dev)
- [Kyverno verifyImages](https://kyverno.io/docs/writing-policies/verify-images/)
- [Kubernetes admission controllers](https://kubernetes.io/docs/reference/access-authn-authz/admission-controllers/)
- [kind](https://kind.sigs.k8s.io)
