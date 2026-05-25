# Interview Cheat Sheet - Quick Reference

## 30-Second Elevator Pitch

> "We use a three-folder GitOps + IaC architecture. **app-charts** contains Helm charts for 40+ microservices. **argocd** contains GitOps sync definitions - it watches our Git repos and automatically deploys to EKS clusters. **IAC** contains Terraform code that provisions all AWS infrastructure - VPCs, EKS clusters, RDS databases, etc. When code is pushed, it's built into a Docker image, pushed to ACR, ArgoCD detects it, updates the values, and deploys to EKS."

---

## The Three Pillars

### 1️⃣ **app-charts/** - WHAT to deploy
```
Purpose:    Define microservice templates
Language:   HCL (Helm, Jinja2-like)
Contains:   40+ microservices with templates
Key File:   gateway/templates/_deployment.yaml
Tech:       Helm, Kubernetes resources
```

### 2️⃣ **argocd/** - WHERE & HOW to deploy
```
Purpose:    Tell ArgoCD what to sync to which clusters
Language:   YAML (ArgoCD Application CRD)
Contains:   Definitions for 4 landing zones
Key File:   argocd-apps/dev-lz/dev/cde-pgw/application-services.yaml
Tech:       ArgoCD, GitOps, Image Updater
```

### 3️⃣ **IAC/** - CREATE AWS infrastructure
```
Purpose:    Provision all AWS resources
Language:   HCL (Terraform)
Contains:   Reusable modules + environment configs
Key File:   stage.tfvars / prod.tfvars
Tech:       Terraform, AWS, S3/DynamoDB
```

---

## Quick Navigation

| I need to... | Go to | What to change |
|--------------|------|---|
| **Add a new microservice** | `app-charts/gateway/charts/` | Create new service folder |
| **Update service version** | `argocd/.../application-services.yaml` | Change `buildId` field |
| **Scale cluster nodes** | `IAC/stage.tfvars` | Change `desired_size: 2→4` |
| **Change node instance type** | `IAC/stage.tfvars` | Change `instance_types` |
| **Add RDS database** | `IAC/modules/aws/rds/` | New module config |
| **Update Kubernetes config** | `argocd/kubectl/` | Raw YAML manifests |
| **Configure monitoring** | `argocd/.../application-services.yaml` | Service.yaml addon config |
| **Drain a failing node** | Terminal | `kubectl drain <node>` |

---

## Common Interview Questions & Answers

### Q1: Explain your folder structure in 2 minutes

**Answer Template:**
> "We have three main folders working together. **app-charts** is a Helm chart library with 40+ microservices—each one is a template that can deploy any service. **argocd** contains the GitOps layer—Application definitions that tell ArgoCD: 'Take this chart, use these values, deploy to this cluster.' It watches both the app-charts repo and the argocd repo, and auto-syncs when there are changes.
>
> **IAC** is Terraform code that creates all AWS infrastructure—VPCs, EKS clusters, RDS databases, security groups. We have reusable modules for each AWS service, and environment-specific values in .tfvars files (stage, prod, etc.).
>
> The flow is: Developer commits code → Builds Docker image → ACR pushes image → ArgoCD detects new version → Updates values in argocd repo → ArgoCD syncs → Helm renders templates → Kubernetes deploys. Meanwhile, IAC creates the EKS clusters that everything runs on."

**Time Breakdown:**
- 20 seconds: Explain 3 folders
- 30 seconds: How they connect
- 10 seconds: Brief example

---

### Q2: Where would you change the Docker image version?

**Answer:**
> "Two places: Automatically in `argocd/argocd-apps/dev-lz/dev/cde-pgw/application-services.yaml`—the Image Updater detects new images in ACR and updates the `buildId` field. Or manually, if we need to roll back—we edit that same file and change the `buildId` value."

---

### Q3: How would you scale the database?

**Answer:**
> "Edit `IAC/stage.tfvars` to change RDS instance type or allocated storage, then run `terraform plan` to preview changes and `terraform apply` to apply. The state file ensures consistency, and DynamoDB locks prevent concurrent applies from conflicting."

---

### Q4: What if a worker node fails?

**Answer:**
> "The Auto Scaling Group automatically detects the unhealthy node and launches a replacement. Since we set `desired_size: 2`, it maintains that count. Pods automatically reschedule to the healthy node via Kubernetes scheduler. No manual intervention needed—it happens automatically within 2-3 minutes.
>
> If we want to force a replacement, we can increase `desired_size` to 3, wait for new node, drain the old one, then reduce back to 2."

---

### Q5: How do you handle multiple environments?

**Answer:**
> "Each environment (dev, stage, prod) has its own:
> - IAC folder with separate .tfvars files (stage.tfvars, prod.tfvars)
> - argocd folder structure (argocd-apps/dev-lz/stage/, argocd-apps/dev-lz/prod/)
> - Own EKS cluster, RDS instance, networking
> 
> This isolation prevents dev changes from affecting production. We can test in stage before deploying to prod."

---

### Q6: What's the difference between app-charts and argocd folders?

**Answer:**
> "app-charts is the template library—it says 'here's how to deploy a microservice, here's the Helm chart.' argocd is the deployment configuration—it says 'use that chart, with these specific values, deploy to this cluster.' app-charts is static/generic, argocd is specific to each environment."

---

### Q7: Where is the Terraform state stored?

**Answer:**
> "S3 bucket named `geidea-terraform-state` in region `me-central-1`. The location is specified in `backend.tf`. We also use a DynamoDB table `geidea-tf-lockid` for state locking—when someone runs `terraform apply`, it acquires a lock so nobody else can apply concurrently. This prevents conflicts and corruption. The state file is encrypted at rest."

---

### Q8: How does ArgoCD Image Updater work?

**Answer:**
> "ArgoCD Image Updater is a component that runs in the EKS cluster. It continuously monitors ACR (Azure Container Registry) for new image tags matching a regex pattern (e.g., `dev-[0-9]+\.[0-9]+`). When it finds a new image, it updates the `buildId` in the argocd values file and commits back to Git. ArgoCD then detects the change and syncs, pulling the new image. It's fully automated—developers don't need to manually update versions."

---

### Q9: What happens when you change a Terraform variable?

**Answer:**
> "1. You edit `stage.tfvars` (or prod.tfvars)
> 2. Run `terraform plan -var-file='stage.tfvars'` to see what will change
> 3. Review the changes
> 4. If good, run `terraform apply -var-file='stage.tfvars'`
> 5. Terraform makes API calls to AWS to create/update/delete resources
> 6. New state is saved to S3 encrypted
> 7. State lock is released
> 
> If it's a node group name change, it'll destroy and recreate nodes (causing downtime). If it's desired_size change, it'll scale up/down gracefully."

---

### Q10: How do you add a new microservice?

**Answer:**
> "1. Create new folder in `app-charts/gateway/charts/new-service/`
> 2. Create Chart.yaml, values.yaml, and templates/ for K8s resources
> 3. In `argocd/.../application-services.yaml`, add entries for buildId and image reference
> 4. Commit both changes
> 5. ArgoCD detects changes and syncs
> 6. New service deployed
> 
> The deployment pipeline is the same—CI builds the image, Image Updater updates the buildId, ArgoCD deploys."

---

## Technical Depth Levels

### **Level 1 - Junior/Intern** (Know this minimum)
- [ ] Three folders: app-charts, argocd, IAC
- [ ] What each folder does (WHAT, WHERE, CREATE)
- [ ] High-level flow: code → image → ArgoCD → Kubernetes
- [ ] Terraform creates EKS
- [ ] Helm charts define services

### **Level 2 - Mid-level Engineer** (Plus understand this)
- [ ] Helm template syntax basics
- [ ] ArgoCD Application CRD
- [ ] Terraform variables, modules, state
- [ ] How Image Updater works
- [ ] gitOps principles
- [ ] Multi-environment strategy

### **Level 3 - Senior Engineer** (Plus know implementation details)
- [ ] State locking mechanism
- [ ] S3 versioning and recovery
- [ ] Kubernetes networking (CNI, service discovery)
- [ ] Terraform module design patterns
- [ ] ArgoCD webhook triggers
- [ ] RBAC and security considerations
- [ ] High availability setup

---

## Talking Points by Topic

### **GitOps**
> "We use GitOps—Git is the source of truth. The desired state of infrastructure is in Git. An automated system (ArgoCD) watches Git and syncs the cluster whenever Git changes. This means all our deployments are version-controlled, auditable, and reversible."

### **Infrastructure as Code**
> "IAC with Terraform means our entire AWS infrastructure is defined in code. We can version it, share it with the team, code review it, and disaster recover it by running terraform apply again. No manual AWS console clicks."

### **Automation**
> "When a developer pushes code, the entire pipeline is automated: build → push to registry → Image Updater detects → updates our deployment config → ArgoCD syncs → pods updated. Zero manual steps."

### **Consistency**
> "Terraform lock file ensures all team members use exact same provider versions. argocd folders ensure all clusters are identical. Helm templates ensure all service deployments follow the same pattern."

### **Disaster Recovery**
> "If everything burns down, we have Git with all our code, Terraform state in S3 with versioning. We run `terraform apply` to rebuild the entire infrastructure. Services come from ACR. It's repeatable and automated."

---

## Common Mistakes to Avoid

### ❌ DON'T Say
- "Folders don't matter, everything is the same"
- "We just push YAML to Kubernetes"
- "Terraform just creates instances"
- "ArgoCD handles everything"

### ✅ DO Say
- "Each folder has a specific responsibility"
- "We use Helm templates for parameterization"
- "Terraform creates entire infrastructure including EKS"
- "ArgoCD is the deployment orchestrator, it needs the clusters (from Terraform) and charts (from app-charts)"

---

## Visual Explanation (For Whiteboard)

```
┌─────────────┐     ┌──────────────┐     ┌─────────┐
│ app-charts  │────▶│ argocd       │────▶│ EKS     │
│ (Helm       │     │ (GitOps      │     │ Cluster │
│  templates) │     │  definitions)│     │         │
└─────────────┘     └──────────────┘     └─────────┘
                           ▲                 ▲
                           │                 │
      ┌────────────────────┘      ┌──────────┘
      │                           │
      │ watches Git          uses (created by)
      │                           │
    ┌─▼────────────────────────────▼──┐
    │ IAC (Terraform)                  │
    │ Creates EKS clusters    │
    └──────────────────────────────────┘
```

---

## Pre-Interview Checklist

- [ ] Understand the three folders and their purposes
- [ ] Know the deployment flow from code to running pod
- [ ] Know the infrastructure flow from terraform to EKS
- [ ] Can explain how they connect/interact
- [ ] Know where to find key files
- [ ] Can answer 5 common questions above
- [ ] Understand terms: GitOps, Helm, ArgoCD, Terraform, EKS, ACR
- [ ] Know basic Kubernetes concepts
- [ ] Know AWS services used (VPC, EKS, RDS, S3, DynamoDB)

---

## During Interview Tips

1. **Draw a diagram** if asked to explain structure
2. **Use concrete examples**: "In dev environment, we have stage.tfvars that..."
3. **Connect the dots**: "Terraform creates EKS, app-charts defines services, argocd connects them"
4. **Show you understand the Why**: "We use GitOps because Git becomes the source of truth"
5. **Be honest if you don't know**: "I'm not sure about the exact RBAC configuration, but I understand how the overall flow works"

---

## Post-Interview: Things to Learn

After your first week, dive deeper into:
- [ ] Actual Helm template syntax
- [ ] ArgoCD webhook configuration
- [ ] Terraform module design
- [ ] Kubernetes RBAC
- [ ] CI/CD pipeline details
- [ ] Monitoring and observability setup
- [ ] Disaster recovery procedures
- [ ] Performance tuning
