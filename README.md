
# Company Landing Page

## 1. Project Overview

Company Landing Page is a modern, responsive company website
developed using HTML5 and CSS3.

The project represents a professional technology company
named NovaTech.

It includes a Docker-based deployment architecture using
Nginx and an automated CI/CD pipeline using Jenkins.

The project demonstrates:

- HTML5 website development
- CSS3 responsive design
- Docker containerization
- Nginx web server configuration
- Jenkins Declarative Pipeline
- Docker Hub image management
- Automated application deployment

## 2. Project Structure

company-website/
│
├── index.html
├── style.css
├── Dockerfile
├── Jenkinsfile
└── README.md

### File Description

| File | Description |
|------|-------------|
| index.html | Main website structure |
| style.css | Website styling and responsive design |
| Dockerfile | Docker image configuration |
| Jenkinsfile | Jenkins CI/CD pipeline |
| README.md | Project documentation |

## 3. Website Features

The website contains the following sections:

1. Navigation Bar
2. Hero Section
3. About Us
4. Services
5. Why Choose Us
6. Contact
7. Footer

### Design Features

- Modern professional design
- Responsive desktop layout
- Responsive tablet layout
- Responsive mobile layout
- CSS hover effects
- Smooth scrolling
- CSS Grid and Flexbox
- Professional typography
- Blue and navy color combination

## 4. Technologies Used

- HTML5
- CSS3
- Docker
- Nginx
- Jenkins
- Docker Hub
- GitHub

No frontend frameworks or backend services are required.

## 5. Run the Application Locally

Clone the repository:

git clone GITHUB_REPOSITORY_URL

Navigate into the project:

cd company-website

Open index.html in your browser.

Alternatively, use a local HTTP server:

python3 -m http.server 8000

Open:

http://localhost:8000

## 6. Docker Configuration

The Dockerfile uses the official Nginx Alpine image.

The website files are copied into:

/usr/share/nginx/html/

The container exposes port 80.

### Build Docker Image

docker build -t company-website:latest .

### Run Docker Container

docker run -d \
  --name company-website \
  -p 9090:80 \
  company-website:latest

### Access Application

http://localhost:9090

### Check Running Container

docker ps

### View Container Logs

docker logs company-website

### Stop Container

docker stop company-website

### Remove Container

docker rm company-website

## 7. Docker Hub Configuration

Create a Docker Hub repository.

Example:

DOCKERHUB_USERNAME/company-website

The Jenkins pipeline builds the image and pushes two tags:

- BUILD_NUMBER
- latest

Example:

username/company-website:15
username/company-website:latest

## 8. Jenkins Configuration

Install the following Jenkins plugins:

- Git Plugin
- Credentials Binding Plugin

### Configure Jenkins Agents

Create two Jenkins agents.

#### Build Agent

Label:

build-server

Requirements:

- Git
- Docker CLI
- Access to Docker daemon
- Network access to GitHub and Docker Hub

Responsibilities:

- Checkout GitHub repository
- Build Docker image
- Authenticate with Docker Hub
- Push Docker image

#### Deployment Agent

Label:

deployserver

Requirements:

- Docker CLI
- Access to Docker daemon
- curl
- Network access to Docker Hub

Responsibilities:

- Pull Docker image
- Stop previous container
- Remove previous container
- Start new container
- Verify deployment

The deployment agent must have permission to bind host port 9090.

Neither agent should be the Jenkins controller.

## 9. Jenkins Credentials Configuration

Navigate to:

Jenkins Dashboard
    → Manage Jenkins
    → Credentials
    → System
    → Global credentials
    → Add Credentials

Select:

Kind: Username with password

Configure:

Username: Your Docker Hub username

Password: Docker Hub access token

ID:

DOCKERHUB_CREDENTIAL_ID

Description:

Docker Hub credentials for CI/CD deployment.

Use a Docker Hub access token rather than your account password.

## 10. Configure Jenkinsfile Placeholders

Before running the pipeline, replace the following
placeholders in Jenkinsfile.

### 1. DOCKERHUB_USERNAME

Replace:

DOCKERHUB_USERNAME

With your Docker Hub username.

Example:

mydockeruser

### 2. DOCKERHUB_REPOSITORY

Replace:

DOCKERHUB_REPOSITORY

With your Docker Hub repository name.

Example:

company-website

### 3. DOCKERHUB_CREDENTIAL_ID

Replace:

DOCKERHUB_CREDENTIAL_ID

With the exact credential ID configured in Jenkins.

Example:

dockerhub-credentials

### 4. GITHUB_REPOSITORY_URL

Replace:

GITHUB_REPOSITORY_URL

With your GitHub repository URL.

Example:

https://github.com/username/company-website.git

The repository must contain the Jenkinsfile at its root.

The pipeline assumes the branch name is main.

## 11. Jenkins CI/CD Pipeline Workflow

The Jenkins pipeline contains seven stages.

### Stage 1: Checkout Source Code

Runs on:

build-server

Fetches source code from GitHub.

### Stage 2: Build Docker Image

Runs on:

build-server

Builds the Docker image using the Dockerfile.

Image tags:

- BUILD_NUMBER
- latest

### Stage 3: Push Image to Docker Hub

Runs on:

build-server

Authenticates using Jenkins Credentials.

Pushes the Docker image to Docker Hub.

### Stage 4: Pull Image on Deployment Server

Runs on:

deployserver

Authenticates with Docker Hub and pulls the image.

### Stage 5: Remove Previous Container

Runs on:

deployserver

Stops and removes the previous application container.

### Stage 6: Deploy Application

Runs on:

deployserver

Starts the new container.

Port mapping:

9090:80

### Stage 7: Verify Deployment

Runs on:

deployserver

Checks:

- Container running status
- HTTP response from the application
- Application availability

## 12. Application Deployment

After successful Jenkins execution, access:

http://DEPLOYMENT_SERVER_IP:9090

For local testing:

http://localhost:9090

Make sure port 9090 is allowed through the deployment
server firewall or cloud security group.

## 13. Important Notes

- Never store passwords or access tokens in Jenkinsfile.
- Use Jenkins Credentials for authentication.
- Never build Docker images on the Jenkins controller.
- Never deploy the application on the build server.
- Build and push images on build-server only.
- Pull and deploy images on deployserver only.
- The deployment server must have Docker installed.
- The deployment server must be able to access Docker Hub.
- No SSH deployment is used.
- Docker daemon access should be restricted to trusted Jenkins agents.

## 14. Expected Result

After successful pipeline execution:

1. GitHub source code is downloaded.
2. Docker image is built on build-server.
3. Docker image is pushed to Docker Hub.
4. deployserver pulls the image.
5. Previous application container is removed.
6. New application container starts.
7. HTTP deployment verification succeeds.

The website becomes available at:

http://DEPLOYMENT_SERVER_IP:9090

---

## Author

Company Landing Page Project

Technologies:
HTML5 | CSS3 | Docker | Nginx | Jenkins | GitHub
