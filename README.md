# MicroService Travel Booking Website — Setup Guide

## Project Overview

Developed an end-to-end cloud-native Travel Booking application using a microservices architecture and deployed it on **Amazon EKS (AWS)**.

The application consists of a React.js frontend and five Go-based microservices: User, Search, Booking, Payment, and Notification. PostgreSQL is used as the primary database, with five separate databases for the respective services.

Implemented an end-to-end **DevOps and DevSecOps pipeline** using Jenkins, Docker, SonarQube, Trivy, GitHub, and Argo CD to automate code integration, testing, security scanning, Docker image creation, and Kubernetes deployments.

### Key DevOps Implementations

- **CI/CD Automation:** Created six separate Jenkins pipelines for the frontend and five backend microservices.
- **Code Quality:** Integrated SonarQube for static code analysis and Quality Gate validation.
- **Security Scanning:** Integrated Trivy for filesystem and Docker image vulnerability scanning.
- **Containerization:** Built and managed application Docker images using Docker and Docker Hub.
- **GitOps:** Implemented continuous deployment using Argo CD to synchronize Kubernetes manifests from GitHub with AWS EKS.
- **AWS Infrastructure & Application Access:** Deployed the application on Amazon EKS using EC2 worker nodes, IAM, and EBS. Configured AWS Application Load Balancer, Route 53, and AWS Certificate Manager for external access and HTTPS.
- **Horizontal Pod Autoscaling:** Configured HPA based on CPU and memory utilization to automatically scale application pods.
- **Canary Deployment:** Implemented Stable and Canary deployments with ALB traffic distribution and Jenkins-based promotion of tested images.
- **Monitoring:** Implemented Prometheus and Grafana with Node Exporter, Blackbox Exporter, and PostgreSQL Exporter for infrastructure, endpoint, and database monitoring.
- **Network Security:** Implemented Kubernetes Network Policies to control communication between application components and PostgreSQL.
- **Kubernetes RBAC:** Configured Admin, General, and Read-only access levels using ServiceAccounts, Roles, ClusterRoles, RoleBindings, and separate kubeconfig files.

### Technology Stack

| Category | Tools & Technologies |
|---|---|
| Cloud Platform | AWS (EKS, EC2, IAM, EBS, Route 53, ACM) |
| Frontend | React.js |
| Backend | Go |
| Database | PostgreSQL |
| CI/CD | Jenkins |
| Version Control | Git, GitHub |
| Code Quality | SonarQube |
| Security Scanning | Trivy |
| Containerization | Docker, Docker Hub |
| Orchestration | Kubernetes, AWS EKS |
| GitOps | Argo CD |
| Package Management | Helm |
| Load Balancing | AWS ALB, AWS Load Balancer Controller |
| Monitoring | Prometheus, Grafana, Node Exporter, Blackbox Exporter, PostgreSQL Exporter |
| Security | Kubernetes RBAC, Network Policies |

### Project Documentation

Detailed implementation guides, architecture diagrams, configuration files, and validation steps are maintained in the respective documentation sections of this repository.

> **Note:** Replace all `<VERSION>`, `<your-server-ip>`, `<jenkins-ip>`, `<sonar-ip-address>`, and similar placeholders with your actual values.

# Architecture Diagram

![Architecture Diagram](screenshot/Architecture_diagram_travelBooking.png)

## End-to-End Microservices CI/CD & Deployment Flow
```bash
                              Developer
                                  |
                                  ▼
                         Initial Code Push
                                  |
                                  ▼
                         GitHub Main Branch
                                  |
                                  ▼
                    Jenkins CI/CD (6 Separate Jobs)
                                  |
       ┌──────────────────────────┼──────────────────────────┐
       |                          |                          |
       ▼                          ▼                          ▼
 Frontend Pipeline          User Service Pipeline      Search Service Pipeline
 (React.js / Node.js)       (Go / Port 3001)            (Go / Port 3002)
       |                          |                          |
       └──────────────────────────┼──────────────────────────┘
                                  |
       ┌──────────────────────────┼──────────────────────────┐
       |                          |                          |
       ▼                          ▼                          ▼
 Booking Service Pipeline   Payment Service Pipeline   Notification Pipeline
 (Go / Port 3003)           (Go / Port 3004)            (Go / Port 3005)
       |                          |                          |
       └──────────────────────────┼──────────────────────────┘
                                  |
                                  ▼
                     SERVICE-SPECIFIC CI PIPELINE
                                  |
                                  ▼
                         Checkout Source Code
                                  |
                                  ▼
                    Dependency Installation / Download
                         (NPM / Go Modules)
                                  |
                                  ▼
                            Unit Testing
                         (NPM / Go Test)
                                  |
                                  ▼
                       SonarQube Code Analysis
                                  |
                                  ▼
                            Quality Gate
                                  |
                                  ▼
                       Trivy File System Scan
                                  |
                                  ▼
                        Docker Image Build
                                  |
                                  ▼
                        Trivy Image Scan
                                  |
                                  ▼
                      Push Image to Docker Hub
                                  |
                                  ▼
                   Update Kubernetes Image Tag
                       (Service Deployment YAML)
                                  |
                                  ▼
                      Push Updated YAML to GitHub
                                  |
                                  ▼
                           Argo CD (GitOps)
                                  |
                                  ▼
                         AWS EKS Cluster
                                  |
                                  ▼
                     Kubernetes Deployments
                                  |
          ┌──────────────────────┼──────────────────────┐
          |                      |                      |
          ▼                      ▼                      ▼
    Frontend Pods          Go Microservices       PostgreSQL StatefulSet
                           ┌────────────────┐              |
                           │ User Service   │              ├── userdb
                           │ Search Service │              ├── searchdb
                           │ Booking Service│              ├── bookingdb
                           │ Payment Service│              ├── paymentdb
                           │ Notification   │              └── notificationdb
                           └────────────────┘
                                  |
                                  |
                                  ▼
                     AWS ALB Ingress Controller
                                  |
                    ┌─────────────┴─────────────┐
                    |                           |
                    ▼                           ▼
                Route 53                  AWS Certificate
                (DNS)                     Manager (ACM)
                    |                           |
                    └─────────────┬─────────────┘
                                  |
                                  ▼
                         HTTPS (SSL/TLS)
                                  |
                                  ▼
                         cloudmella.store
                                  |
                                  ▼
                    Travel Booking Application
                                  |
                                  ▼
                       Prometheus + Grafana
                            (Monitoring)
```

## Microservices
|Service | Language |	Port |	Database |	Purpose|
| :---   | :---     | :--- |  :---     |  :---   |    
|Frontend |	React.js |	80 |	-	 |User interface|
|User Service |	Go |	3001 |	userdb |	Registration, login, JWT auth |
|Search Service |	Go |	3002 |	searchdb |	Flight & hotel search|
|Booking Service |	Go |	3003 |	bookingdb |	Create & manage bookings|
|Payment Service |	Go |	3004 |	paymentdb |	Payment processing|
|Notification Service |	Go |	3005 |	notificationdb |	Booking notifications|
|PostgreSQL |	-	 |5432 |	5 DBs |	Data storage (StatefulSet)|

## Project Structure

```bash
MicroService-TravelBooking/
│
├── Jenkinsfile/
│   │
│   ├── frontend
│   ├── userservice
│   ├── searchservice
│   ├── bookingservice
│   ├── paymentservice
│   └── notificationservice

|
k8s/
│
├── database/
│   ├── postgres-initdb-configmap.yaml
│   ├── postgres-pvc.yaml
│   ├── postgres-secret.yaml
│   ├── postgres-service.yaml
│   ├── postgres-statefulset.yaml
│   └── postgres-storageclass.yaml
│
├── infrastructure/
│   ├── ingress.yaml
│   └── namespace.yaml
│
└── microservices/
│    │
│    ├── booking-service/
│    │   ├── booking-service-configmap.yaml
│    │   ├── booking-service-deployment.yaml
│    │   ├── booking-service-secret.yaml
│    │   └── booking-service-service.yaml
│    │
│    ├── frontend/
│    │   ├── frontend-deployment.yaml
│    │   └── frontend-service.yaml
│    │
│    ├── notification-service/
│    │   ├── notification-service-configmap.yaml
│    │   ├── notification-service-deployment.yaml
│    │   ├── notification-service-secret.yaml
│    │   └── notification-service-service.yaml
│    │
│    ├── payment-service/
│    │   ├── payment-service-configmap.yaml
│    │   ├── payment-service-deployment.yaml
│    │   ├── payment-service-secret.yaml
│    │   └── payment-service-service.yaml
│    │
│    ├── search-service/
│    │   ├── search-service-configmap.yaml
│    │   ├── search-service-deployment.yaml
│    │   ├── search-service-secret.yaml
│    │   └── search-service-service.yaml
│    │
│    └── user-service/
│        ├── user-service-configmap.yaml
│        ├── user-service-deployment.yaml
│        ├── user-service-secret.yaml
│        └── user-service-service.yaml
│
├── microservicecode/
│   │
│   ├── frontend/               # React.js frontend
│   ├── user-service/           # Go — user management & JWT auth
│   ├── search-service/         # Go — flight & hotel search with Redis cache 
│   ├── booking-service/        # Go — booking management
│   ├── payment-service/        # Go — payment processing
│   └── notification-service/   # Go — notifications
|
└── README.md

```

## Table of Contents

* [Prerequisites](#prerequisites)
* [System Update & Common Packages](#system-update--common-packages)
* [Java](#java)
* [Jenkins](#jenkins)
* [Docker](#docker)
* [Trivy](#trivy-vulnerability-scanner)
* [Jenkins Plugins to Install](#jenkins-plugins-to-install)
* [Jenkins Credentials to Store](#jenkins-credentials-to-store)
* [Jenkins Tools Configuration](#jenkins-tools-configuration)
* [Jenkins System Configuration](#jenkins-system-configuration)
* [EKS ALB Ingress Kubernetes Setup Guide](#eks-alb-ingress-kubernetes-setup-guide)
* [Prometheus, Node Exporter & Grafana Setup Guide](#prometheus-node-exporter-grafana-setup-guide)
* [Installing Argo CD](#installing-argo-cd)

---

### Ports to Enable in Security Group

| Service | Port |
| :--- | :--- |
| HTTP | 80 |
| HTTPS | 443 |
| SSH | 22 |
| Jenkins | 8080 |
| SonarQube | 9000 |
| Prometheus | 9090 |
| Node Exporter | 9100 |
| Grafana | 3000 |
---

## Prerequisites
---

This guide assumes an Ubuntu/Debian-like environment and sudo privileges.

---
## System Update & Common Packages

```bash
sudo apt update -y
sudo apt upgrade -y
```
**First**: refresh the package list

**Second**: install available updates

```bash
# Common tools

sudo apt install -y bash-completion wget git zip unzip curl jq net-tools build-essential ca-certificates apt-transport-https gnupg fontconfig
```
---
**Reload bash completion if needed:**
```bash
source /etc/bash_completion
```
`bash-completion` is a package that makes TAB auto-completion work better in the Linux terminal. After installing bash-completion you can press TAB button for auto-completion. For example, cd /etc/apa + TAB → cd /etc/apache2/.

# Install latest Git:

```bash
sudo add-apt-repository ppa:git-core/ppa
sudo apt update
sudo apt install git -y
```

---
# Java

Install OpenJDK 21:

```bash
# OR OpenJDK 21
sudo apt install -y openjdk-21-jdk
```
Verify:
```bash
java --version
```
```ssh
readlink -f $(which java)
/usr/lib/jvm/java-21-openjdk-amd64/bin/java
```
**Note:** In the jenkins tool configuration we need to use in Java_Home= /usr/lib/jvm/java-21-openjdk-amd64

---
# Jenkins
Official docs: [https://www.jenkins.io/doc/book/installing/linux/](https://www.jenkins.io/doc/book/installing/linux/)
```bash
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc]" \
  https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null
```
```bash
sudo apt update
sudo apt install jenkins
sudo systemctl enable --now jenkins
sudo systemctl start jenkins
sudo systemctl status jenkins
```
Initial admin password:
```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```
Then open: [http://your-server-ip:8080](http://your-server-ip:8080)

**Note**: Jenkins requires a compatible Java runtime. Check the Jenkins documentation for supported Java versions.

---
# Docker
Official docs: [https://docs.docker.com/engine/install/ubuntu/](https://docs.docker.com/engine/install/ubuntu/)
```bash
# Add Docker's official GPG key:
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt update

# Install the Docker packages.
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# Add user to docker group (log out / in or newgrp to apply)
sudo usermod -aG docker $USER
newgrp docker
docker ps
```

If Jenkins needs Docker access:

```bash
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins
```

Check Docker status:
```bash
sudo systemctl status docker
```
---

# Trivy (Vulnerability Scanner)
Docs: [https://trivy.dev/docs/latest/getting-started/installation/](https://trivy.dev/docs/latest/getting-started/installation/)
```bash
sudo apt-get install wget apt-transport-https gnupg lsb-release
wget -qO - https://aquasecurity.github.io/trivy-repo/deb/public.key | sudo apt-key add -
echo deb https://aquasecurity.github.io/trivy-repo/deb $(lsb_release -sc) main | sudo tee -a /etc/apt/sources.list.d/trivy.list
sudo apt-get update
sudo apt-get install -y trivy


trivy --version
```
---

# Jenkins Plugins to Install
* Email Extension Template Plugin
* Pipeline: Stage View Plugin
* GO plugins
* NodeJS plugins
* SonarQube Scanner for Jenkins
* Prometheus metrics plugin
* Docker API Plugin
* Docker Commons Plugin
* Docker Pipeline
* Docker plugin
* docker-build-step

# SonarQube Docker Container Run for Analysis

```bash
docker run -d --name sonarqube \
  -p 9000:9000 \
  -v sonarqube_data:/opt/sonarqube/data \
  -v sonarqube_logs:/opt/sonarqube/logs \
  -v sonarqube_extensions:/opt/sonarqube/extensions \
  sonarqube:lts-community
```
# Jenkins Credentials to Store
| Purpose | ID | Type | Notes
| :--- | :--- | :--- | :--- |
|Email | email-creds | Username/app | App Password |	
SonarQube | sonar-token | Secret text | From SonarQube application
Docker Hub | dockerhub-creds | Secret text | From your Docker Hub profile
GitHub | github-creds | Username/app | git hub token 

Webhook example:
`http://<jenkins-ip>:8080/sonarqube-webhook/`

**Note:** Create the webhook in the SonarQube

# Jenkins Tools Configuration
* JDK
* SonarQube Scanner installations [sonar-scanner]
* Docker installations

# Jenkins System Configuration
**SonarQube servers:**
* Name: sonar-server
* URL: http://:9000
* Credentials: Add from Jenkins credentials

# Extended E-mail Notification:
* SMTP server: smtp.gmail.com
* SMTP Port: 465
* Use SSL
* Default user e-mail suffix: @gmail.com

# E-mail Notification:
* SMTP server: smtp.gmail.com
* Default user e-mail suffix: @gmail.com
* Use SMTP Authentication: Yes
* User Name: example@gmail.com
* Password: Use credentials
* Use TLS: Yes
* SMTP Port: 587
* Reply-To Address: example@gmail.com

---

## Now See the configuration pipeline of the jenkins
## EKS ALB Ingress Kubernetes Setup Guide 
## EKS cluster setup and ALB Ingress Kubernetes Setup Guide

This guide covers the installation and setup for AWS CLI, kubectl, eksctl, and helm, and creating/configuring an EKS cluster with AWS Load Balancer Controller.

---
# 1. AWS CLI Installation
Refer: [AWS CLI installation guide](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)
```bash
sudo apt install -y unzip
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
```
---
# 2. kubectl Installation
Refer: [kubectl Installation Guide](https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/)
```bash
sudo apt-get update
# apt-transport-https may be a dummy package; if so, you can skip that package
sudo apt-get install -y apt-transport-https ca-certificates curl gnupg

# If the folder `/etc/apt/keyrings` does not exist, it should be created before the curl command, read the note below.
# sudo mkdir -p -m 755 /etc/apt/keyrings
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.33/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
sudo chmod 644 /etc/apt/keyrings/kubernetes-apt-keyring.gpg # allow unprivileged APT programs to read this keyring

# This overwrites any existing configuration in /etc/apt/sources.list.d/kubernetes.list
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.33/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list
sudo chmod 644 /etc/apt/sources.list.d/kubernetes.list   # helps tools such as command-not-found to work correctly

sudo apt-get update
sudo apt-get install -y kubectl bash-completion

# Enable kubectl auto-completion
echo 'source <(kubectl completion bash)' >> ~/.bashrc
echo 'alias k=kubectl' >> ~/.bashrc
echo 'complete -F __start_kubectl k' >> ~/.bashrc

# Apply changes immediately
source ~/.bashrc
```
---
# 3. eksctl Installation
Refer: [eksctl Installation Guide](https://docs.aws.amazon.com/eks/latest/eksctl/installation.html)
```bash
# for ARM systems, set ARCH to: `arm64`, `armv6` or `armv7`
ARCH=amd64
PLATFORM=$(uname -s)_$ARCH

curl -sLO "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_$PLATFORM.tar.gz"

# (Optional) Verify checksum
curl -sL "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_checksums.txt" | grep $PLATFORM | sha256sum --check

tar -xzf eksctl_$PLATFORM.tar.gz -C /tmp && rm eksctl_$PLATFORM.tar.gz

sudo install -m 0755 /tmp/eksctl /usr/local/bin && rm /tmp/eksctl

# Install bash completion
sudo apt-get install -y bash-completion

# Enable eksctl auto-completion
echo 'source <(eksctl completion bash)' >> ~/.bashrc
echo 'alias e=eksctl' >> ~/.bashrc
echo 'complete -F __start_eksctl e' >> ~/.bashrc

# Apply changes immediately
source ~/.bashrc
```
---
# 4. Helm Installation
Refer: [Helm Installation Guide](https://helm.sh/docs/intro/install/)
```bash
sudo apt-get install curl gpg apt-transport-https --yes
curl -fsSL https://packages.buildkite.com/helm-linux/helm-debian/gpgkey | gpg --dearmor | sudo tee /usr/share/keyrings/helm.gpg > /dev/null
echo "deb [signed-by=/usr/share/keyrings/helm.gpg] https://packages.buildkite.com/helm-linux/helm-debian/any/ any main" | sudo tee /etc/apt/sources.list.d/helm-stable-debian.list
sudo apt-get update
sudo apt-get install helm bash-completion

# Enable Helm auto-completion
echo 'source <(helm completion bash)' >> ~/.bashrc
echo 'alias h=helm' >> ~/.bashrc
echo 'complete -F __start_helm h' >> ~/.bashrc

# Apply changes immediately
source ~/.bashrc
```

# 5. AWS CLI Configuration
```bash
aws configure
aws configure list
```
Create the User and apply the policy on it "AdministratorAccess"

# 6. Create EKS Cluster and Nodegroup (Try-This)
```bash
sudo eksctl create cluster --name chetan-cluster2026 --region us-west-2 --version 1.33 --node-type t3.medium --nodes 2  --nodes-min 2 --nodes-max 4 --node-volume-size 30 --zones us-west-2a,us-west-2b
```

# 7. Update kubeconfig
```bash
sudo aws eks update-kubeconfig --name chetan-cluster2026 --region us-west-2
```

# 8. Associate IAM OIDC Provider
```bash
sudo eksctl utils associate-iam-oidc-provider --cluster chetan-cluster2026 --approve
```
████████████████████████████████████████████████████████████████████████████████████████

# Install and Configure AWS Load Balancer Controller on Amazon EKS


**1. Create IAM Policy for AWS Load Balancer Controller**

New policy link: [AWS EKS LBC Policy](https://docs.aws.amazon.com/eks/latest/userguide/lbc-manifest.html)

```bash
sudo curl -O https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/v2.13.3/docs/install/iam_policy.json

sudo aws iam create-policy \
  --policy-name AWSLoadBalancerControllerIAMPolicy \
  --policy-document file://iam_policy.json
```

**2. Create IAM Service Account**

Replace <ACCOUNT_ID> with your AWS account ID.
```bash
sudo eksctl create iamserviceaccount \
  --cluster=chetan-cluster2026 \
  --namespace=kube-system \
  --name=aws-load-balancer-controller \
  --attach-policy-arn=arn:aws:iam::<ACCOUNT_ID>:policy/AWSLoadBalancerControllerIAMPolicy \
  --override-existing-serviceaccounts \
  --region us-west-2 \
  --approve
```

**3. Install AWS Load Balancer Controller via Helm**
```bash
helm repo add eks https://aws.github.io/eks-charts
helm repo update eks

helm install aws-load-balancer-controller eks/aws-load-balancer-controller -n kube-system \
  --set clusterName=chetan-cluster2026 \
  --set serviceAccount.create=false \
  --set serviceAccount.name=aws-load-balancer-controller \
  --set region=us-west-2 \
  --version 1.13.3
```

**Optional:** List available versions:
```bash
helm search repo eks/aws-load-balancer-controller --versions
helm list -A
```

**Verify installation:**
```bash
kubectl get deployment -n kube-system aws-load-balancer-controller
```
---

████████████████████████████████████████████████████████████████████████████████████████

# Jenkins & SonarQube – Nginx Reverse Proxy with HTTPS

This explains how to expose Jenkins and SonarQube running on an AWS EC2 instance through custom domain names using Nginx as a Reverse Proxy.

Instead of accessing applications through EC2 public IP addresses and port numbers, we configure domain names with HTTPS.

---

## **1. Install Nginx**

Install Nginx on the EC2 instance.

```bash
apt update
apt install nginx -y
```

**Enable Nginx to start automatically after system reboot.**

```bash
systemctl enable nginx
```

**Start Nginx:**

```bash
systemctl start nginx
```

**Verify Nginx status:**

```bash
systemctl status nginx
```

---

## **2. Configure Nginx Reverse Proxy**

Create a new Nginx configuration file for Jenkins and SonarQube.

```bash
vim /etc/nginx/sites-available/jenkins-sonarqube
```

### Jenkins and SonarQube Configuration

```nginx
server {
    listen 80;
    server_name jenkins.cloudmella.store;

    location / {
        proxy_pass http://127.0.0.1:8080;

        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";

        proxy_read_timeout 90;
    }
}

server {
    listen 80;
    server_name sonarqube.cloudmella.store;

    location / {
        proxy_pass http://127.0.0.1:9000;

        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_read_timeout 90;
    }
}
```

---

## **3. Enable Nginx Configuration**

Create a symbolic link to enable the configuration.

```bash
ln -s /etc/nginx/sites-available/jenkins-sonarqube /etc/nginx/sites-enabled/
```

**Test the Nginx configuration.**

```bash
nginx -t
```

If the configuration test is successful, reload Nginx.

```bash
systemctl reload nginx
```

**Check Nginx status:**

```bash
systemctl status nginx
```

**Note:** If the default Nginx site conflicts with your configuration, disable it after verifying that it is not required.

```bash
rm /etc/nginx/sites-enabled/default

nginx -t

systemctl reload nginx
```

---

## **4. Configure Route 53 DNS**

Open the AWS Management Console.

**Navigate to:**

Route 53 → Hosted Zones → cloudmella.store

Create the following DNS records.

| **Record Name** | **Record Type** | **Value** |
|---|---|---|
| jenkins | A | EC2 Elastic IP |
| sonarqube | A | EC2 Elastic IP |

Both DNS records should point to the same EC2 Elastic IP address.

### DNS Resolution Verification

Run the following commands:

**Jenkins:**

```bash
nslookup jenkins.cloudmella.store
```

**SonarQube:**

```bash
nslookup sonarqube.cloudmella.store
```

Both domain names should resolve to the EC2 Elastic IP address.

---

## **5. Install Certbot for SSL**

Install Certbot and its Nginx plugin.

```bash
apt update
apt install certbot python3-certbot-nginx -y
```

Certbot automatically configures SSL certificates and updates the Nginx configuration.

### Generate SSL Certificates

Execute:

```bash
certbot --nginx -d jenkins.cloudmella.store -d sonarqube.cloudmella.store
```

Certbot obtains SSL certificates from Let's Encrypt and configures HTTPS in Nginx.

### SSL Certificate Renewal Test

Let's Encrypt certificates are valid for a limited period. Certbot can automatically renew them.

**Test automatic renewal:**

```bash
certbot renew --dry-run
```

A successful dry run confirms that the renewal process can work.

### Security Recommendation

Do not expose Jenkins port 8080 or SonarQube port 9000 publicly.

Nginx should handle external HTTP/HTTPS requests and forward them internally to the respective application ports.

---

## **6. Verify Application Access**

After completing the configuration, access both applications through HTTPS.

**Jenkins:**

[https://jenkins.cloudmella.store](https://jenkins.cloudmella.store)

**SonarQube:**

[https://sonarqube.cloudmella.store](https://sonarqube.cloudmella.store)

---

## **7. Useful Troubleshooting Commands**

### View Nginx Error Logs

```bash
tail -f /var/log/nginx/error.log
```

### View Nginx Access Logs

```bash
tail -f /var/log/nginx/access.log
```

### Check Jenkins Port

```bash
ss -tulnp | grep 8080
```

### Check SonarQube Port

```bash
ss -tulnp | grep 9000
```

### Check SSL Certificates

```bash
certbot certificates
```

### Test SSL Renewal

```bash
certbot renew --dry-run
```


████████████████████████████████████████████████████████████████████████████████████████

# Installing Argo CD on the eks cluster
Docs: [https://www.eksworkshop.com/docs/automation/gitops/argocd/access_argocd](https://www.eksworkshop.com/docs/automation/gitops/argocd/access_argocd)

Docs: [https://github.com/argoproj/argo-helm](https://github.com/argoproj/argo-helm)

# Argocd installation via helm chart
```bash
sudo helm repo add argo https://argoproj.github.io/argo-helm
sudo helm repo update
```
```bash
sudo kubectl create namespace argocd 
sudo helm install argocd argo/argo-cd --namespace argocd
sudo kubectl get all -n argocd 
sudo kubectl patch svc argocd-server -n argocd -p '{"spec": {"type": "LoadBalancer"}}' 
```
# Below is the command to get the loadbalancer of the argocd alb url
```bash
sudo kubectl get svc -n argocd

```
  Username: admin
```bash
sudo kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
```

---
████████████████████████████████████████████████████████████████████████████████████████

# Installed kube-prometheus-stack using Helm on the EKS cluster

**Add Prometheus Helm repository**

```bash 
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
```

**Updates the local Helm repository index to download the latest available chart information**

```bash
helm repo update
```

**Searches for the kube-prometheus-stack Helm chart and displays its available versions**

```bash
helm search repo prometheus-community/kube-prometheus-stack
```

**Create monitoring namespace**

```bash
kubectl create namespace monitoring
```

**Install Prometheus and Grafana**

```bash
helm install monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --set 'grafana.grafana\.ini.server.root_url=https://cloudmella.store/grafana/' \
  --set 'grafana.grafana\.ini.server.serve_from_sub_path=true' \
  --set prometheus.prometheusSpec.externalUrl=https://cloudmella.store/prometheus/ \
  --set prometheus.prometheusSpec.routePrefix=/prometheus \
  --set alertmanager.alertmanagerSpec.externalUrl=https://cloudmella.store/alertmanager/ \
  --set alertmanager.alertmanagerSpec.routePrefix=/alertmanager \
  --wait
```

```bash
helm pull prometheus-community/kube-prometheus-stack --untar
```
**Kubernetes Ingress Configuration for Grafana, Prometheus using AWS ALB**

configures Kubernetes Ingress to route incoming HTTPS requests from the AWS ALB to the appropriate backend services (Grafana, Prometheus, and Alertmanager) based on their URL paths. This allows all three monitoring applications to be accessed through the same domain, https://cloudmella.store, without exposing separate public ports.

Add the following paths to the Ingress configuration.

YAML file where configuration is done in the below file 

`monitoring-ingress.yaml`

**Grafana**

```bash
- path: /grafana
  pathType: Prefix
  backend:
    service:
      name: monitoring-grafana
      port:
        number: 80
```

**Prometheus**

```bash
- path: /prometheus
  pathType: Prefix
  backend:
    service:
      name: monitoring-kube-prometheus-prometheus
      port:
        number: 9090
```

`https://cloudmella.store/prometheus`

`https://cloudmella.store/grafana`

---
# PostgreSQL Monitoring using Prometheus Exporter on AWS EKS

**Step1: Configure PostgreSQL Exporter**

Create the values file:

```bash
vim postgres-exporter-values.yaml
```
Add the following configuration:

```yaml
config:
  datasource:
    host: postgres-service.travel-booking.svc.cluster.local
    port: "5432"
    userSecret:
      name: postgres-secret
      key: POSTGRES_USER
    passwordSecret:
      name: postgres-secret
      key: POSTGRES_PASSWORD
    database: postgres
    sslmode: disable

serviceMonitor:
  enabled: true
  namespace: monitoring
  interval: 30s
  labels:
    release: monitoring
```

**Step2: Check Helm PostgreSQL Charts**

Search for PostgreSQL-related Helm charts:
```bash
helm search repo postgresql
```
**Step 3: Configure Kubernetes Secret**

Why do we need to copy the Secret?

Our PostgreSQL Secret is available in the travel-booking namespace, whereas PostgreSQL Exporter is deployed in the monitoring namespace.

Kubernetes Secrets are namespace-specific. A Pod in the monitoring namespace cannot directly reference a Secret from travel-booking.

Therefore, we create a namespace-local copy.

Run:
```bash
kubectl get secret postgres-secret -n travel-booking -o json \
| jq 'del(.metadata.namespace,.metadata.resourceVersion,.metadata.uid,.metadata.creationTimestamp,.metadata.managedFields)' \
| kubectl apply -n monitoring -f -
```

Verify:

```kubectl get secret postgres-secret -n monitoring```

Expected:

|NAME | TYPE | DATA |
|:--- | :--- | :--- |
|postgres-secret | Opaque | 3|

**Security note:** This command copies the existing Secret, including its data. For a long-term production solution, AWS Secrets Manager with External Secrets Operator can manage the Secret synchronization automatically.

**Step 4: Install PostgreSQL Exporter using Helm**
```bash
helm install prometheus-exporter prometheus-community/prometheus-postgres-exporter --namespace monitoring -f https://raw.githubusercontent.com/ChetanSingh673/MicroService-TravelBooking/main/k8s-test/postgres-exporter-values.yaml
```

**Step 5: Verify Helm Installation**

Check the Helm releases:
```bash
helm list -n monitoring
```
Check PostgreSQL Exporter Pod:
```bash
kubectl get pods -n monitoring | grep postgres
```
Check the Service:
```bash
kubectl get svc -n monitoring | grep postgres
```
Check the ServiceMonitor:
```bash
kubectl get servicemonitor -n monitoring --show-labels
```
Verify that the PostgreSQL Exporter ServiceMonitor has:

```release: monitoring```

**Step 6: To check whether PostgreSQL is UP or DOWN using Prometheus metrics through its HTTP API.**

```bash
curl -s 'https://cloudmella.store/prometheus/api/v1/query?query=pg_up'
```

**`Expected Output:`**

`{**"status":"success"**,"data":{"resultType":"vector","result":[{"metric":{"__name__":"pg_up","container":"prometheus-postgres-exporter","endpoint":"http","instance":"192.168.18.111:9187","job":"prometheus-exporter-prometheus-postgres-exporter","namespace":"monitoring","pod":"prometheus-exporter-prometheus-postgres-exporter-86c89fbdfmgbkr","service":"prometheus-exporter-prometheus-postgres-exporter"},"value":[1796118331.605,"1"]}]}}`

---

![Architecture Diagram](screenshot/monitoring_13115.png)

---

# Blackbox Monitoring – Application and Endpoint Availability

Implemented Blackbox Exporter monitoring in the TravelBooking microservices project using Prometheus and Kubernetes to monitor application availability and endpoint connectivity.

Configured multiple probe types to monitor public HTTPS endpoints, internal Stable and Canary services, DNS resolution, and ICMP reachability.

**Key Highlights:**
- Configured five Blackbox probe modules: HTTP, HTTPS, TCP, DNS, and ICMP.
- Monitors the public TravelBooking website using HTTPS.
- Monitors Jenkins and SonarQube HTTPS endpoints.
- Monitors all six Stable endpoints: Frontend and five backend microservices.
- Monitors all six Canary endpoints: Frontend and five backend microservices.
- Checks DNS resolution for `cloudmella.store` using Kubernetes DNS.
- Monitors ICMP reachability of the public domain.
- Configured Prometheus Probe resources with a 30-second monitoring interval.
- Uses Prometheus and Grafana to monitor probe results and endpoint availability.

**Detailed Documentation:** [Blackbox Monitoring Configuration](docs/monitoring/blackbox-monitoring.md)

**Kubernetes YAML Files:** All Blackbox Exporter values and Probe configurations are maintained in the [`TravelBooking-Monitoring/`](https://github.com/ChetanSingh673/MicroService-TravelBooking/tree/main/k8s/blackbox) directory.

# Dashboard id
* Node_Exporter 1860 Docs: https://grafana.com/grafana/dashboards/1860-node-exporter-full/
* jenkins 9964 Docs: https://grafana.com/grafana/dashboards/9964-jenkins-performance-and-health-overview/
* kubernetes 17119 Docs: https://grafana.com/grafana/dashboards/18283-kubernetes-dashboard/

---
# Delete the EKS Cluster

```bash
eksctl delete cluster --name chetan-cluster2026 --region ap-south-1 
```
---
# Screenshots
![Architecture Diagram](screenshot/website1.png)
![Architecture Diagram](screenshot/website2.png)
![Architecture Diagram](screenshot/jenkins_job.png)
![Architecture Diagram](screenshot/jenkins_job_stage.png)
![Architecture Diagram](screenshot/sonarqube1.png)
![Architecture Diagram](screenshot/dcoker_image.png)
![Architecture Diagram](screenshot/argocd.png)
![Architecture Diagram](screenshot/route53.png)
![Architecture Diagram](screenshot/LB.png)
![Architecture Diagram](screenshot/monitoring_15661_3.png)
![Architecture Diagram](screenshot/monitoring_22523.png)

████████████████████████████████████████████████████████████████████████████████████████
████████████████████████████████████████████████████████████████████████████████████████
████████████████████████████████████████████████████████████████████████████████████████

---

# Validation and Testing:

## 1. HPA – CPU Stress Testing And Automatic Scaling

The Booking Service CPU utilization is increased by running a continuous CPU stress loop inside the pod. When CPU utilization exceeds the HPA target of 50%, Kubernetes automatically scales up the number of pods.
Once CPU utilization decreases below 50%, HPA automatically scales down the additional pods after the configured stabilization period.
```bash
kubectl exec -it booking-service-deployment-6f7d59d7d8-z94bp -n travel-booking -- sh
```
/app # while true; do :; done

Generate CPU load inside Booking Service with above command.

Monitor CPU Utilization
```bash
kubectl top pods -n travel-booking
```
![Architecture Diagram](screenshot/HPA-Test-CPU-increase-for-booking-microservice.png)
![Architecture Diagram](screenshot/HPA-pod-increase.png)

## 2. Canary Deployment Strategy

**1. Objective**

Implemented Canary Deployment for my TravelBooking project using Jenkins, Docker, Kubernetes (AWS EKS), and AWS Application Load Balancer (ALB). The main goal is to deploy a new application version without affecting the existing stable version. When I select `canary` in Jenkins, it builds a new Docker image, pushes it to Docker Hub, and deploys it as a separate Canary deployment in Kubernetes. The existing Stable deployment continues running normally. AWS ALB distributes incoming traffic between Stable (60%) and Canary (40%) versions. This helps me test the new version with a small percentage of real traffic. Once the Canary version works successfully, I select `promote-to-stable` in Jenkins. It reuses the same tested Canary Docker image instead of building a new one and updates the Stable deployment. Kubernetes performs a rolling update to replace the old version with the new one. This approach helps me deploy new versions safely, reduce deployment risks, and maintain application availability.

**2. Deployment rules**

These are the two project rules:

- **`canary`** = Build a new Docker image and deploy it as Canary.
- **`promote-to-stable`** = Reuse the tested Canary image and update the Stable Deployment.

Promotion must not rebuild a different image. The image tested in Canary is the image promoted to Stable.

**3. Workflow**

```text
Jenkins parameter selection
          |
          +-------------------------------+
          |                               |
          v                               v
       canary                     promote-to-stable
          |                               |
          v                               v
 Build new Docker image             Reuse tested
          |                         Canary image
          v                               |
 Push image to registry                  v
          |                         Update Stable
          v                         Deployment image
 Deploy Canary                           |
          |                               v
          v                         Kubernetes rolling
 Test Canary version                    update
          |
          v
 ALB routes configured
 traffic to Stable and Canary
```

**4. Canary deployment**

When `canary` is selected in Jenkins:

1. Build a new Docker image.
2. Push the image to Docker Hub.
3. Deploy the new image using the Canary Kubernetes Deployment.
4. Keep the Stable Deployment running.
5. Route the configured percentage of traffic to Canary through the ALB.
6. Validate the Canary version before promotion.

The original project description records a traffic split of **Stable 60% / Canary 40%**. Verify the live Ingress annotations or traffic-routing configuration before assuming that split is currently active.

**5. Promote to Stable**

After Canary validation, select `promote-to-stable` in Jenkins:

1. Reuse the exact tested Canary image tag.
2. Update the Stable Deployment to use that image.
3. Allow Kubernetes to perform the configured rolling update.
4. Verify the Stable Deployment and application health.

Do not trigger a new image build as part of promotion.

**`Note:`** All Stable and Canary Deployment and Service YAML manifests for the five microservices are available in the [k8s/microservices/](https://github.com/ChetanSingh673/MicroService-TravelBooking/tree/main/k8s/microservices) directory.

---

# Kubernetes Security

## 1. Kubernetes Network Policy – Network Access Validation

Implemented Kubernetes Network Policies in the TravelBooking microservices project using AWS EKS and AWS VPC CNI to control communication between the frontend, five backend microservices, and PostgreSQL database.

**Key Highlights:**
- Implemented Default Deny rules for incoming and outgoing traffic.
- Allowed required communication between frontend and backend microservices.
- Restricted PostgreSQL access to authorized backend microservices.
- Allowed Kubernetes DNS (CoreDNS) communication.
- Configured Prometheus access for backend microservice metrics scraping.
- Enabled Network Policy support in the AWS VPC CNI add-on.

**Detailed Documentation:** [Kubernetes Network Policy – Network Traffic Control](docs/security/kubernetes-network-policies.md)

**Kubernetes YAML Files:** All Network Policy manifests are available in the [`network-policies/`](https://github.com/ChetanSingh673/MicroService-TravelBooking/tree/main/k8s/network-policies) directory.

## 2. Kubernetes RBAC – Role-Based Access Control

Implemented Kubernetes RBAC in the TravelBooking project using ServiceAccounts, Roles, ClusterRoles, RoleBindings, and ClusterRoleBindings to manage user access to the EKS cluster.

Created three separate access levels to provide permissions based on operational responsibilities.

**Key Highlights:**
- **Admin:** Full cluster-wide access to Kubernetes resources.
- **General:** Operational access within the `travel-booking` namespace, including viewing resources, checking logs, deleting pods, updating deployments, and scaling deployments.
- **Other (Read-only):** Read-only access to pods, logs, services, endpoints, events, ConfigMaps, deployments, and ReplicaSets.
- Created separate ServiceAccounts for each access level.
- Configured RoleBindings and ClusterRoleBindings to associate permissions with the respective ServiceAccounts.
- Generated ServiceAccount tokens and configured separate kubeconfig files for accessing the cluster with different permission levels.
- Applied the principle of least privilege by providing only the permissions required for each role.

**Detailed Documentation:** [Kubernetes RBAC Configuration](docs/security/rbac/kubernetes-rbac.md)

**Kubernetes YAML Files:** All RBAC manifests are available in the [`k8s/rbac/`](https://github.com/ChetanSingh673/MicroService-TravelBooking/tree/main/k8s/rbac) directory.

**Kubeconfig Files:** Separate kubeconfig configurations are maintained for Admin, General, and Other users.

