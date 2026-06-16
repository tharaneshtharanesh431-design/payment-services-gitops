# Payment Service GitOps Deployment

## Architecture

GitHub
↓
GitHub Actions
↓
Amazon ECR
↓
ArgoCD (Auto Sync)
↓
Amazon EKS

## Features

- Helm Chart Deployment
- ArgoCD Auto Sync
- AWS Secrets Manager Integration
- IRSA
- ALB Ingress
- Prometheus/Grafana Monitoring

## Components

- Deployment
- Service
- ServiceAccount
- ExternalSecret
- Ingress
- ServiceMonitor
- ArgoCD Application

## Future Improvements

- HPA
- ACM TLS
- PodDisruptionBudget
- ArgoCD Image Updater
- Network Policies