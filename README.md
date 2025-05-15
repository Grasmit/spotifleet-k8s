Spotifleet

Spotifleet — A lightweight React Spotify-style player with Docker and Kubernetes (EKS) deployment scaffolding

## Project overview

This repository contains a React-based music player UI (client) integrated with build and deployment artifacts to run in Docker and deploy to Amazon EKS using Terraform. The app looks like a Spotify-style web player with components for a sidebar, song rows, player controls, and a small Redux-like state provider. The repo also includes a `Dockerfile`, Kubernetes manifest (`deployment-service.yml`), and Terraform files under `EKSCluster/` for creating an EKS cluster and related infra.

Key highlights:
- React single-page app (files in `src/`)
- Dockerfile for containerizing the app
- `deployment-service.yml` for Kubernetes deployment + service
- Terraform code under `EKSCluster/` to provision EKS (backend.tf, k8infra.tf, provider.tf)

## Quick name rationale

I named this repository "Spotifleet" — a blend of "Spotify" (player UI) and "fleet" (as in Kubernetes fleet/cluster)—which reflects the project's focus on a music player plus containerized, cluster-ready deployment.

## Contents

- `src/` — React source code (components, CSS, state provider)
- `public/` — static site assets
- `Dockerfile` — container image build
- `deployment-service.yml` — Kubernetes Deployment + Service
- `EKSCluster/` — Terraform to provision EKS (backend.tf, k8infra.tf, provider.tf)
- `package.json` — Node scripts and dependencies

## Local development (quick)

Prerequisites:
- Node.js 16+ and npm
- (optional) Docker for building images

Install and run locally:

1. Install dependencies

```bash
npm install
```

2. Start development server

```bash
npm start
```

3. Build production bundle

```bash
npm run build
```

4. Build Docker image

```bash
docker build -t spotifleet:latest .
```

## Kubernetes (local / cluster)

This repo includes `deployment-service.yml` to run a single Deployment and Service. To apply it to a cluster (local minikube / kind or a cloud EKS cluster):

```bash
# ensure kubectl is configured for the target cluster
kubectl apply -f deployment-service.yml
```

## EKS + Terraform

Under `EKSCluster/` are Terraform configs to provision an EKS cluster and related resources. Typical workflow (fill in variables and AWS credentials):

```bash
cd EKSCluster
terraform init
terraform plan
terraform apply
```

Refer to the Terraform files for required variables and hints.

## Project structure

- `src/` — UI components (Header, Sidebar, Player, Login, etc.)
- `spotify.js` — helper for Spotify API integration (if used)
- `StateProvider.js`, `reducer.js` — simple state management

## Notes about git history and authorship

Per the developer request, an initial local commit in this workspace has been created with the author/committer timestamps set to May 2025. You can verify by running `git log --pretty=fuller` after initializing the repo.

## Troubleshooting / Push to GitHub

If pushing to GitHub from your machine, you'll need to add a remote and authenticate. Example commands (replace `<REMOTE_URL>`):

```bash
git remote add origin <REMOTE_URL>
git push -u origin main
```

If you prefer SSH, add an `ssh` remote instead of HTTPS. If push fails due to authentication, follow GitHub's instructions to configure an SSH key or a personal access token (PAT) for HTTPS.

## License

Add appropriate license text here (MIT, Apache-2.0, etc.) if you want this repository public.

## Contact / Author

This README was generated and added to the project workspace programmatically. Update the Author section as desired before publishing.
# CI/CD Kubernetes Pipeline

This project demonstrates a robust CI/CD pipeline designed for Kubernetes-based applications. It incorporates security, code quality, runtime monitoring, infrastructure automation, and containerisation best practices using modern DevOps tools.

## Overview

The pipeline includes:

- **Terraform**: Automates the provisioning of an Amazon EKS cluster for Kubernetes workloads.
- **Trivy**: Ensures security by scanning file systems and container images for vulnerabilities.
- **SonarQube**: Performs static code analysis to detect bugs, vulnerabilities, and code smells.
- **Docker**: Builds and hosts containerised applications for deployment.
- **Kubernetes**: Manages and deploys containerised workloads efficiently.
- **Falco**: Monitors runtime behaviour to detect anomalies and potential security threats in Kubernetes clusters.

## Highlights

- **Infrastructure as Code**:  
  - Uses Terraform to provision an Amazon EKS cluster, ensuring consistent and repeatable infrastructure deployment.

- **Security-First Approach**:  
  - Vulnerability scanning with Trivy integrated at multiple stages of the pipeline.  
  - Runtime security monitoring with Falco to detect unauthorised or suspicious activity in the cluster.

- **Code Quality Assurance**:  
  - Ensures clean, maintainable, and reliable code using SonarQube.

- **Seamless Containerisation**:  
  - Leverages Docker for consistent and reproducible application builds.

- **Kubernetes Integration**:  
  - Deploys scalable, containerised applications using Kubernetes manifests.

## Tools and Technologies

- **Infrastructure**: Terraform, Amazon EKS, AWS  
- **CI/CD**: GitHub Actions, Jenkins, or similar tools (configurable)  
- **Security**: Trivy, Falco  
- **Code Quality**: SonarQube  
- **Containerisation**: Docker  
- **Orchestration**: Kubernetes

## Use Cases

This pipeline is ideal for:

- Automating infrastructure provisioning and application deployment in cloud-native environments.
- Enhancing security and code quality in the software development lifecycle.
- Monitoring runtime behaviour for threats and anomalies in Kubernetes clusters.
- Demonstrating DevOps expertise in CI/CD pipeline design, infrastructure automation, and runtime security.
