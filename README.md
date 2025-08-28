## 🌐 AWS Infrastructure Setup

This project was initially deployed and tested on AWS for hands-on experience with cloud services. Below is a detailed explanation of the AWS architecture used to host the Dockerized Flask Portfolio.

---

### 🧱 VPC and Networking

- **VPC (Virtual Private Cloud)**  
  Created a custom VPC with the CIDR block `10.0.0.0/16` to provide isolated networking.

- **Subnets**  
  Two **public subnets** were created in separate Availability Zones:
  - `10.0.1.0/24` (Public Subnet 1)
  - `10.0.2.0/24` (Public Subnet 2)

- **Internet Gateway (IGW)**  
  Attached an IGW to allow internet access for EC2 instances.

- **Route Table**  
  Configured a route table with:
  - A route to `0.0.0.0/0` through the Internet Gateway
  - Association with both public subnets

---

### 🔐 Security Group

Created a custom **Security Group** with the following rules:

- **Inbound Rules**:
  - `TCP 22` – SSH (restricted to personal IP)
  - `TCP 80` – HTTP
  - `TCP 443` – HTTPS

- **Outbound Rules**:
  - All traffic allowed (`0.0.0.0/0`) to enable internet access from EC2

---

### 🐳 Docker & Amazon ECR

- Containerized the Flask portfolio application using Docker.
- **Amazon ECR (Elastic Container Registry)**:
  - Created a private repository `portfolio-repo`
  - Used AWS CLI to authenticate and push Docker image:
    ```bash
    aws ecr get-login-password --region <region> | docker login --username AWS --password-stdin <aws_account_id>.dkr.ecr.<region>.amazonaws.com
    ```

---

### 🖥️ EC2 & Auto Scaling

- **EC2 Instances**:
  - Amazon Linux 2 AMI
  - Docker installed and container launched via user-data script

- **Launch Template**:
  - Defined AMI ID, instance type, security group, and Docker run command

- **Auto Scaling Group**:
  - Configured across both public subnets
  - Desired Capacity: 1
  - Min Capacity: 1
  - Max Capacity: 2
  - Attached to Target Group of Application Load Balancer (optional)

---

### 📊 Monitoring with CloudWatch

- **Amazon CloudWatch** used for:
  - EC2 instance monitoring (CPU, Network)
  - Collecting logs from Dockerized app
  - Alert configuration for instance health

---

