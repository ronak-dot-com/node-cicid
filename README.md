<img width="2541" height="803" alt="diagram-export-04-05-2026-00_12_34" src="https://github.com/user-attachments/assets/3a199e51-066f-42de-b319-486b53000391" />

# 🚀 Node.js Application Deployment on AWS ECS with CI/CD using CodePipeline

## 📌 Overview

This project demonstrates a complete end-to-end DevOps workflow where a containerized Node.js application is deployed on AWS using Amazon ECS (Fargate) with a fully automated CI/CD pipeline powered by AWS CodePipeline.

The goal of this setup is to ensure that every code change pushed to the repository is automatically built, packaged as a Docker image, and deployed to a scalable and highly available environment without any manual intervention.

---

## 🏗️ Architecture Summary

The application follows a modern container-based deployment architecture:

1. Source code is maintained in GitHub  
2. CodePipeline detects changes and triggers the pipeline  
3. CodeBuild builds and packages the application into a Docker image  
4. The image is pushed to Amazon ECR  
5. ECS pulls the latest image and deploys it using Fargate  
6. Application is exposed via an Application Load Balancer  

This architecture ensures automation, scalability, and reliability.

---

## ⚙️ Tech Stack

- **Backend**: Node.js  
- **Containerization**: Docker  
- **Cloud Platform**: AWS  
- **Container Orchestration**: Amazon ECS (Fargate)  
- **CI/CD**: AWS CodePipeline, AWS CodeBuild  
- **Container Registry**: Amazon ECR  
- **Networking**: VPC, Subnets, Security Groups, Application Load Balancer  

---

## 📁 Project Structure
nodeapp/
│
├── Dockerfile           # Defines how the container image is built
├── app.js               # Main application logic
├── package.json         # Application dependencies and scripts
├── package-lock.json    # Dependency lock file for consistent installs
├── buildspec.yml        # Instructions for AWS CodeBuild
└── node_modules/        # Installed dependencies

---

## 🐳 Containerization (Docker)

The application is containerized using Docker to ensure consistency across environments.

### Key Steps:
- Base image is defined in the Dockerfile  
- Application code is copied into the container  
- Dependencies are installed inside the container  
- Application port is exposed  
- The container runs the Node.js application  

This approach eliminates environment-related issues and makes deployments predictable.

---

## 🔁 CI/CD Pipeline (AWS CodePipeline)

The CI/CD pipeline automates the entire build and deployment process.

### Pipeline Stages:

### 1. Source Stage
- Connects to GitHub repository  
- Automatically triggers on every code push  

### 2. Build Stage (AWS CodeBuild)
- Installs dependencies  
- Builds Docker image  
- Tags the image  
- Pushes the image to Amazon ECR  

The build process is defined in:
buildspec.yml

### 3. Deploy Stage
- Updates ECS service with the new image  
- Triggers rolling deployment of containers  

---

## 📦 Amazon ECR (Elastic Container Registry)

- Stores Docker images securely  
- Maintains versioned images  
- Acts as the source for ECS deployments  

Each deployment uses a specific image version, enabling reliable rollbacks if needed.

---

## ⚡ Amazon ECS (Fargate)

Amazon ECS is used to run and manage containerized applications.

### Key Components:

### 🔹 Task Definition
- Acts as a blueprint of the application  
- Defines:
  - Docker image  
  - CPU and memory allocation  
  - Port mappings  
  - Environment variables  

### 🔹 ECS Service
- Maintains the desired number of running containers  
- Automatically replaces failed tasks  
- Ensures high availability  

### 🔹 ECS Cluster
- Logical grouping of services and tasks  

### 🔹 Fargate Launch Type
- Serverless execution model  
- No need to manage EC2 instances  
- Focus remains only on application and containers  

---

## 🌐 Networking & Load Balancing

- Application is deployed inside a VPC  
- ECS tasks run in private subnets for security  
- Application Load Balancer (ALB) is placed in a public subnet  

### Responsibilities of ALB:
- Distributes incoming traffic  
- Routes requests to healthy containers  
- Performs health checks  

This setup ensures secure and scalable traffic handling.

---

## 🔄 End-to-End Workflow

1. Developer pushes code to GitHub  
2. CodePipeline is triggered automatically  
3. CodeBuild builds a Docker image  
4. Image is pushed to Amazon ECR  
5. ECS pulls the latest image  
6. ECS replaces old containers with new ones  
7. Load Balancer routes traffic to updated containers  

This entire process happens automatically without manual intervention.

---

## 📚 Key Learnings

- **Automation**: Fully automated pipeline reduces manual effort and errors  
- **Containerization**: Applications run consistently across environments  
- **Orchestration**: ECS manages scaling, availability, and recovery  
- **Immutable Deployments**: Each deployment uses a new Docker image instead of modifying existing ones  
- **Serverless Compute (Fargate)**: Eliminates infrastructure management  
- **CI/CD Design**: Learned how different AWS services integrate into a seamless workflow  

---

## ⚠️ Challenges Faced

- Managing IAM roles and permissions  
- Debugging build failures in CodeBuild  
- Handling ECS task failures due to misconfigurations  
- Configuring networking and load balancer correctly  

These challenges helped in understanding real-world system behavior and troubleshooting.

---

## ✅ Conclusion

This project demonstrates a production-ready CI/CD pipeline using AWS services. It highlights how containerization, automation, and orchestration can be combined to build scalable, reliable, and efficient deployment systems.

---

## 🚀 Future Improvements

- Implement auto-scaling policies for ECS  
- Add monitoring and logging using CloudWatch  
- Introduce Blue-Green or Canary deployments  
- Improve observability with alerts and dashboards  

---
