---

# Keycloak GitOps with ArgoCD

This repository provides a **GitOps-based deployment setup for Keycloak** using Kubernetes, Kustomize, and ArgoCD. It enables declarative infrastructure management for deploying and managing Keycloak and its dependencies across multiple environments.

## Overview

This project follows a GitOps approach where all infrastructure and application configurations are version-controlled and automatically deployed via ArgoCD. It includes environment-specific configurations, secure secrets handling, and production-ready Kubernetes manifests for Keycloak and PostgreSQL.

## Features

* GitOps-based deployment using ArgoCD
* Multi-environment support (dev, prod)
* Keycloak identity and access management deployment
* PostgreSQL database integration
* Kubernetes-native configuration using Kustomize
* Production-grade components:

  * Horizontal Pod Autoscaling (HPA)
  * Pod Disruption Budget (PDB)
  * Network Policies
* Bootstrap automation for ArgoCD setup
* Scripted deployment utilities

## Project Structure

```
keycloak-gitops/
├── bootstrap/               # ArgoCD installation and app bootstrap
│   └── argocd-app.yaml
│
├── environments/            # Environment-specific overlays
│   ├── dev/
│   │   ├── kustomization.yaml
│   │   └── values.env
│   └── prod/
│       ├── kustomization.yaml
│       └── values.env
│
├── base/                    # Base Kubernetes manifests
│   ├── namespace.yaml
│   ├── postgres/           # PostgreSQL database layer
│   ├── keycloak/           # Keycloak application layer
│   └── kustomization.yaml
│
├── scripts/                # Automation scripts
│   ├── install-argocd.sh
│   └── deploy.sh
│
└── README.md
```

## Architecture

This setup includes:

* **Keycloak**: Identity and Access Management service
* **PostgreSQL**: Backend database for Keycloak
* **ArgoCD**: GitOps continuous delivery tool
* **Kustomize**: Environment-based configuration management

## Prerequisites

Before deploying, ensure you have:

* Kubernetes cluster (v1.20+ recommended)
* `kubectl` configured
* `kustomize` installed (optional if using kubectl built-in support)
* ArgoCD installed (can be bootstrapped via script)
* Ingress controller (for external access)

## Installation

### 1. Install ArgoCD

Run the bootstrap script:

```bash
bash scripts/install-argocd.sh
```

This will install ArgoCD into your cluster.

### 2. Deploy GitOps Application

Apply the ArgoCD application manifest:

```bash
kubectl apply -f bootstrap/argocd-app.yaml
```

This registers the Keycloak GitOps repo with ArgoCD.

### 3. Deploy via Script (Optional)

You can also manually trigger deployment:

```bash
bash scripts/deploy.sh
```

## Environments

### Development

Located in:

```
environments/dev/
```

Used for local testing and development with minimal resources.

### Production

Located in:

```
environments/prod/
```

Optimized for high availability, scaling, and security.

## Configuration

### Keycloak Configuration

Defined in:

```
base/keycloak/
```

Includes:

* Deployment settings
* Ingress configuration
* Autoscaling (HPA)
* Network policies
* Secrets for authentication

### PostgreSQL Configuration

Defined in:

```
base/postgres/
```

Includes:

* StatefulSet for database persistence
* Service configuration
* Secrets for DB credentials

## Security

This setup follows Kubernetes security best practices:

* Secrets managed via Kubernetes Secrets
* NetworkPolicies restrict internal traffic
* PodDisruptionBudget ensures availability during updates
* Separate environment configurations
* Minimal privileged access design

## Accessing Keycloak

Once deployed, Keycloak can be accessed via configured ingress:

```
https://<your-domain>
```

Default admin credentials should be defined in the environment secrets.

## Scaling

Keycloak can be scaled automatically using HPA:

```yaml
replicas: 2+
```

Or manually via Kubernetes:

```bash
kubectl scale deployment keycloak --replicas=3
```

## Scripts

### install-argocd.sh

Installs and configures ArgoCD in the Kubernetes cluster.

### deploy.sh

Applies Kustomize overlays for the selected environment.

## GitOps Workflow

1. Developer updates YAML or environment config
2. Changes are pushed to Git repository
3. ArgoCD detects changes automatically
4. Kubernetes cluster is reconciled to match desired state

## License

This project is open-source and available under the MIT License.

---

If you want, I can also:

* Add an architecture diagram (ASCII or draw.io format)
* Convert this into a Helm-based GitOps repo
* Add CI pipeline for validation (lint + kubeval + policy checks)
