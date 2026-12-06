# Jenkins CI/CD Pipeline Project

This is a beginner DevOps project that demonstrates a complete CI/CD pipeline using GitHub, Jenkins, Docker, and Kubernetes.

## Workflow

```text
GitHub
   ↓
Jenkins Pipeline
   ↓
Docker Build
   ↓
Kubernetes Deployment
   ↓
Service Creation
   ↓
Deployment Validation
```

## Tools Used

- GitHub
- Jenkins
- Docker
- Kubernetes
- Python Flask

## Pipeline Stages

- Checkout source code from GitHub
- Verify Docker and Kubernetes access
- Build Docker image
- Create Kubernetes namespace
- Deploy application
- Create Kubernetes service
- Validate deployment
- Check rollout status

## Validation Commands

```bash
kubectl get deployments -n dev
kubectl get pods -n dev
kubectl get svc -n dev
kubectl rollout status deployment/flask-app -n dev
```

## Result

Successfully automated application build, deployment, and validation using Jenkins Pipeline and Kubernetes.
