
# Company Landing Page

A modern and responsive company landing page built using HTML5 and CSS3.

The project includes Docker containerization using Nginx and
automated CI/CD deployment using Jenkins.

## 1. Application Overview

Company Landing Page is a professional business website
designed to showcase company information and services.

### Website Sections

- Navigation bar
- Hero section
- About Us
- Services
- Why Choose Us
- Contact
- Footer

### Technologies Used

- HTML5
- CSS3
- Docker
- Nginx
- Jenkins
- Docker Hub
- GitHub

No frontend frameworks, backend, database, or external APIs
are required.

## 2. Project Structure

```text
company-website/
│
├── index.html
├── style.css
├── Dockerfile
├── Jenkinsfile
└── README.md
```

### File Description

| File | Description |
|------|-------------|
| index.html | Website structure and content |
| style.css | Website styling and responsive design |
| Dockerfile | Docker image configuration |
| Jenkinsfile | CI/CD pipeline configuration |
| README.md | Project documentation |

## 3. Run the Website Locally

Clone the repository:

```bash
git clone https://github.com/USERNAME/company-website.git

cd company-website
```

Open index.html in your browser.

No build tools or package installation are required.

## 4. Docker Implementation

Docker is used to package the website and serve it
using the Nginx web server.

### Build Docker Image

```bash
docker build -t company-website:latest .
```

### Run Docker Container

```bash
docker run -d \
  --name company-website \
  -p 9090:80 \
  company-website:latest
```

### Access Application

Open:

http://localhost:9090

### Check Running Container

```bash
docker ps
```

### View Container Logs

```bash
docker logs company-website
```

### Stop Container

```bash
docker stop company-website
```

### Remove Container

```bash
docker rm company-website
```

## 5. Docker Hub Configuration

Create a Docker Hub account and repository.

Configure the following values in Jenkinsfile:

```groovy
environment {
    DOCKERHUB_USERNAME = 'your-dockerhub-username'
    DOCKERHUB_REPOSITORY = 'company-website'
}
```

Create Jenkins credentials:

- Kind: Username with password
- Username: Docker Hub username
- Password: Docker Hub access token
- ID: dockerhub-credentials

Never store passwords or access tokens directly in source code.

## 6. Jenkins CI/CD Pipeline

The Jenkinsfile implements a Declarative Pipeline.

It uses two separate Jenkins agents.

### Build Server

Agent label:

```text
build-server
```

Responsibilities:

1. Fetch source code from GitHub.
2. Build Docker image.
3. Authenticate with Docker Hub using Jenkins Credentials.
4. Push versioned and latest Docker images.

### Deployment Server

Agent label:

```text
deploy-server
```

Responsibilities:

1. Pull the Docker image from Docker Hub.
2. Stop and remove the previous container.
3. Start the new application container.
4. Map host port 9090 to container port 80.
5. Verify container status and HTTP response.

The Docker image is never built on the Jenkins controller
or deployment server.

Application deployment never runs on the build server.

No SSH deployment is used. The deployment is performed
by the Jenkins deployment agent itself.

## 7. Jenkins Configuration

### Step 1: Install Required Plugins

- Pipeline
- Git
- Credentials Binding

### Step 2: Configure Agents

Create two Jenkins agents:

- build-server
- deploy-server

Install Docker on both agents.

Ensure each agent has permission to communicate with
its Docker daemon.

Install curl on the deployment agent for HTTP verification.

### Step 3: Configure Jenkins Credentials

Create a username/password credential:

```text
ID: dockerhub-credentials
Username: Docker Hub username
Password: Docker Hub access token
```

### Step 4: Configure GitHub Repository

Update the GitHub URL in Jenkinsfile.

The default example uses the main branch.

For a private repository, configure Jenkins Git credentials.

### Step 5: Configure Docker Hub

Update:

- DOCKERHUB_USERNAME
- DOCKERHUB_REPOSITORY

Ensure the Docker Hub repository exists.

### Step 6: Create Jenkins Pipeline

1. Open Jenkins.
2. Select New Item.
3. Enter Company-Landing-Page.
4. Select Pipeline.
5. Click OK.
6. Select Pipeline script from SCM.
7. Select Git.
8. Enter the GitHub repository URL.
9. Set branch to */main.
10. Set script path to Jenkinsfile.
11. Save the configuration.

### Step 7: Execute Pipeline

Click Build Now.

Monitor the Console Output.

## 8. Deployment Architecture

```text
             DEVELOPER
                 |
                 v
             GITHUB
                 |
                 v
          JENKINS CONTROLLER
                 |
          Pipeline Execution
                 |
          +------+------+
          |             |
          v             |
      BUILD SERVER      |
          |             |
      Docker Build      |
          |             |
      Docker Login      |
          |             |
      Docker Push       |
          |             |
          v             |
       DOCKER HUB       |
          |             |
      Docker Pull       |
          |             |
          v             |
     DEPLOY SERVER <----+
          |
      Docker Run
          |
       Nginx
          |
      Port 9090
          |
          v
       WEB BROWSER
```

## 9. Access the Deployed Application

After successful Jenkins deployment, access:

```text
http://DEPLOY_SERVER_IP:9090
```

Replace DEPLOY_SERVER_IP with the actual deployment
server IP address.

Ensure that the server firewall allows inbound TCP
connections on port 9090.

## 10. Important Notes

- Use Docker Hub access tokens for authentication.
- Never hardcode secrets in Jenkinsfile.
- Keep build and deployment agents separate.
- Do not run Docker builds on the Jenkins controller.
- Ensure Docker is installed on both Jenkins agents.
- Ensure deployment server port 9090 is accessible.
- Use a private Docker network or firewall rules
  where appropriate.
- Configure backups and rollback procedures for
  production deployments.

## 11. Future Improvements

- Add HTTPS using a reverse proxy.
- Add automated rollback on failed health checks.
- Add monitoring and logging.
- Add a custom domain.
- Add automated testing.
- Add deployment notifications.

## Author

Company Landing Page Project

Built with HTML5, CSS3, Docker, Nginx, and Jenkins.
