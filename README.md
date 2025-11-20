# demo-image-secure

This repository demonstrates three core Kubernetes governance controls using **Kyverno**:

1. **Golden Image Enforcement** – restrict workloads to approved container images  
2. **GCP-Style Secure Tags** – require and propagate metadata labels  
3. **Resource Requirements** – enforce CPU/memory requests & limits  

All policies are stored under `policies/`, and all demo workloads are under `apps/`.  

---

## Repository Structure

```
demo-image-secure/
  apps/
    ns-image-demo.yaml
    bad-image.yaml
    good-image.yaml

    ns-gcp-demo-good.yaml
    ns-gcp-demo-bad.yaml
    deploy-gcp-demo-no-labels.yaml

    deploy-no-resources.yaml
    deploy-with-resources.yaml

  policies/
    allowed-image-repos.yaml
    require-gcp-secure-tags.yaml
    copy-namespace-gcp-tags.yaml
    require-pod-requests-limits.yaml
```

---

## Getting Started

You can run this demo on any Kubernetes environment.  
Below is an example using **kind**, but any cluster works.

### Create a local kind cluster

```bash
kind create cluster --name image-secure-demo
kubectl cluster-info
```

### Install Kyverno 

```bash
helm repo add kyverno https://kyverno.github.io/kyverno/
helm repo update

helm install kyverno kyverno/kyverno   --namespace kyverno   --create-namespace
```

---

# Step 1 — Golden Image Enforcement (GHCR)

Restrict workloads to approved “golden images” under:

```
ghcr.io/nirmata/demo-image-secure/golden-*
```

### Apply the policy

```bash
kubectl apply -f policies/allowed-image-repos.yaml
```

### Demo resources

#### 1. Create namespace

```bash
kubectl apply -f apps/ns-image-demo.yaml
```

#### 2. Bad image (Docker Hub)

```bash
kubectl apply -f apps/bad-image.yaml
```

**Expected:** Denied by Kyverno.

#### 3. Good golden image

```bash
kubectl apply -f apps/good-image.yaml
kubectl get pods -n image-policy-demo
```

**Expected:** Admitted and running.

---

# Step 2 — GCP-Style Secure Tags

Enforce and propagate the following labels:

```
gcp.secure-tags.io/environment
gcp.secure-tags.io/data-classification
gcp.secure-tags.io/owner
```

### Apply policies

```bash
kubectl apply -f policies/require-gcp-secure-tags.yaml
kubectl apply -f policies/copy-namespace-gcp-tags.yaml
```

### Demo resources

#### 1. Non-compliant namespace

```bash
kubectl apply -f apps/ns-gcp-demo-bad.yaml
```

**Expected:** Denied.

#### 2. Compliant namespace

```bash
kubectl apply -f apps/ns-gcp-demo-good.yaml
kubectl get ns gcp-demo --show-labels
```

#### 3. Deployment missing labels (Kyverno will patch them)

```bash
kubectl apply -f apps/deploy-gcp-demo-no-labels.yaml
```

#### 4. Verify mutation

```bash
kubectl get deploy gcp-demo-app -n gcp-demo -o jsonpath='{.metadata.labels}{"\n"}'
```

**Expected:** Labels copied from namespace.

---

# Step 3 — Require CPU/Memory Requests & Limits

Enforce CPU/memory requests & limits for all containers.

### Apply the policy

```bash
kubectl apply -f policies/require-pod-requests-limits.yaml
```

### Demo resources

#### 1. Non-compliant workload

```bash
kubectl apply -f apps/deploy-no-resources.yaml
```

**Expected:** Denied.

#### 2. Compliant workload

```bash
kubectl apply -f apps/deploy-with-resources.yaml
kubectl get pods -n gcp-demo
```

**Expected:** Admitted and running.

---

# Cleanup

```bash
kind delete cluster --name image-secure-demo
```

---