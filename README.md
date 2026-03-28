# 📌 Project-1  
## 🚀 Production Deployment Using AWS Elastic Beanstalk with Secure RDS Integration

---

## 🎯 Objective  
Deploy an application using AWS Elastic Beanstalk, automatically provision an Amazon RDS database, and securely access it from an EC2 instance within the same VPC.

---

## 🛠 Technologies Used  
- AWS Elastic Beanstalk  
- Amazon RDS (MySQL)  
- Amazon EC2  
- VPC & Security Groups  
- SSH & MySQL Client  

---

## 🏗 Architecture Diagram  

![WhatsApp Image 2026-03-26 at 3 14 06 PM](https://github.com/user-attachments/assets/7d390e8a-4567-4fcc-9a03-b5f621a6c3ec)


---

## 🔑 Key Workflow  

- Deploy app using AWS Elastic Beanstalk  
- Enable automatic RDS creation  
- Keep Beanstalk + RDS in same VPC  
- Configure Security Groups  
- Launch EC2 instance  
- SSH into EC2  
- Install MySQL client  
- Connect to RDS  
- Run SQL queries  

---

## 📋 Prerequisites  

- EC2 instance with SSH access  
- RDS MySQL instance  
- Security Group allowing:  
  - Port 22 (SSH)  
  - Port 3306 (MySQL)  
- RDS endpoint, username, password  

---

## (1) 🗄 RDS Setup via Elastic Beanstalk  

- RDS automatically created during environment setup  
- Same VPC deployment  
- Endpoint & credentials auto-generated  

---

## (2) 💻 EC2 Access to RDS  

- EC2 launched in same VPC  
- SSH connection using key pair  
- MySQL client installed  
- Secure DB connection using endpoint  

---

# ✅ Step-by-Step Setup Guide  

---

## 🔹 STEP 1: Elastic Beanstalk Environment  

<img width="889" height="480" alt="Screenshot (92)" src="https://github.com/user-attachments/assets/078bd59b-acbe-4c4c-9b02-8ecfeba22ea6" />

<img width="888" height="440" alt="Screenshot (93)" src="https://github.com/user-attachments/assets/75197f97-16d2-46c1-bbe5-0c56228c4915" />


---

## 🔹 STEP 2: Application Running  

<img width="923" height="511" alt="Screenshot (104)" src="https://github.com/user-attachments/assets/0d95fb6c-2bd9-4f82-988a-fd4b6f515d1a" />


---

## 🔹 STEP 3: RDS Database Created  

<img width="931" height="477" alt="Screenshot (94)" src="https://github.com/user-attachments/assets/2cc97a11-8592-4ed9-80d8-a6620124fb8e" />


---

## 🔹 STEP 4: RDS Endpoint Details  

<img width="884" height="476" alt="Screenshot (95)" src="https://github.com/user-attachments/assets/c16de80f-e6a0-47be-adc9-4ccd8a8b0ec8" />


---

## 🔹 STEP 5: Security Groups Configuration  

<img width="935" height="461" alt="Screenshot (96)" src="https://github.com/user-attachments/assets/ae5c386b-60f9-4234-bea4-ebde98b892f6" />


---

## 🔹 STEP 6: EC2 Instance Running  

<img width="895" height="447" alt="Screenshot (97)" src="https://github.com/user-attachments/assets/431ebf17-9fc8-43d9-87a2-6d040a689071" />


---
## 🔹 STEP 7: SSH Connection  
```bash
ssh -i key.pem ec2-user@your-ip
```
<img width="927" height="460" alt="Screenshot (99)" src="https://github.com/user-attachments/assets/a5e91cf4-37df-476b-9394-80182d76a181" />

---

## 🔹 STEP 8: Install MySQL Client  
```bash
sudo yum update -y
sudo yum install mysql -y
sudo yum install mariadb105-server -y
mysql --version
```
<img width="931" height="496" alt="Screenshot (100)" src="https://github.com/user-attachments/assets/87fa4336-a94a-41b0-9c0f-4844c9d9ff8b" />
<img width="929" height="446" alt="Screenshot (101)" src="https://github.com/user-attachments/assets/87dede72-d292-456d-b3e4-ba83a9beae4c" />

---

## 🔹 STEP 9: Connect to RDS  
```bash
mysql -h <endpoint> -u <username> -p --ssl
```
<img width="934" height="493" alt="Screenshot (102)" src="https://github.com/user-attachments/assets/f1257efb-e147-4068-bae0-3650a32edd8d" />

---

## 🔹 STEP 10: Database Query Output  
```sql
CREATE DATABASE Student_db;
SHOW DATABASES;
USE Student_db;

CREATE TABLE user (
  id INT,
  name VARCHAR(10),
  city VARCHAR(10)
);

INSERT INTO user VALUES (1, "uttam", "Sangli");

SELECT * FROM user;
```
<img width="930" height="433" alt="Screenshot (103)" src="https://github.com/user-attachments/assets/45dab252-134d-402c-82b4-9ea9ca954b34" />

---

## 📊 Output  
- RDS instance created automatically  
- Successfully connected EC2 to RDS  
- Database created and data inserted  
- Verified output using SQL queries  

---

## 🧾 Conclusion  
This project demonstrates how AWS Elastic Beanstalk can automatically provision an RDS database and how an EC2 instance can securely connect to it within the same VPC.


## project 2

# Enterprise Tag Governance Enforcement using AWS Tag Policies

## Project Overview

This project demonstrates how to enforce **enterprise tagging standards** for AWS resources using governance services.

The goal of this project is to **prevent EC2 instances from launching unless mandatory tags are provided**.
This helps organizations maintain proper **resource ownership, cost allocation, and compliance standards**.

The implementation uses:

* AWS Organizations
* Service Control Policies (SCP)
* IAM Policies
* Amazon EC2

---

# Technologies Used

* AWS EC2
* AWS Organizations
* Service Control Policies (SCP)
* IAM Policies
* AWS Tag Policies

---

# Problem Statement

In large cloud environments, many EC2 instances were launched **without proper tagging**.

This caused several problems:

* Resource owners could not be identified
* Cost allocation reports were inaccurate
* Compliance audits failed due to missing metadata

To solve this problem, the cloud governance team implemented a policy:

> **No EC2 instance should be launched without mandatory tags.**

---

# Required Tags

The following tags must be provided during EC2 instance creation.

| Tag Key | Description         |
| ------- | ------------------- |
| Name    | Resource owner name |
| emailID | Official email ID   |
| phoneNo | Contact number      |
| Place   | Resource location   |

### Example

```
Name = CloudAdmin
emailID = cloudadmin@company.com
phoneNo = 9876543210
Place = Pune
```

---

# Governance Strategy

The tagging governance is implemented using the following AWS services.

### AWS Organizations

Used to centrally manage multiple AWS accounts and apply governance policies across the organization.

### Service Control Policies (SCP)

SCPs enforce rules that **deny EC2 instance creation if required tags are missing**.

### IAM Policies

IAM policies allow users to interact with AWS resources and launch EC2 instances.

### Amazon EC2

EC2 is used to test the **tag enforcement mechanism**.

---

# Policy Logic

The Service Control Policy checks whether required tags are present in the request.

If tags are missing, the following action is denied:

```
ec2:RunInstances
```

The policy uses the AWS condition key:

```
aws:RequestTag
```

This ensures that users **must include required tags when launching an instance**.

---

# Service Control Policy (SCP)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyEC2WithoutTags",
      "Effect": "Deny",
      "Action": "ec2:RunInstances",
      "Resource": "*",
      "Condition": {
        "Null": {
          "aws:RequestTag/Name": "true",
          "aws:RequestTag/emailID": "true",
          "aws:RequestTag/phoneNo": "true",
          "aws:RequestTag/Place": "true"
        }
      }
    }
  ]
}
```

---

# Tag Policy

```json
{
  "tags": {
    "Name": {
      "tag_key": {
        "@@assign": "Name"
      }
    },
    "emailID": {
      "tag_key": {
        "@@assign": "emailID"
      }
    },
    "phoneNo": {
      "tag_key": {
        "@@assign": "phoneNo"
      }
    },
    "Place": {
      "tag_key": {
        "@@assign": "Place"
      }
    }
  }
}
```

---

# Validation

Two test scenarios were performed to validate the tagging enforcement.

---

## Test 1 – Launch EC2 Without Tags

### Steps

1. Navigate to **EC2 Console**
2. Click **Launch Instance**
3. Do not add any tags

### Result

The instance launch fails with the following error:

```
You are not authorized to perform this operation.
Explicit deny in Service Control Policy.
```

---

## Test 2 – Launch EC2 With Required Tags

### Steps

1. Navigate to **EC2 Console**
2. Click **Launch Instance**
3. Add required tags:

* Name
* emailID
* phoneNo
* Place

### Result

The EC2 instance launches successfully.

This confirms that the policy allows instance creation **only when mandatory tags are provided**.

---

# Cost Management Benefits

Mandatory tagging provides multiple benefits for organizations.

### Cost Allocation

Costs can be tracked by teams, projects, or departments using tags.

### Resource Ownership

Tags help identify the owner responsible for each resource.

### Budget Monitoring

Finance teams can analyze billing reports using tag filters.

### Governance and Compliance

Ensures that cloud resources follow organizational standards.

---

# Project Architecture

<img width="1536" height="1024" alt="Architecture Diagram jpg" src="https://github.com/user-attachments/assets/7ce74475-e7bd-4d33-931b-280dd5136ebb" />

```
User
   ↓
IAM Policy (User Permissions)
   ↓
AWS Organizations
   ↓
Service Control Policy Enforcement
   ↓
EC2 Instance Launch Request
   ↓
Tag Validation
   ↓
Instance Created (Only if tags exist)
```

---

# Screenshots

## AWS Organization

<img width="1366" height="768" src="https://github.com/user-attachments/assets/c5f4a141-d0c9-40d5-86cb-285f04567830"/>

---

## SCP Policy Creation

<img width="1366" height="768" src="https://github.com/user-attachments/assets/f83a461a-2e88-4457-b32b-7f04921fb83c"/>

---

## Tag Policy

<img width="1366" height="768" src="https://github.com/user-attachments/assets/950bf595-25b5-4568-8eaf-cf8edfc0fc7a"/>

---

## EC2 Launch Without Tags (Failure)

<img width="1366" height="768" src="https://github.com/user-attachments/assets/e6fb07e7-fd43-4223-99bc-8bff0df430a7"/>

---

## Adding Required Tags

<img width="1366" height="447" src="https://github.com/user-attachments/assets/9a6089ab-2f94-48c2-adcb-8971702ddc9c"/>

---

## EC2 Launch With Required Tags

<img width="1366" height="717" src="https://github.com/user-attachments/assets/f0477a86-9bb3-45b8-a3a0-3ddcf08eaa44"/>

---

## EC2 Instance Running With Tags

<img width="1366" height="768" src="https://github.com/user-attachments/assets/78ad14d6-a4a3-409c-b721-8d4aaeb9e017"/>

---

# Key Learning Outcomes

* Implemented **AWS governance using Service Control Policies**
* Enforced **mandatory tagging standards**
* Improved **cloud cost visibility**
* Strengthened **enterprise compliance practices**

---

# Conclusion

This project demonstrates how organizations can enforce **enterprise tagging standards** using AWS governance tools.

By enforcing mandatory tags during resource creation, organizations can improve:

* Cost tracking
* Compliance
* Resource ownership
* Operational governance

---

## project 3

# Production-Ready 3-Tier Infrastructure Deployment Using Terraform Modules

## Project Overview

This project demonstrates a **production-ready 3-tier architecture** deployed on AWS using Terraform modules.
The infrastructure is designed to be **modular, scalable, and secure**, eliminating manual provisioning and configuration drift.

### Architecture Tiers

* **Web Tier** – Public Subnet
* **Application Tier** – Private Subnet
* **Database Tier** – Private Subnet

Infrastructure provisioning is fully automated using **Terraform modules**.

---

# Architecture Diagram

<img width="1536" height="1024" alt="ChatGPT Image Mar 12, 2026, 05_07_52 PM" src="https://github.com/user-attachments/assets/769f1659-dd83-4299-91c2-de41b26e7240" />

---

# Technologies Used

* Terraform
* AWS EC2
* Amazon RDS
* VPC Networking
* GitHub

---

# Project Structure

```
3tier-terraform-project
│
├── provider.tf
├── main.tf
├── variables.tf
├── terraform.tfvars
│
├── modules
│   ├── vpc
│   ├── ec2
│   └── rds
│
└── README.md
```

---

# Terraform Modules

## VPC Module

Creates the networking layer:

* Custom VPC
* Public Subnets
* Private Subnets
* Internet Gateway
* NAT Gateway
* Route Tables

---

## EC2 Module

Creates EC2 instances used for:

* Web Server (Nginx)
* Application Server

---

## RDS Module

Creates a MySQL database instance with:

* Secure subnet group
* Private network access
* Restricted security group

---

# Deployment Steps

## 1 Clone the Repository

```
git clone https://github.com/Nikitapatil0304/3tier-terraform-project.git
```

## 2 Navigate to Project Directory

```
cd 3tier-terraform-project
```

## 3 Initialize Terraform

```
terraform init
```

<img width="1366" height="768" alt="Screenshot (38)" src="https://github.com/user-attachments/assets/d14ca22b-7d5b-4e6c-a98c-26c056126a83" />


---

## 4 Review Execution Plan

```
terraform plan
```

<img width="1366" height="768" alt="Screenshot (39)" src="https://github.com/user-attachments/assets/a79be012-fb28-4ffc-b805-41f1eabacb40" />


---

## 5 Deploy Infrastructure

```
terraform apply
```

<img width="1366" height="768" alt="Screenshot (41)" src="https://github.com/user-attachments/assets/7015c85f-5708-4dce-86f7-7945bd9b016d" />

---

# Security Best Practices

This architecture follows security best practices:

* Web servers deployed in **public subnet**
* Application servers deployed in **private subnet**
* Database deployed in **private subnet**
* RDS access restricted to application tier
* Security groups control inter-tier communication
* Infrastructure managed using **Infrastructure as Code**

---

# Deployment Screenshots

## VPC

<img width="1366" height="768" alt="Screenshot (47)" src="https://github.com/user-attachments/assets/769948b2-e3ea-4ca2-aaf7-ed49cb4a6e22" />

---

## EC2 Instances

<img width="1366" height="768" alt="Screenshot (46)" src="https://github.com/user-attachments/assets/8e9d8999-407a-452d-9da8-2b7e0e57ab3c" />

---

## RDS Database

<img width="1366" height="768" alt="Screenshot (49)" src="https://github.com/user-attachments/assets/ce70e992-9029-4098-ad49-e4cdf0c7c65c" />


---

## Web Application

![webpage](https://github.com/user-attachments/assets/0af8fd18-27f8-4d9c-84e6-282a4f978e26)


---

# Outcome

This project demonstrates how to deploy a **secure and scalable 3-tier architecture using Terraform modules**, enabling infrastructure automation and consistent cloud environments.


## project 3

# Production-Ready 3-Tier Infrastructure Deployment Using Terraform Modules

## Project Overview

This project demonstrates a **production-ready 3-tier architecture** deployed on AWS using Terraform modules.
The infrastructure is designed to be **modular, scalable, and secure**, eliminating manual provisioning and configuration drift.

### Architecture Tiers

* **Web Tier** – Public Subnet
* **Application Tier** – Private Subnet
* **Database Tier** – Private Subnet

Infrastructure provisioning is fully automated using **Terraform modules**.

---

# Architecture Diagram

<img width="1536" height="1024" alt="ChatGPT Image Mar 12, 2026, 05_07_52 PM" src="https://github.com/user-attachments/assets/769f1659-dd83-4299-91c2-de41b26e7240" />

---

# Technologies Used

* Terraform
* AWS EC2
* Amazon RDS
* VPC Networking
* GitHub

---

# Project Structure

```
3tier-terraform-project
│
├── provider.tf
├── main.tf
├── variables.tf
├── terraform.tfvars
│
├── modules
│   ├── vpc
│   ├── ec2
│   └── rds
│
└── README.md
```

---

# Terraform Modules

## VPC Module

Creates the networking layer:

* Custom VPC
* Public Subnets
* Private Subnets
* Internet Gateway
* NAT Gateway
* Route Tables

---

## EC2 Module

Creates EC2 instances used for:

* Web Server (Nginx)
* Application Server

---

## RDS Module

Creates a MySQL database instance with:

* Secure subnet group
* Private network access
* Restricted security group

---

# Deployment Steps

## 1 Clone the Repository

```
git clone https://github.com/Nikitapatil0304/3tier-terraform-project.git
```

## 2 Navigate to Project Directory

```
cd 3tier-terraform-project
```

## 3 Initialize Terraform

```
terraform init
```

<img width="1366" height="768" alt="Screenshot (38)" src="https://github.com/user-attachments/assets/d14ca22b-7d5b-4e6c-a98c-26c056126a83" />


---

## 4 Review Execution Plan

```
terraform plan
```

<img width="1366" height="768" alt="Screenshot (39)" src="https://github.com/user-attachments/assets/a79be012-fb28-4ffc-b805-41f1eabacb40" />


---

## 5 Deploy Infrastructure

```
terraform apply
```

<img width="1366" height="768" alt="Screenshot (41)" src="https://github.com/user-attachments/assets/7015c85f-5708-4dce-86f7-7945bd9b016d" />

---

# Security Best Practices

This architecture follows security best practices:

* Web servers deployed in **public subnet**
* Application servers deployed in **private subnet**
* Database deployed in **private subnet**
* RDS access restricted to application tier
* Security groups control inter-tier communication
* Infrastructure managed using **Infrastructure as Code**

---

# Deployment Screenshots

## VPC

<img width="1366" height="768" alt="Screenshot (47)" src="https://github.com/user-attachments/assets/769948b2-e3ea-4ca2-aaf7-ed49cb4a6e22" />

---

## EC2 Instances

<img width="1366" height="768" alt="Screenshot (46)" src="https://github.com/user-attachments/assets/8e9d8999-407a-452d-9da8-2b7e0e57ab3c" />

---

## RDS Database

<img width="1366" height="768" alt="Screenshot (49)" src="https://github.com/user-attachments/assets/ce70e992-9029-4098-ad49-e4cdf0c7c65c" />


---

## Web Application

![webpage](https://github.com/user-attachments/assets/0af8fd18-27f8-4d9c-84e6-282a4f978e26)


---

# Outcome

This project demonstrates how to deploy a **secure and scalable 3-tier architecture using Terraform modules**, enabling infrastructure automation and consistent cloud environments.


## project 4

# 🚀 Automated Docker Image Deployment to Amazon ECR with Jenkins & Lambda Integration

![Docker](https://img.shields.io/badge/Docker-Containerization-blue)
![Jenkins](https://img.shields.io/badge/Jenkins-CI%2FCD-red)
![AWS](https://img.shields.io/badge/AWS-Cloud-orange)
![ECR](https://img.shields.io/badge/AWS-ECR-yellow)
![Lambda](https://img.shields.io/badge/AWS-Lambda-purple)
![DynamoDB](https://img.shields.io/badge/AWS-DynamoDB-blue)
![SNS](https://img.shields.io/badge/AWS-SNS-green)

---

# 📌 Project Overview

This project implements a **CI/CD pipeline** that automatically builds Docker images using **Jenkins**, pushes them to **Amazon Elastic Container Registry (ECR)**, and triggers **AWS Lambda** for post-deployment automation.

The pipeline eliminates manual Docker builds and ensures:

* Automated image building
* Consistent versioning
* Event-driven automation
* Deployment logging
* Email notifications

---

# 🧩 Scenario

Your company currently builds Docker images manually and pushes them to Amazon ECR.

This manual workflow causes several problems:

* Version conflicts
* Missed image updates
* No automated post-deployment tasks

To solve this problem, a **CI/CD pipeline using Jenkins and AWS services** was implemented.

---

# 🎯 Objective

Design and implement a CI/CD pipeline where:

* Jenkins builds Docker images automatically
* Images are pushed to Amazon ECR
* AWS Lambda is triggered automatically
* Deployment events are logged and notifications are sent

---

# 🏗️ Architecture Diagram

<img width="1536" height="1024" alt="Architecture Diagram" src="https://github.com/user-attachments/assets/1124a990-b055-480a-8652-9438a7f07c8d" />


```
Developer
   │
   ▼
GitHub Repository
   │
   ▼
Jenkins Pipeline
   │
   ├── Build Docker Image
   ├── Tag Image (Build Number)
   └── Push Image to AWS ECR
            │
            ▼
        Amazon ECR
            │
            ▼
       EventBridge Rule
            │
            ▼
        AWS Lambda
        /        \
       ▼          ▼
   Amazon SNS   DynamoDB
  Email Alerts  Deployment Logs
```

---

# 🛠️ Technologies & Tools

| Technology      | Purpose                |
| --------------- | ---------------------- |
| Docker          | Containerization       |
| Jenkins         | CI/CD Pipeline         |
| GitHub          | Source Code Management |
| Amazon ECR      | Docker Image Registry  |
| AWS Lambda      | Serverless Automation  |
| Amazon SNS      | Email Notification     |
| Amazon DynamoDB | Deployment Logging     |
| CloudWatch      | Monitoring & Logs      |

---

# 📂 Project Structure

```
docker-ecr-jenkins-project
│
├── Dockerfile
├── Jenkinsfile
│
├── app
│   └── app.py
│
└── lambda
    └── lambda_function.py
```

---

# 🐳 Docker Setup

### Dockerfile

```
FROM python:3.9-slim

WORKDIR /app

COPY app/ /app/

RUN pip install flask

EXPOSE 5000

CMD ["python","app.py"]
```

### Build Docker Image

```
docker build -t docker-ecr-jenkins-project .
```

### Run Container

```
docker run -p 5000:5000 docker-ecr-jenkins-project
```

---

# ☁️ Amazon ECR Setup

### Login to ECR

```
aws ecr get-login-password --region ap-south-1 | \
docker login --username AWS --password-stdin ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com
```

### Tag Image

```
docker tag docker-ecr-jenkins-project:latest \
ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com/docker-ecr-jenkins-project:latest
```

### Push Image

```
docker push ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com/docker-ecr-jenkins-project:latest
```

---

# ⚙️ Jenkins Pipeline

The Jenkins pipeline automates the Docker build and deployment process.

### Pipeline Stages

1. Pull code from GitHub
2. Build Docker image
3. Tag image with build number
4. Push image to Amazon ECR

### Jenkinsfile

```
pipeline {
 agent any

 environment {
  AWS_REGION = 'ap-south-1'
  ACCOUNT_ID = '718383533665'
  REPO_NAME = 'jenkins-docker-demo'
  IMAGE_TAG = "${BUILD_NUMBER}"
 }

 stages {

  stage('Pull Code') {
   steps {
    git branch: 'main', url: 'https://github.com/your-repo.git'
   }
  }

  stage('Build Docker Image') {
   steps {
    sh 'docker build -t $REPO_NAME:$IMAGE_TAG .'
   }
  }

  stage('Tag Image') {
   steps {
    sh '''
    docker tag $REPO_NAME:$IMAGE_TAG \
    $ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/$REPO_NAME:$IMAGE_TAG
    '''
   }
  }

  stage('Push Image') {
   steps {
    sh '''
    docker push \
    $ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/$REPO_NAME:$IMAGE_TAG
    '''
   }
  }
 }
}
```

---

# ⚡ Lambda Integration

When a Docker image is pushed to ECR, **EventBridge triggers AWS Lambda**.

### Lambda Responsibilities

* Capture repository name
* Capture image tag
* Send SNS notification
* Store deployment logs in DynamoDB

### Lambda Code

```
import json
import boto3
from datetime import datetime

sns = boto3.client('sns')
dynamodb = boto3.resource('dynamodb')

table = dynamodb.Table('ecr-image-logs')

def lambda_handler(event, context):

 repo = event['detail']['repository-name']
 tag = event['detail']['image-tag']

 message = f"New image pushed {repo}:{tag}"

 sns.publish(
  TopicArn="YOUR_SNS_TOPIC_ARN",
  Message=message,
  Subject="Docker Deployment"
 )

 table.put_item(
  Item={
   "imageTag": tag,
   "repository": repo,
   "timestamp": str(datetime.utcnow())
  }
 )

 return message
```

---

# 📧 SNS Notification

Whenever a new Docker image is pushed, an email notification is sent.

Example email:

```
Subject: Docker Deployment

New image pushed docker-deplyoment-alert:15
```

---

# 🗄️ DynamoDB Logging

Table Name:

```
ecr-image-logs
```

Example Data:

| imageTag | repository                 | timestamp  |
| -------- | -------------------------- | ---------- |
| 15       | docker-ecr-jenkins-project | 2026-03-15 |

---

# 📸 Screenshots

Jenkins Pipeline Output
<img width="1366" height="734" alt="Screenshot (75)" src="https://github.com/user-attachments/assets/2962a986-a94e-44e4-a4af-7100d126cd03" />

ECR Repository
<img width="1366" height="727" alt="Screenshot (70)" src="https://github.com/user-attachments/assets/debd0782-ccc8-4ca0-91bd-4549f203dbe2" />

Lambda Logs
<img width="1536" height="1024" alt="Lambda Logs" src="https://github.com/user-attachments/assets/a7ddc4e0-947b-4b73-a4b5-d6ad07a83b73" />

Jenkins Pipeline Output
<img width="1366" height="734" alt="Screenshot (75)" src="https://github.com/user-attachments/assets/2962a986-a94e-44e4-a4af-7100d126cd03" />

ECR Repository
<img width="1366" height="727" alt="Screenshot (70)" src="https://github.com/user-attachments/assets/debd0782-ccc8-4ca0-91bd-4549f203dbe2" />

Lambda Logs
<img width="1536" height="1024" alt="Lambda Logs" src="https://github.com/user-attachments/assets/a7ddc4e0-947b-4b73-a4b5-d6ad07a83b73" />

SNS Email Notification
<img width="1536" height="1024" alt="SNS Notification" src="https://github.com/user-attachments/assets/532a7ee8-3e2a-47e5-895f-c72fdbf601d9" />

DynamoDB Logs
<img width="1536" height="1024" alt="DynamoDB Logs" src="https://github.com/user-attachments/assets/84e9b8bc-5890-4f14-b81d-c9bff508f534" />

EventBridge Trigger
<img width="1366" height="768" alt="EventBridge Rule" src="https://github.com/user-attachments/assets/e4b4f42a-9fb9-4f1b-8456-5626ac31eed4" /> 

<img width="1366" height="768" alt="EventBridge Target" src="https://github.com/user-attachments/assets/043c0a3e-a592-4f18-afc8-83a2165b3949" />

Application Running in Docker Container
<img width="1366" height="727" alt="Application Output" src="https://github.com/user-attachments/assets/3748f55e-53c6-42a7-b8f5-3e17bff35c5d" />



---

# 📦 Deliverables

The project includes:

* Dockerfile
* Jenkinsfile
* Lambda Function Code
* GitHub Repository
* Architecture Diagram
* README Documentation
* Pipeline Execution Screenshots

---

# 📈 Benefits

* Fully automated Docker CI/CD pipeline
* Eliminates manual deployment
* Event-driven automation
* Real-time notifications
* Deployment history tracking

---

---

# ⭐ Conclusion

This project demonstrates how **Jenkins CI/CD pipelines can be integrated with AWS services to automate Docker image deployment and post-deployment automation using Lambda.**

The solution provides a scalable, automated, and event-driven DevOps workflow.



## project 5

# 🎓 Flask-Based Student Registration Application with CI/CD Deployment

## 📌 Project Overview

This project is a **Flask-based web application** designed to manage student registration efficiently. It replaces manual spreadsheet-based record keeping with a structured, database-driven system, eliminating data inconsistency and duplication issues.

The application allows users to:

* Register students
* Store data in a MySQL database
* View registered students
* Deploy automatically using Jenkins CI/CD pipeline

---

## 🏗️ Architecture

![Architecture](https://github.com/user-attachments/assets/f54ae136-1c82-4402-ad49-8149ead4e69a)

---

---

## 🚀 Features

### ✅ Frontend

* HTML + CSS based UI
* Student registration form
* Basic input validation

### ✅ Backend

* Flask framework
* RESTful routes
* Form handling
* Success & error messages

### ✅ Database

* MySQL integration
* Table creation for student records
* CRUD operations:

  * Create (Add student)
  * Read (View students)
  * Update (Optional)
  * Delete (Optional)

### ✅ CI/CD Pipeline

* GitHub integration
* Jenkins pipeline automation
* Automatic build & deployment

---

## 🛠️ Technologies Used

* Python (Flask)
* MySQL
* HTML, CSS
* Git & GitHub
* Jenkins
* (Optional) AWS EC2

---

## 📂 Project Structure

```
student-registration-app/
│
├── static/
│   └── style.css
│
├── templates/
│   ├── index.html
│   └── students.html
│
├── venv/
├── app.py
├── requirements.txt
├── jenkinsfile
└── .gitignore
```

---

## ⚙️ Setup Instructions

### 1️⃣ Clone Repository

```bash
git clone https://github.com/your-username/student-registration-app.git
cd student-registration-app
```

### 2️⃣ Create Virtual Environment

```bash
python -m venv venv
venv\Scripts\activate   # Windows
```

### 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

### 4️⃣ Setup MySQL Database

```sql
CREATE DATABASE student_db;

USE student_db;

CREATE TABLE students (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100),
    course VARCHAR(100)
);
```

### 5️⃣ Configure Database in `app.py`

```python
app.config['MYSQL_HOST'] = 'localhost'
app.config['MYSQL_USER'] = 'root'
app.config['MYSQL_PASSWORD'] = 'your_password'
app.config['MYSQL_DB'] = 'student_db'
```

### 6️⃣ Run Application

```bash
python app.py
```

Visit: http://127.0.0.1:5000

---

## 🔄 Jenkins CI/CD Pipeline

### Steps:

1. Connect Jenkins with GitHub repo
2. Create Pipeline Job
3. Add `Jenkinsfile`
4. Configure:

   * GitHub webhook
   * Build trigger
5. Pipeline automatically:

   * Pulls code
   * Installs dependencies
   * Runs application / deploys

---

## 📸 Screenshots

### 🔹 Home Page

<img width="1366" height="731" alt="Screenshot (89)" src="https://github.com/user-attachments/assets/a479c53d-9c9e-4cb9-ae61-3e840502b60f" />


### 🔹 Registration Form

<img width="1366" height="735" alt="Screenshot (84)" src="https://github.com/user-attachments/assets/04fe40e3-fc9f-4c14-afff-675c4704b872" />


### 🔹 Student List Page

<img width="1366" height="731" alt="Screenshot (85)" src="https://github.com/user-attachments/assets/a3c6fef3-c06f-40bf-8fa2-bdae3705975d" />


### 🔹 Jenkins Pipeline

<img width="1366" height="733" alt="Screenshot (87)" src="https://github.com/user-attachments/assets/1b732e0a-ef21-4dc6-b8d1-34214ee6ef3e" />

<img width="1366" height="731" alt="Screenshot (86)" src="https://github.com/user-attachments/assets/0e8d5b97-af64-4de4-b040-15d3e85dd647" />


---

---

## 🔮 Future Improvements

* Add user authentication (login system)
* Implement update & delete functionality
* Use REST API architecture
* Docker containerization
* Deploy on AWS EC2 with Nginx
* Improve UI with Bootstrap

---
---

## 📄 License

This project is for educational purposes.
