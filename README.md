# Jenkins Documentation

## 🚀 Introduction to Jenkins

Jenkins is an open-source automation server used to automate software development processes such as building, testing, and deploying applications.

It is one of the most widely used DevOps tools for implementing Continuous Integration (CI) and Continuous Deployment (CD).

Official Website: https://www.jenkins.io/

---

## 📌 What is Jenkins?

Jenkins helps developers automate repetitive tasks in the software development lifecycle.

Using Jenkins, teams can:
- Build applications automatically
- Run automated tests
- Deploy applications to servers/cloud
- Monitor pipelines
- Integrate with DevOps tools

---

## 🔄 What is CI/CD?

### Continuous Integration (CI)

Continuous Integration is the practice of automatically integrating code changes into a shared repository multiple times a day.

### CI Workflow
1. Developer writes code
2. Pushes code to GitHub
3. Jenkins automatically detects changes
4. Jenkins builds the application
5. Automated tests are executed

### Benefits of CI
- Faster development
- Early bug detection
- Better code quality
- Reduced manual work

---

### Continuous Deployment (CD)

Continuous Deployment automates the deployment process after successful testing.

### CD Workflow
1. Build application
2. Run tests
3. Create artifact/docker image
4. Deploy to production server

### Benefits of CD
- Faster releases
- Reduced downtime
- Automated deployment
- Improved reliability

---

## 🏗️ Jenkins Architecture

```text
Developer
    ↓
GitHub Repository
    ↓
Jenkins Server
    ↓
Build Process
    ↓
Testing
    ↓
Deployment
    ↓
Production Server
```

---

## ⚙️ Jenkins Components

### 1. Jenkins Master

The Jenkins Master:
- Manages pipelines
- Schedules jobs
- Controls agents/nodes
- Monitors builds

---

### 2. Jenkins Agent (Node)

Agents execute the actual build and deployment tasks.

### Types of Agents
- Linux Agent
- Windows Agent
- Docker Agent
- Kubernetes Agent

---

### 3. Jenkins Job

A Jenkins Job is a task or automated process executed by Jenkins.

### Job Types
- Freestyle Project
- Pipeline Job
- Multibranch Pipeline
- Maven Project

---

## 📄 What is Jenkinsfile?

A Jenkinsfile is a text file that defines Jenkins Pipeline as Code using Groovy syntax.

It contains:
- Build stages
- Test stages
- Deployment stages
- Automation steps

---

## 🏗️ Jenkins Pipeline

A Jenkins Pipeline is a sequence of automated steps used for CI/CD.

### Pipeline Flow

```text
Code → Build → Test → Package → Deploy
```

---

## 📌 Types of Jenkins Pipelines

### 1. Declarative Pipeline

Simpler and recommended syntax.

### Example

```groovy
pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                echo 'Building Application'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing Application'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying Application'
            }
        }
    }
}
```

---

### 2. Scripted Pipeline

Advanced Groovy-based syntax.

### Example

```groovy
node {

    stage('Build') {
        echo 'Building Application'
    }

    stage('Test') {
        echo 'Testing Application'
    }

    stage('Deploy') {
        echo 'Deploying Application'
    }
}
```

---

## 🔧 Jenkins Pipeline Keywords

### `pipeline`

Defines the complete pipeline.

---

### `agent any`

Runs the pipeline on any available Jenkins node.

---

### `stages`

Contains multiple pipeline stages.

---

### `stage`

Defines a specific phase like Build or Test.

---

### `steps`

Contains commands executed inside a stage.

---

### `sh`

Executes Linux shell commands.

### Example

```groovy
sh 'ls -l'
```

---

### `echo`

Prints messages in Jenkins console.

### Example

```groovy
echo 'Build Started'
```

---

## 🐳 Jenkins with Docker

Jenkins integrates with Docker for containerized deployments.

### Docker Operations Using Jenkins
- Build Docker Image
- Run Docker Containers
- Push Image to Docker Hub

### Example Commands

```bash
docker build -t myapp .
```

```bash
docker run -d -p 80:80 myapp
```

---

## ☁️ Jenkins with AWS

Jenkins supports deployment on AWS cloud services.

### AWS Services
- EC2
- ECS
- EKS
- S3
- CodeDeploy

### Example EC2 Deployment

```bash
ssh ec2-user@server-ip
```

---

## 🔌 Jenkins Plugins

Plugins extend Jenkins functionality.

### Popular Plugins

| Plugin | Purpose |
|---|---|
| Git Plugin | GitHub Integration |
| Docker Plugin | Docker Integration |
| Maven Plugin | Maven Build Support |
| Pipeline Plugin | CI/CD Pipeline |
| Blue Ocean | Modern UI |
| SonarQube Plugin | Code Quality Analysis |

---

## 🖥️ Jenkins Installation on Linux

### Step 1: Install Java

```bash
sudo yum install java-17-amazon-corretto -y
```

---

### Step 2: Add Jenkins Repository

```bash
sudo wget -O /etc/yum.repos.d/jenkins.repo \
https://pkg.jenkins.io/redhat-stable/jenkins.repo
```

---

### Step 3: Import Jenkins Key

```bash
sudo rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io-2023.key
```

---

### Step 4: Install Jenkins

```bash
sudo yum install jenkins -y
```

---

### Step 5: Start Jenkins

```bash
sudo systemctl start jenkins
```

```bash
sudo systemctl enable jenkins
```

---

### Step 6: Check Jenkins Status

```bash
sudo systemctl status jenkins
```

---

## 🌐 Access Jenkins Dashboard

Open browser:

```text
http://<server-ip>:8080
```

---

## 🔑 Jenkins Initial Admin Password

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

---

## 📂 Common Jenkins Directories

| Directory | Purpose |
|---|---|
| /var/lib/jenkins | Jenkins Home |
| /var/log/jenkins | Jenkins Logs |
| /etc/sysconfig/jenkins | Jenkins Configuration |

---

## 📊 Advantages of Jenkins

- Open-source
- Easy automation
- Faster deployments
- Supports CI/CD
- Large plugin ecosystem
- Cross-platform support
- Scalable architecture

---

##  Limitations of Jenkins

- Complex UI for beginners
- Plugin dependency issues
- Requires maintenance
- Large pipelines can become complex

---

## 🛠️ Tools Commonly Integrated with Jenkins

- GitHub
- GitLab
- Docker
- Kubernetes
- Maven
- SonarQube
- Terraform
- Ansible
- AWS

---

## 📚 Common Jenkins Interview Questions

### What is Jenkins?

Jenkins is an open-source automation server used for CI/CD automation.

---

### What is Jenkins Pipeline?

A Jenkins Pipeline is a sequence of automated stages for building, testing, and deploying applications.

---

### Difference between CI and CD?

| CI | CD |
|---|---|
| Continuous Integration | Continuous Deployment |
| Automates build/testing | Automates deployment |

---

### What is Jenkinsfile?

A Jenkinsfile is a Pipeline as Code file used to define CI/CD workflows.

---

### What is `agent any`?

It tells Jenkins to run the pipeline on any available node.

---

### Difference between Declarative and Scripted Pipeline?

| Declarative | Scripted |
|---|---|
| Simple syntax | Advanced syntax |
| Recommended | Flexible |

---

## 📚 Conclusion

Jenkins is one of the most powerful and widely used automation tools in DevOps. It helps organizations automate software development processes including building, testing, and deployment, improving speed, reliability, and productivity.
