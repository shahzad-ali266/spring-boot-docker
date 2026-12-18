Just a sample hello world application using Java/Spring Boot# spring-boot-docker
# CI/CD Pipeline with Docker: From Code to Deployment

A hands-on DevOps project demonstrating how to containerize a Spring Boot application, automate Docker image builds using GitHub Actions, push images to AWS Elastic Container Registry (ECR), and deploy the application to an AWS EC2 instance.

## 🚀 Live Application

The application has been successfully deployed to AWS EC2 and is accessible at:

**[Swagger UI – Live Application](http://56.228.24.87/swagger-ui/index.html)**

## 🛠️ Technologies & Tools

- **Java & Spring Boot** – Backend application development.
- **Docker** – Containerizing the application.
- **Docker Compose** – Managing application containers.
- **Git & GitHub** – Source code management and version control.
- **GitHub Actions** – Automating CI/CD workflows.
- **AWS ECR (Elastic Container Registry)** – Storing Docker images.
- **AWS EC2** – Hosting and running the application.
- **AWS IAM** – Managing permissions and secure access.
- **Linux / Ubuntu** – EC2 server environment.
- **SSH** – Secure remote server access.

## ⚙️ Project Implementation

### 1. Containerize Spring Boot Application

- Created a Dockerfile to containerize the Spring Boot application.
- Used Docker to build the application image.
- Configured Docker Compose to build and run the application container.

### 2. Set Up GitHub Actions CI Pipeline

- Created a GitHub Actions workflow inside `.github/workflows/`.
- Configured the workflow to trigger on pushes to the `main` branch.
- Automated Docker image building using GitHub Actions.

### 3. Push Docker Images to AWS ECR

- Created an AWS Elastic Container Registry (ECR) repository.
- Configured AWS IAM credentials.
- Added AWS credentials and configuration as GitHub repository secrets.
- Integrated AWS authentication into the GitHub Actions workflow.
- Automated Docker image authentication and pushing to ECR.

### 4. Configure AWS EC2 Instance

- Created an IAM role for the EC2 instance.
- Launched an Ubuntu EC2 instance with the required configurations.
- Installed Docker, Docker Compose, and Amazon ECR credential helper.
- Configured the EC2 instance to authenticate with AWS ECR.
- Successfully pulled Docker images from ECR and ran containers on EC2.

### 5. Automate Deployment with CD Pipeline

- Configured SSH-based access to the EC2 instance.
- Stored SSH credentials securely in GitHub repository secrets.
- Configured the deployment workflow to connect to EC2.
- Automated pulling the latest Docker image from ECR.
- Automated running the application container on the EC2 instance.
- Verified the complete CI/CD workflow.

## 🔄 CI/CD Workflow

The project follows this deployment process:

1. Developer pushes code changes to GitHub.
2. GitHub Actions triggers the CI/CD workflow.
3. Docker image is built automatically.
4. GitHub Actions authenticates with AWS.
5. Docker image is pushed to AWS ECR.
6. GitHub Actions connects to the EC2 instance through SSH.
7. EC2 pulls the updated image from ECR.
8. The application container is deployed and runs on EC2.

## 📌 Project Status

**Successfully Completed**

- Spring Boot application containerized with Docker.
- GitHub Actions CI/CD pipeline configured.
- Docker images successfully pushed to AWS ECR.
- AWS EC2 instance configured to pull and run Docker images.
- Automated deployment configured.
- Application successfully deployed and accessible through its public endpoint.

## 🎯 What I Learned

Through this project, I gained practical experience with:

- Docker and containerization.
- Writing Dockerfiles and using Docker Compose.
- Building CI/CD workflows with GitHub Actions.
- Working with AWS ECR and EC2.
- AWS IAM roles and permissions.
- Managing GitHub Actions secrets.
- Connecting to remote Linux servers using SSH.
- Automating application deployment.

---

**Project Focus:** Learning and implementing an end-to-end CI/CD workflow, from application development to cloud deployment.

