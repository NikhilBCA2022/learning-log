# Day 23 – Azure Pipeline to AKS

## Overview
Built a two-stage Azure DevOps pipeline that builds a Spring Boot Docker image, pushes it to Azure Container Registry (ACR) and deploys it to Azure Kubernetes Service (AKS).

## Architecture
Azure Repos -> Azure Pipelines (Build stage: Maven + Docker@2) -> ACR -> Azure Pipelines (Deploy stage: KubernetesManifest@1) -> AKS -> LoadBalancer public IP

## Implementation
- Created resource group rg-day23, ACR day22cr (Basic) and AKS aks-day23 (1 node, Standard_B2s_v2) in centralindia.
- Pipeline stages: Build (mvn package, docker build and push, tag = Build.BuildId) and Deploy (apply k8s/deployment.yml with the new image tag).
- Kubernetes manifest: Deployment (1 replica, port 8080) and a LoadBalancer Service (80 -> 8080).
- Service connections: acr-connection ([method you used]) and aks-connection (KubeConfig).

## Troubleshooting
1. MissingSubscriptionRegistration: new subscription had Microsoft.ContainerRegistry (and related providers) unregistered. Fixed with az provider register.
2. VM size not allowed: Standard_B2s blocked in centralindia. Read the allowed-size list in the error and used Standard_B2s_v2.
3. Service connection form errors (empty endpoint fields) and "No registries found": the Azure DevOps organization could not see the subscription. Used the Docker Registry "Others" type with [service principal / admin credentials] instead.
4. Deploy stage missing: pipeline YAML had not been saved with the stage. Fixed and re-ran.
5. ErrImagePull (the tracker drill): AKS had no permission to pull from private ACR. Fixed with az aks update --attach-acr (AcrPull role), verified with az aks check-acr, then kubectl rollout restart.

## Result
Pod Running on AKS. The app answered on the LoadBalancer public IP with Spring Boot's 404 Whitelabel page, which is expected because the app has no route at "/".

## AKS vs GKE vs EKS
[paste your checked table]

## Cleanup
Deleted the resource group and service connections after the lab to avoid cost.
