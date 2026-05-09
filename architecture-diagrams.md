
# Architecture Diagrams

## Project 1: Cloud Platform on AKS

```mermaid
flowchart LR
    User[User] --> LB[Azure Load Balancer]
    LB --> SVC[Kubernetes Service]
    SVC --> POD1[Pod 1]
    SVC --> POD2[Pod 2]
    SVC --> POD3[Pod 3]
    POD1 --> APP[Containerised App]
    POD2 --> APP
    POD3 --> APP
```

## Project 2: DevOps Terraform Platform

```mermaid
flowchart LR
    Dev[Developer] --> GitHub[GitHub Repo]
    GitHub --> Actions[GitHub Actions]
    Actions --> TF[Terraform]
    TF --> Azure[Azure Infrastructure]
    Azure --> AKS[AKS Cluster]
    Actions --> Deploy[Kubernetes Deployment]
    Deploy --> AKS
```

## Project 3: AI-Ready Cloud Platform

```mermaid
flowchart LR
    AI[AI Workload] --> AKS[AKS Cluster]
    AKS --> Prom[Prometheus]
    Prom --> Grafana[Grafana Dashboard]
    Grafana --> Alerts[Alerts]
    AKS --> Logs[Azure Monitor / Logs]
```
