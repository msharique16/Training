
# Mock Interview Round: Cloud & Platform Architect

## Round 1: Introduction
### Q1. Tell me about yourself.
Model answer:
I am a Cloud and Platform Architect with over 15 years of experience across infrastructure transformation, hybrid cloud, VMware, Azure, banking, automotive, and enterprise environments. Recently, I have focused on Kubernetes, Terraform, DevOps automation, and AI-ready infrastructure so I can help organisations modernise platforms, improve resilience, and accelerate delivery.

## Round 2: Architecture
### Q2. Design a scalable platform for a banking application.
Expected answer structure:
- Multi-tier architecture
- AKS or VM-based decision
- Network segmentation
- Identity and RBAC
- Secrets management
- Monitoring and alerting
- Disaster recovery
- Compliance and auditability

## Round 3: Kubernetes
### Q3. What happens when a Kubernetes pod fails?
Answer:
The ReplicaSet controller detects that the desired replica count is not met and schedules a replacement pod. Kubernetes provides self-healing through controllers, health probes, and rescheduling.

### Q4. How would you secure an AKS cluster?
Answer:
Use Azure AD integration, RBAC, network policies, private cluster, Azure Key Vault integration, image scanning, least privilege access, and logging through Azure Monitor.

## Round 4: Terraform and DevOps
### Q5. Why use Terraform?
Answer:
Terraform provides repeatable, version-controlled Infrastructure as Code. It reduces manual configuration, supports review through pull requests, and helps maintain consistent environments.

### Q6. Explain your CI/CD pipeline.
Answer:
Code commit triggers build, validation, image creation, security checks, push to registry, deployment to AKS, and post-deployment monitoring.

## Round 5: Leadership Scenario
### Q7. A production platform has repeated performance issues. What do you do?
Answer:
First stabilise by checking monitoring, logs, resource utilisation, and recent changes. Then identify bottlenecks, apply short-term mitigation, communicate with stakeholders, perform root cause analysis, and implement preventive changes such as autoscaling, capacity planning, and alerting.

## Questions to Ask Interviewer
- What stage is the organisation at in its platform engineering journey?
- Are you standardising around AKS, EKS, OpenShift, or multi-cloud?
- How mature is your Infrastructure as Code and CI/CD adoption?
- What are the biggest platform reliability challenges today?
