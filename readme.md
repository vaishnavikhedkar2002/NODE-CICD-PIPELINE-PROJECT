# Node.js Application Deployment using Jenkins CI/CD Pipeline 

## Project Overview

This project demonstrates a **complete CI/CD pipeline** for deploying a **Node.js application** using **Jenkins Pipeline.**

The pipeline automatically builds, deploys, and updates the application on a target server whenever changes are pushed to the GitHub repository.
 
The setup uses **two Ubuntu EC2 instances:**

- Jenkins Server – for CI/CD automation

- Target Server – for hosting the Node.js application

## Project Structure
```
nodejs-cicd-project/
│
├── app.js                
      Node.js application file
├── package.json          
      dependencies and scripts
├── Jenkinsfile           
      pipeline definition
└── README.md             
      documentation
```
## Services and Tools Used
1 . Jenkins

- Used as the CI/CD automation tool

- Executes pipeline defined in Jenkinsfile

- Handles build, deploy, and automation

- Listens for GitHub webhook triggers

2 . GitHub

- Source code repository

- Stores:

   - Node.js application code

   - Jenkinsfile

- Triggers Jenkins automatically via webhook on code push

3 . Node.js

- JavaScript runtime environment

- Executes backend application logic

- Runs application on port 3000

4 . npm (Node Package Manager)

- Installs project dependencies

- Manages packages defined in package.json

- Used by Jenkins during deployment

5 . PM2

- Production-grade Node.js process manager

- Keeps application running continuously

- Restarts app automatically after deployment

- Enables zero-downtime restarts

6 . Ubuntu Linux

- Operating system for:

  - Jenkins Server

  - Target Server

- Stable and widely used in production environments

7 . SSH (Secure Shell)

- Enables secure communication between Jenkins and Target Server

- Used to execute deployment commands remotely

- Authenticated using SSH private key stored in Jenkins credentials

8 . Git

- Version control system

- Tracks code changes

- Enables collaboration and rollback if needed

9 . GitHub Webhook

- Sends HTTP POST request to Jenkins

- Automatically triggers pipeline execution on every code push

- Enables real-time CI/CD automation

## Architecture Overview

```
Developer
   │
   │  (Code Push)
   ▼
GitHub Repository
   │
   │  (Webhook Trigger)
   ▼
Jenkins Server (Port 8080)
   │
   │  (SSH Deployment)
   ▼
Target Server (Port 3000)
   │
   ▼
Node.js Application (Live)
```
![alt text](<WhatsApp Image 2026-02-28 at 3.33.55 PM.jpeg>)

## Implementation Steps 

### STEP 1 : EC2 Instance Setup

- Created Ubuntu EC2 instances:

  - Jenkins

  - target-server

- Opened required ports:

  - 8080 → Jenkins

  - 3000 → Node.js application

  - 22 → SSH

![alt text](<Screenshot (130).png>)

### STEP 2 : Node.js App Repository
Created a GitHub repository containing:

- app.js

- package.json

- Jenkinsfile

![alt text](<Screenshot (138).png>)

![alt text](<Screenshot (139).png>)

### STEP 3: Setup Jenkins Server
Installed Jenkins
```
sudo apt update
sudo apt install fontconfig openjdk-21-jre
java -version
```
```
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc]" \
  https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null
```
```
sudo apt update
sudo apt install jenkins
sudo systemctl start jenkins
sudo systemctl enable jenkins
```
Access :
```
http://<Jenkins-Public-IP>:8080
```

### STEP 4 : Target Server Configuration
SSH into target server and run:
```
sudo apt update
sudo apt install nodejs npm -y
sudo npm install -g pm2
```
![alt text](<Screenshot (132).png>)

![alt text](<Screenshot (133).png>)

![alt text](<Screenshot (134).png>)

### STEP 5 : Jenkins Setup
- Access Jenkins:
```
http://<JENKINS_PUBLIC_IP>:8080
```
- Installed plugins:

  - Pipeline

  - SSH Agent

![alt text](<Screenshot (135).png>)

![alt text](<Screenshot (136).png>)

- Created Global Credentials:

   - Type: SSH Username with Private Key

   - ID: node-app-key

![alt text](<Screenshot (137).png>)

### STEP 6 : Jenkins Pipeline Configuration

- Created Pipeline Job: 

   node-cicd-pipeline

- Enabled:

  - GitHub hook trigger for GITScm polling

- SCM:

  - Git

  - Repository URL: GitHub repo

  - Script Path: Jenkinsfile

![alt text](<Screenshot (140).png>)

![alt text](<Screenshot (141).png>)

![alt text](<Screenshot (142).png>)

### STEP 7 : Jenkinsfile Responsibilities

- The Jenkins pipeline performs:

- Pull latest code from GitHub

- SSH into target server

- Install dependencies

- Restart application using PM2

- Ensure zero downtime deployment

### STEP 8 : Initial Deployment

- Clicked Build Now

- Verified application:
```
http://<TARGET_SERVER_PUBLIC_IP>:3000
```
![alt text](<Screenshot (143).png>)

### Automatic Deployment (Webhook)

Webhook Configuration

- GitHub → Repository Settings → Webhooks

- Payload URL:
```
http://<JENKINS_PUBLIC_IP>:8080/github-webhook/
```

![alt text](<Screenshot (144).png>)

- Content Type: application/json

- Saved webhook

![alt text](<Screenshot (145).png>)

- Auto Deployment Test

    - Modified app.js

    - Pushed changes to GitHub

![alt text](<Screenshot (147).png>)

    - Jenkins pipeline triggered automatically

    - Application updated instantly

![alt text](<Screenshot (146).png>)

### Project Outcomes
- Automated CI/CD pipeline implemented

- Zero manual deployment required

- Fast and reliable deployments

- Real-time update reflection

- Scalable and industry-standard setup
### Conclusion
This project successfully demonstrates the implementation of a complete CI/CD pipeline for deploying a Node.js application using Jenkins integrated with GitHub. The system automates the entire deployment lifecycle from code commit to live production update eliminating manual intervention and reducing the risk of human error.

By using a Jenkins Pipeline defined in a Jenkinsfile, the deployment process becomes structured, repeatable, and version-controlled. The integration of GitHub webhooks ensures that every code push automatically triggers the pipeline, enabling real-time continuous integration and continuous deployment. Secure SSH communication between the Jenkins server and the target server ensures safe and reliable remote execution of deployment steps.

The use of Node.js as the runtime environment and PM2 as the process manager ensures that the application remains stable, continuously running, and capable of handling updates with minimal downtime. This setup reflects real-world DevOps practices used in modern production environments.