
# 🚀 Infrastructure as Code (IaC) with Terraform on AWS

A cloud-native To-Do Application deployed on **AWS** using **Terraform** for Infrastructure as Code (IaC). The project demonstrates automated infrastructure provisioning, containerized application deployment, and Kubernetes orchestration.

## 📖 Project Overview

This project showcases how Infrastructure as Code (IaC) can be used to provision AWS resources and deploy a full-stack To-Do application.

The application consists of separate frontend and backend services, with infrastructure managed through Terraform and deployment configured using Kubernetes manifests.

---

## 🏗️ Architecture

```
Developer
    │
    ▼
GitHub Repository
    │
    ▼
Terraform
    │
    ▼
AWS Infrastructure
    │
    ├── EC2 Instance
    ├── Security Groups
    └── Networking
    │
    ▼
Kubernetes Cluster
    │
    ├── Frontend
    ├── Backend
    └── Services
    │
    ▼
To-Do Application
```

---

## ✨ Features

- Infrastructure provisioning using Terraform
- Automated AWS resource creation
- Full-stack To-Do application
- Separate Frontend and Backend services
- Kubernetes deployment manifests
- Containerized application architecture
- Scalable cloud deployment
- Version-controlled infrastructure

---

## 🛠️ Tech Stack

| Category | Technologies |
|----------|--------------|
| Cloud | AWS |
| Infrastructure as Code | Terraform |
| Containerization | Docker |
| Orchestration | Kubernetes |
| Frontend | React.js |
| Backend | Node.js / Express |
| Version Control | Git & GitHub |
| OS | Ubuntu Linux |

---

## 📁 Project Structure

```
.
├── backend/
├── frontend/
├── k8s_manifests/
├── terra-config/
├── .gitignore
├── package-lock.json
└── README.md
```

---

## 🚀 Getting Started

### Clone the Repository

```bash
git clone https://github.com/your-username/your-repository.git

cd your-repository
```

---

## ☁️ Provision AWS Infrastructure

Initialize Terraform:

```bash
terraform init
```

Validate configuration:

```bash
terraform validate
```

Preview infrastructure:

```bash
terraform plan
```

Provision infrastructure:

```bash
terraform apply
```

---

## ☸️ Deploy the Application

Apply Kubernetes manifests:

```bash
kubectl apply -f k8s_manifests/
```

Verify deployment:

```bash
kubectl get pods

kubectl get services
```

---

## 📂 Infrastructure Components

Terraform provisions AWS resources such as:

- Amazon EC2
- Security Groups
- Networking Components
- Compute Infrastructure

> Update this section if your project includes VPC, Subnets, Internet Gateway, Load Balancer, or other AWS services.

---







## 🎯 Skills Demonstrated

- Infrastructure as Code (Terraform)
- AWS Cloud Deployment
- Kubernetes
- Docker
- Full-Stack Application Deployment
- Cloud Infrastructure Automation
- Linux
- Git & GitHub

---






