# Day 23 – Azure Pipeline to AKS

## Overview

Built a two-stage Azure DevOps pipeline that builds a Spring Boot application, packages it as a Docker image, pushes it to Azure Container Registry (ACR) and deploys it to Azure Kubernetes Service (AKS). The application was reachable from the internet through an Azure load balancer.

This day also covered the tracker's troubleshooting drill: AKS failing to pull an image from a private ACR (`ErrImagePull`).

## Technology Stack

| Technology | Purpose |
|---|---|
| Azure Repos | Source code and Kubernetes manifest |
| Azure Pipelines | CI/CD automation (multi-stage YAML) |
| Maven + Java 21 | Build and package the Spring Boot application |
| Docker | Package the application as an image |
| Azure Container Registry (ACR) | Private image registry |
| Azure Kubernetes Service (AKS) | Managed Kubernetes cluster |
| kubectl | Inspect and troubleshoot the cluster |
| Azure CLI (az) | Create and configure Azure resources |

## Architecture

```text
Azure Repos (main)
       |
       | push triggers pipeline
       v
Azure Pipelines
       |
       |-- Stage 1: Build
       |     - mvn -B clean package
       |     - Docker@2 buildAndPush  ->  ACR (day22cr.azurecr.io/demo-app:<BuildId>)
       |
       |-- Stage 2: Deploy
             - KubernetesManifest@1 applies k8s/deployment.yml
                    |
                    v
                  AKS (aks-day23)
                    |
                    v
             Deployment (1 pod)  <--pull image--  ACR
                    |
                    v
             LoadBalancer Service -> public IP -> browser
```

## Azure Resources

| Resource | Name | Details |
|---|---|---|
| Resource group | rg-day23 | Container for all lab resources, deleted at the end |
| Container registry | day22cr | Basic SKU, centralindia |
| AKS cluster | aks-day23 | 1 node, Standard_B2s_v2, centralindia |

Commands used:

```bash
az group create --name rg-day23 --location centralindia
az acr create --resource-group rg-day23 --name day22cr --sku Basic
az aks create --resource-group rg-day23 --name aks-day23 --node-count 1 --node-vm-size Standard_B2s_v2 --generate-ssh-keys
az aks get-credentials --resource-group rg-day23 --name aks-day23
kubectl get nodes
```

- `resource group`: a folder for related Azure resources; deleting it deletes everything inside.
- `--node-vm-size`: the machine size of the worker node.
- `get-credentials`: saves the cluster login into kubeconfig so kubectl can use it.

## Pipeline (azure-pipelines.yml)

```yaml
trigger:
  - main

variables:
  imageRepo: demo-app
  acrLoginServer: day22cr.azurecr.io
  tag: $(Build.BuildId)

stages:
  - stage: Build
    jobs:
      - job: BuildAndPush
        pool:
          vmImage: ubuntu-latest
        steps:
          - script: mvn -B clean package
            displayName: Build jar
            env:
              JAVA_HOME: $(JAVA_HOME_21_X64)
          - task: Docker@2
            displayName: Build and push image
            inputs:
              command: buildAndPush
              containerRegistry: acr-connection
              repository: $(imageRepo)
              Dockerfile: Dockerfile
              tags: $(tag)

  - stage: Deploy
    dependsOn: Build
    jobs:
      - job: DeployToAks
        pool:
          vmImage: ubuntu-latest
        steps:
          - task: KubernetesManifest@1
            displayName: Deploy to AKS
            inputs:
              action: deploy
              connectionType: kubernetesServiceConnection
              kubernetesServiceConnection: aks-connection
              namespace: default
              manifests: k8s/deployment.yml
              containers: $(acrLoginServer)/$(imageRepo):$(tag)
```

Key points:
- The image tag is `$(Build.BuildId)`, so every image is traceable to the exact pipeline run that built it. `latest` was avoided on purpose.
- `dependsOn: Build` means nothing is deployed unless the Build stage succeeds.
- The `containers:` input replaces the image line in the manifest with the exact tag built in the same run.

## Kubernetes Manifest (k8s/deployment.yml)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: demo-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: demo-app
  template:
    metadata:
      labels:
        app: demo-app
    spec:
      containers:
        - name: demo-app
          image: day22cr.azurecr.io/demo-app
          ports:
            - containerPort: 8080
---
apiVersion: v1
kind: Service
metadata:
  name: demo-app
spec:
  type: LoadBalancer
  selector:
    app: demo-app
  ports:
    - port: 80
      targetPort: 8080
```

- `Deployment`: keeps the requested number of pods running and restarts them if they crash.
- `Service` of type `LoadBalancer`: asks Azure for a public IP; port 80 is forwarded to port 8080 in the pod.

## Service Connections

| Name | Type | Purpose |
|---|---|---|
| acr-connection | Docker Registry (Others) | Lets the pipeline push images to ACR using [service principal with AcrPush role / registry admin credentials] instead of passwords in YAML |
| aks-connection | Kubernetes (KubeConfig) | Lets the pipeline deploy to AKS |

The standard Azure-subscription options in the service connection form failed in this organization (empty-field errors and "No registries found"), because the Azure DevOps organization could not see the Azure subscription. The manual registry and KubeConfig methods worked instead.

## Troubleshooting Drill: AKS Cannot Pull from ACR

**Symptom:** The Deploy stage was green, but the pod showed `ErrImagePull`.

```text
NAME                        READY   STATUS         RESTARTS   AGE
demo-app-7f65cc484d-wgxwm   0/1     ErrImagePull   0          11s
```

**Cause:** ACR is private. The pipeline could push because it has its own login, but the AKS cluster had no permission to download images. The pipeline's Deploy step only tells Kubernetes what is wanted, so it succeeds even when the pod cannot start.

**Fix:** Give the cluster identity the AcrPull role on the registry:

```bash
az aks update --resource-group rg-day23 --name aks-day23 --attach-acr day22cr
az aks check-acr --resource-group rg-day23 --name aks-day23 --acr day22cr.azurecr.io
kubectl rollout restart deployment/demo-app
kubectl get pods
```

- `--attach-acr`: grants the cluster AcrPull (read-only) on the registry.
- `check-acr`: verifies the cluster can reach and pull from the registry.
- `rollout restart`: recreates the pod so it retries the pull immediately.

**Result:** The pod reached `Running`.

## Other Issues Fixed

| Issue | Cause | Fix |
|---|---|---|
| `MissingSubscriptionRegistration` for Microsoft.ContainerRegistry | New subscription had resource providers switched off | `az provider register --namespace Microsoft.ContainerRegistry` (and ContainerService, Compute, Network) |
| `Standard_B2s` not allowed in centralindia | Free subscription offers a restricted list of VM sizes | Read the allowed list in the error and used Standard_B2s_v2 |
| `unrecognized arguments: \` | Used a Bash line continuation in PowerShell | Put the command on one line |
| Service connection errors (`endpoint.Authorization.Scheme`, `endpoint.Name`, "No registries found") | Form could not read the Azure subscription, and the name field was empty | Typed the connection name manually and used the manual "Others" registry method and KubeConfig |
| `No resources found in default namespace` | The Deploy stage was missing from the saved pipeline YAML, so nothing was deployed | Saved the complete two-stage YAML to main and re-ran |

## Verification

- The Build and Deploy stages both ran green.
- The image `demo-app` appeared in ACR with a numeric tag from the build ID.
- `kubectl get pods` showed the pod `Running` after the fix.
- `kubectl get service demo-app` showed a public `EXTERNAL-IP`.
- Opening the IP in a browser returned the Spring Boot Whitelabel Error Page (404). This is expected because the application has no route at `/`, and it confirms the application is running and reachable from the internet.

## AKS vs GKE vs EKS

| | AKS | GKE | EKS |
|---|---|---|---|
| Authentication | Microsoft Entra ID and managed identities | Google IAM and Workload Identity | AWS IAM mapped into the cluster |
| Ingress | Managed add-ons (application routing, Application Gateway) | Built-in Google load balancer Ingress | AWS Load Balancer Controller, installed by the user |
| Registry pull | Role assignment on ACR (`--attach-acr`) | IAM permission on Artifact Registry | IAM policy on the node role for ECR |

## Key Learnings

1. A multi-stage YAML pipeline separates build from deploy, and `dependsOn` controls the order.
2. Tagging images with the build ID makes every deployment traceable.
3. A green deploy stage does not mean a running application. Always check the pods.
4. A private registry needs two separate permissions: one for the pipeline to push and one for the cluster to pull.
5. Service connections keep credentials out of YAML and Git.
6. New Azure subscriptions need resource providers registered and have limited VM sizes.
7. Credentials that give broad control (kubeconfig, registry admin) must be kept out of repos and chat, and deleted after the lab.

## Security Notes

- No passwords or kubeconfig content were committed to the repository.
- The registry login was limited in scope (push and pull on one registry) [or: admin user enabled temporarily and then disabled].
- The AKS cluster and registry were deleted after the lab to avoid cost and to close the public endpoint.

## Cleanup

```bash
az aks stop ...   # not used
az group delete --name rg-day23 --yes --no-wait
```

The resource group (cluster, registry, public IP) and the service connections `acr-connection` and `aks-connection` were removed after collecting proof.

## Proof of Work

- Pipeline run with Build and Deploy stages green
- Image `demo-app` in ACR with its tag
- `kubectl describe pod` showing the pull error (`ErrImagePull`)
- `kubectl get pods` showing `Running` after `--attach-acr`
- Browser response from the LoadBalancer public IP
