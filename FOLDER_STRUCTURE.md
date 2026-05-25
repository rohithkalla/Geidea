# Complete Folder Structure - Interview Guide

## Overview
This project implements a **GitOps CI/CD pipeline** with **Infrastructure as Code (IaC)** and **Kubernetes Helm Charts**.

Three main folders work together:
1. **app-charts** - Helm charts for microservices
2. **argocd** - ArgoCD applications and configurations
3. **IAC** - Terraform for AWS infrastructure

---

## 📁 FOLDER STRUCTURE

```
d:\argocd\
├── app-charts/                    # Helm Charts (Kubernetes resources)
│   ├── azure-pipelines.yml        # Build pipeline for container images
│   ├── README.md
│   ├── gateway/
│   │   ├── Chart.yaml             # Helm chart metadata
│   │   ├── requirements.yaml      # Chart dependencies
│   │   ├── charts/                # Microservice charts (40+ services)
│   │   │   ├── account-service/
│   │   │   ├── analytics-service/
│   │   │   ├── api-gateway-nginx/
│   │   │   ├── checkout-service/
│   │   │   ├── config-service/
│   │   │   ├── customer-service/
│   │   │   ├── device-service/
│   │   │   ├── merchant-service/
│   │   │   └── ... (30+ more services)
│   │   │
│   │   └── templates/             # Helm templates
│   │       ├── _deployment.yaml   # Template for creating pods
│   │       ├── _service.yaml      # Kubernetes services
│   │       ├── _vault.yaml        # Vault integration
│   │       ├── _migrations.yaml   # Database migrations
│   │       ├── _nginx.yaml        # NGINX config templates
│   │       └── docker-registry-credential-secret.yaml
│   │
│   └── values/                    # Default values for Helm
│
├── argocd/                        # GitOps Configuration & Deployments
│   ├── README.md
│   ├── argocd-apps/               # ArgoCD Application definitions
│   │   ├── dev-lz/                # Development Landing Zone
│   │   │   ├── dev-super-app.yaml
│   │   │   ├── dev/               # Dev environment
│   │   │   │   ├── cde-apps.yaml
│   │   │   │   ├── cde-pgw/       # Payment Gateway apps
│   │   │   │   │   ├── application-services.yaml  ← KEY FILE
│   │   │   │   │   ├── awslbcontroller.yaml
│   │   │   │   │   ├── istio-base.yaml
│   │   │   │   │   ├── kube-prometheus-stack.yaml
│   │   │   │   │   └── ... (20+ more configs)
│   │   │   │   ├── cde-gsdk/
│   │   │   │   ├── dmz/
│   │   │   │   ├── common/
│   │   │   │   └── ncde/
│   │   │   │
│   │   │   ├── sharedservices/
│   │   │   ├── test/
│   │   │   ├── uae-dev/
│   │   │   └── uae-test/
│   │   │
│   │   ├── egy-lz/                # Egypt Landing Zone
│   │   │   ├── dr/ (Disaster Recovery)
│   │   │   └── prod/              # Production
│   │   │
│   │   ├── ksa-lz/                # KSA Landing Zone
│   │   │   ├── dr/
│   │   │   ├── prod/
│   │   │   └── stage/
│   │   │
│   │   └── uae-lz/                # UAE Landing Zone
│   │       ├── prod/
│   │       └── stage/
│   │
│   ├── charts/                    # Helm charts for internal tools
│   │   ├── delete-evicted-pods-cronjob/
│   │   ├── kong-preq/
│   │   ├── microservice-data-repo-updates/
│   │   ├── microservice-opa-repo-updater/
│   │   └── vault-roles-updates/
│   │
│   ├── dev-lz/                    # Dev Landing Zone configs
│   │   ├── dev/
│   │   ├── sharedservices/
│   │   ├── test/
│   │   ├── uae-dev/
│   │   └── uae-test/
│   │
│   ├── egy-lz/                    # Egypt Landing Zone configs
│   │   ├── dr/
│   │   └── prod/
│   │
│   ├── ksa-lz/                    # KSA Landing Zone configs
│   │   ├── dr/
│   │   ├── prod/
│   │   └── stage/
│   │
│   ├── kubectl/                   # Raw Kubernetes manifests
│   │   ├── dev-lz/
│   │   ├── egy-lz/
│   │   ├── ksa-lz/
│   │   └── uae-lz/
│   │       ├── prod/
│   │       │   ├── common/
│   │       │   ├── cde/
│   │       │   └── gstore/
│   │       └── stage/
│   │
│   └── README.md
│
└── IAC/                           # Infrastructure as Code (Terraform)
    ├── .azure/                    # Azure configuration
    ├── .git/                      # Git repository
    ├── .terraform.lock.hcl        # Provider version lock file
    ├── .tflint.hcl                # Terraform linter config
    ├── azure-pipelines/
    │   └── stage.yaml             # Terraform CI/CD pipeline
    ├── backend.tf                 # S3 state backend config
    ├── main.tf                    # Main Terraform configuration
    ├── variable.tf                # Variable definitions
    ├── output.tf                  # Output definitions
    │
    ├── modules/aws/               # Reusable Terraform modules
    │   ├── vpc/                   # VPC networking
    │   ├── eks/                   # EKS Kubernetes clusters
    │   ├── rds/                   # RDS databases
    │   ├── rds-aurora/            # Aurora serverless
    │   ├── rds-proxy/             # Database connection pooling
    │   ├── ecr/                   # Container registry
    │   ├── elasticache/           # Redis/Memcached
    │   ├── security-group/        # Network security
    │   ├── iam/                   # IAM roles/policies
    │   ├── loadbalancer/          # Load balancers
    │   ├── route53/               # DNS management
    │   ├── transit-gateway/       # VPC connectivity
    │   ├── key-pair/              # SSH keys
    │   ├── amazonmq-broker/       # Message brokers
    │   ├── certificate-authority/ # CA certificates
    │   ├── gwlb/                  # Gateway load balancers
    │   └── fsx/                   # File storage
    │
    ├── env/uae/                   # UAE environment configs
    │   ├── network/               # Network infrastructure
    │   │   ├── network/
    │   │   │   ├── vpc/
    │   │   │   ├── tgw/           # Transit Gateway
    │   │   │   └── gwlb/          # Gateway LB
    │   │   └── ...
    │   ├── stage/                 # Staging environment
    │   │   ├── stage.tfvars       # Staging values
    │   │   ├── variable.tf
    │   │   ├── eks.tf
    │   │   ├── rds.tf
    │   │   └── security-groups.tf
    │   ├── prod/                  # Production environment
    │   │   ├── prod.tfvars        # Production values
    │   │   └── ... (similar structure)
    │   └── shared_services/       # Shared resources
    │       ├── shared-services.tfvars
    │       └── ...
    │
    ├── stage/                     # Stage environment root
    │   ├── stage.tfvars           # Staging config
    │   ├── eks.tf                 # EKS definition
    │   ├── rds.tf                 # RDS definition
    │   └── ...
    │
    ├── script/                    # Helper scripts
    │   ├── init-backend.sh        # Initialize S3 backend
    │   ├── route53_profile.sh     # DNS configuration
    │   └── readme.txt
    │
    ├── stage.tfvars               # Stage environment variables
    ├── prod.tfvars                # Prod environment variables
    ├── network.tfvars             # Network variables
    ├── shared-services.tfvars     # Shared services variables
    └── README.md
```

---

## 📋 FOLDER PURPOSES - Interview Explanation

### **1. app-charts/ - Kubernetes Helm Charts**

**Purpose:** Define WHAT to deploy (Kubernetes resource templates)

**Key Files:**
- `gateway/Chart.yaml` - Main chart definition
- `gateway/charts/` - 40+ microservice definitions
- `gateway/templates/` - Reusable templates for:
  - Pod deployments
  - Services
  - ConfigMaps
  - Secrets
  - Ingress rules

**Interview Talking Points:**
> "app-charts contains Helm charts that define all Kubernetes resources. The gateway chart uses templates like `_deployment.yaml` which takes parameters from values files and generates Kubernetes deployment manifests. We have 40+ microservices defined here - from auth services to payment services."

**Tech Needed to Explain:**
- Helm charts basics
- How templates work (Jinja2-like syntax)
- Values vs templates

---

### **2. argocd/ - GitOps Configuration**

**Purpose:** WHERE and HOW to deploy (ArgoCD sync configurations)

**Key Structure:**
```
argocd-apps/
├── dev-lz/          # Development Landing Zone
├── ksa-lz/          # Saudi Arabia Landing Zone
├── egy-lz/          # Egypt Landing Zone
└── uae-lz/          # UAE Landing Zone
```

**Key Files:**
- `argocd-apps/dev-lz/dev/cde-pgw/application-services.yaml`
  - ArgoCD Application definition
  - References `app-charts` repo
  - References values from `argocd` repo
  - Specifies target EKS cluster

**File Structure in Landing Zones:**
```
Each landing zone has:
- Network infrastructure configs
- EKS cluster definitions
- Database configs
- Security group rules
- ArgoCD application definitions
```

**Interview Talking Points:**
> "The argocd folder contains ArgoCD Application definitions for each environment. Each landing zone (dev, prod, stage) has its own folder. The Application definition specifies: where the Helm chart is (app-charts repo), what values to use (argocd repo), and which EKS cluster to deploy to. ArgoCD watches Git for changes and automatically syncs to Kubernetes."

**Tech Needed to Explain:**
- GitOps concept
- ArgoCD Application CRD
- Multi-environment deployments
- How ArgoCD Image Updater updates images

---

### **3. IAC/ - Infrastructure as Code (Terraform)**

**Purpose:** Create and manage AWS infrastructure (VPCs, EKS, RDS, etc.)

**Key Structure:**
```
IAC/
├── main.tf              # Orchestration
├── modules/aws/         # Reusable modules
├── env/uae/             # Environment configs
├── stage.tfvars         # Staging values
├── prod.tfvars          # Production values
└── backend.tf           # S3 state storage
```

**Key Modules:**
- `vpc/` - Virtual Private Cloud networking
- `eks/` - Kubernetes clusters (5 clusters in our setup)
- `rds/` - PostgreSQL/MySQL databases
- `security-group/` - Network firewall rules
- `route53/` - DNS

**Environment-Specific:**
- `stage.tfvars` - Staging configs (2 node clusters, smaller instances)
- `prod.tfvars` - Production configs (larger clusters, multi-AZ)
- `network.tfvars` - Network topology (VPCs, Transit Gateway)

**Interview Talking Points:**
> "IAC builds all AWS infrastructure using Terraform. We have reusable modules for VPC, EKS, RDS, etc. Each environment (stage, prod, dev) has its own .tfvars file with configuration. For example, stage has `desired_size: 2` for nodes, while prod might have more. Terraform state is stored in S3 with DynamoDB locks to prevent conflicts. The state file tracks everything created - if a resource is deleted manually in AWS, Terraform will recreate it."

**Tech Needed to Explain:**
- Terraform basics (HCL syntax)
- Providers and modules
- State management
- Variables and outputs
- How workspaces work

---

## 🔄 How They Work Together

### **Deployment Flow:**

```
1. Developer commits code to Azure Git
   ↓
2. CI/CD builds Docker image → pushes to ACR (geidea.azurecr.io)
   ↓
3. ArgoCD Image Updater detects new image
   ↓
4. Updates buildId in argocd/ values file → commits to Git
   ↓
5. ArgoCD detects change in argocd/ repo
   ↓
6. ArgoCD pulls:
   - Helm chart from app-charts/ repo
   - Values from argocd/ repo
   ↓
7. Helm renders manifests (template + values = YAML)
   ↓
8. ArgoCD applies YAML to EKS cluster
   ↓
9. Kubernetes creates pods from image in ACR
```

### **Infrastructure Flow:**

```
1. DevOps edits IAC/stage.tfvars
   ↓
2. Commits to Git
   ↓
3. Azure Pipeline runs:
   - terraform init (downloads modules, connects to S3)
   - terraform plan (shows changes)
   - Manual approval
   - terraform apply (creates/updates AWS resources)
   ↓
4. Terraform state saved to S3
   ↓
5. AWS resources created/updated (VPCs, EKS, RDS, etc.)
```

---

## 📊 Quick Reference - What Goes Where

| Task | Folder | File | Example |
|------|--------|------|---------|
| Add new microservice | app-charts | `gateway/charts/new-service/` | Create service folder |
| Change service image | argocd | `dev-lz/dev/cde-pgw/application-services.yaml` | Update buildId |
| Change EKS node size | IAC | `stage.tfvars` | Change instance_types |
| Add RDS database | IAC | `modules/aws/rds/` | New module config |
| Configure ArgoCD sync | argocd | `argocd-apps/dev-lz/dev/` | Application definition |
| Scale up cluster | IAC | `stage.tfvars` | Increase desired_size |

---

## 🎯 Interview Talking Points Summary

### **Folder 1: app-charts**
> "Helm charts define microservice templates. They're parameterized - same template works for different services with different values. Think of it like a blueprint."

### **Folder 2: argocd**
> "GitOps configuration - tells ArgoCD WHICH Helm charts to deploy, with WHICH values, to WHICH cluster. It watches Git and syncs automatically."

### **Folder 3: IAC**
> "Terraform code that creates all AWS infrastructure. Reusable modules, environment-specific values, and state management in S3. One terraform apply creates entire environments."

### **Integration**
> "IAC creates EKS clusters. app-charts defines Kubernetes resources. argocd tells ArgoCD to deploy those resources to those clusters. All three are needed."

---

## 🚀 Common Interview Questions

**Q: Where would you change the Docker image being deployed?**  
A: In `argocd/argocd-apps/dev-lz/dev/cde-pgw/application-services.yaml` - the Image Updater monitors ACR and updates the `buildId` there.

**Q: How would you add more worker nodes?**  
A: Edit `IAC/stage.tfvars` and increase `desired_size` from 2 to 4, then run `terraform apply`.

**Q: Where are databases configured?**  
A: In `IAC/modules/aws/rds/` and referenced in `IAC/stage.tfvars` or `prod.tfvars`.

**Q: How does ArgoCD know what to deploy?**  
A: It reads the Application CRD in `argocd/argocd-apps/` which references the Helm chart in `app-charts/` and values in the same repo.

**Q: Where is the Terraform state stored?**  
A: In S3 bucket `geidea-terraform-state` in us-east-1, specified in `IAC/backend.tf`, with DynamoDB locks.

---

## 📝 For Interview Preparation

**Minimum to Understand:**
1. What's in each folder (app-charts, argocd, IAC)
2. How they connect (the flow)
3. Where to make common changes
4. One example: "If I need to add a new microservice..."

**Nice to Have:**
- Helm template syntax basics
- ArgoCD Application resources
- Terraform module structure
- AWS resource naming conventions

**Great to Have:**
- Multi-environment strategy
- GitOps benefits
- IaC benefits
- How DynamoDB locks prevent conflicts
