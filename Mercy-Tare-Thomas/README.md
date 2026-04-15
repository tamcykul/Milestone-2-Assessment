# DevOps Milestone 2 Assessment

## Overview
This repository contains my DevOps Milestone 2 Assessment. It demonstrates practical and theoretical understanding of core DevOps and Cloud Computing concepts including:

- Git Version Control
- AWS Cloud Architecture Design
- AWS Security Best Practices
- Terraform Infrastructure Provisioning
- Docker Containerization

The project is structured in a modular way, where each major topic is separated into its own folder for clarity, maintainability, and ease of evaluation.

---

## 📁 Repository Structure
Milestone-2-Assessment-Folder/
└── FirstName-LastName/
├── Linux-CLI-Basics/
│ └── Initialize-and-Track-a-Project-with-Git/
├── Cloud-Concepts-AWS/
│ └── Design-a-Secure-and-Scalable-Web-App/
├── AWS-Security/
│ └── Security-Review/
├── Terraform/
│ └── Workflow-State-Backend/
└── Docker/
│ └── Containerize-App/


Each folder contains:
- Source files or configurations
- Screenshots of execution/output
- Task-specific README explanations

---

## 🧠 1. Version Control (Git)

### Objective
To understand and apply Git for version control, including repository setup, staging, committing, and tracking changes.

### Key Work Done
- Initialized a Git repository using `git init`
- Created project files including:
  - README.md
  - Source code file
  - Notes/config file
- Created a `.gitignore` file to exclude unnecessary files
- Performed multiple meaningful commits with clear messages

### Key Concepts Learned
- Staging vs committing
- Commit history tracking
- Importance of `.gitignore`
- Basic Git workflow

---

## ☁️ 2. Cloud Concepts (AWS Architecture Design)

### Objective
To design a secure, scalable web application architecture using AWS services without deploying real infrastructure.

### Proposed Architecture Includes
- AWS Regions for geographic distribution
- Multiple Availability Zones for high availability
- EC2 instances for compute
- S3 buckets for storage and backups
- IAM users and roles for access control
- Security Groups for network-level protection

### Key Design Decisions
- Multi-AZ deployment improves fault tolerance
- IAM roles ensure least-privilege access
- Security Groups restrict unauthorized network access
- S3 used for scalable and durable storage

### Key Concepts Learned
- Cloud computing advantages (scalability, reliability, cost efficiency)
- AWS global infrastructure design
- Basic cloud security principles

---

## 🔐 3. AWS Security Review

### Objective
To analyze a poorly secured AWS environment and recommend improvements based on best practices.

### Issues Identified
- Use of root account for daily operations
- SSH access open to the internet (0.0.0.0/0)
- Unrestricted or poorly managed S3 access
- Shared login credentials among team members

### Recommended Improvements
- Use IAM users and roles instead of root account
- Apply least privilege access principle
- Restrict SSH access to specific IP addresses only
- Secure S3 buckets using proper bucket policies and access control
- Enable Multi-Factor Authentication (MFA)

### Key Concepts Learned
- AWS IAM security model
- Secure SSH access practices
- Cloud security fundamentals
- Importance of access control and auditing

---

## ⚙️ 4. Terraform Infrastructure Provisioning

### Objective
To understand Terraform workflow and how infrastructure is managed using code.

### Key Topics Covered
- Terraform state file usage
- Risks of storing state locally
- Importance of remote backends
- S3-based backend configuration

### Example Concept
- Terraform state tracks real infrastructure resources
- Local state can cause team conflicts and inconsistency
- Remote backend ensures shared, secure state management

### Key Concepts Learned
- Infrastructure as Code (IaC)
- State management importance
- Collaboration using remote backends

---

## 🐳 5. Docker Containerization

### Objective
To containerize a simple application using Docker and understand how containers work.

### Key Steps Performed
- Created a simple application or static website
- Wrote a Dockerfile using:
  - `FROM`
  - `RUN`
  - `CMD`
- Built Docker image locally
- Ran container successfully

### Key Concepts
- Docker images vs containers
- Role of Dockerfile in automation
- Portability of containerized applications

### Key Concepts Learned
- Containerization fundamentals
- Application isolation
- Lightweight deployment model

---

## 🎯 Overall Learning Outcome

Through this milestone, I gained practical understanding of:

- Version control using Git
- Designing scalable cloud architectures
- AWS security best practices
- Infrastructure automation using Terraform
- Application containerization using Docker

This project demonstrates foundational DevOps skills and how different tools integrate into a modern cloud engineering workflow.

---

## 📌 Conclusion
This assessment helped me connect theoretical DevOps concepts with real-world implementation structure. It also improved my understanding of how cloud, security, infrastructure, and containerization work together in modern software systems.
