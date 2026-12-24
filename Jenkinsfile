pipeline {
    agent none

    environment {
        DOCKERHUB_USERNAME = 'yadvvvvv'
        DOCKERHUB_REPOSITORY = 'company-website'
        DOCKERHUB_CREDENTIAL_ID = 'DOCKERHUB_CREDENTIAL_ID'

        GITHUB_REPOSITORY_URL = 'https://github.com/yyadavv84-dot/company-website.git'

        APP_NAME = 'company-website'
        IMAGE_TAG = "${BUILD_NUMBER}"
        CONTAINER_NAME = 'company-website'
    }

    stages {

        stage('Checkout Source Code') {
            agent {
                label 'build-server'
            }

            steps {
                echo 'Checking out source code from GitHub...'

                git branch: 'main',
                    url: "${GITHUB_REPOSITORY_URL}"
            }
        }

        stage('Build Docker Image') {
            agent {
                label 'build-server'
            }

            steps {
                echo 'Building Docker image on build-server...'

                sh '''
                    docker build \
                    -t ${DOCKERHUB_USERNAME}/${DOCKERHUB_REPOSITORY}:${IMAGE_TAG} \
                    -t ${DOCKERHUB_USERNAME}/${DOCKERHUB_REPOSITORY}:latest .
                '''
            }
        }

        stage('Login and Push to Docker Hub') {
            agent {
                label 'build-server'
            }

            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: "${DOCKERHUB_CREDENTIAL_ID}",
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASSWORD'
                    )
                ]) {
                    sh '''
                        set +x

                        printf '%s' "$DOCKER_PASSWORD" | \
                        docker login \
                        --username "$DOCKER_USER" \
                        --password-stdin

                        docker push \
                        ${DOCKERHUB_USERNAME}/${DOCKERHUB_REPOSITORY}:${IMAGE_TAG}

                        docker push \
                        ${DOCKERHUB_USERNAME}/${DOCKERHUB_REPOSITORY}:latest

                        docker logout
                    '''
                }
            }
        }

        stage('Deploy Application') {
            agent {
                label 'deploy-server'
            }

            steps {
                echo 'Deploying application on deploy-server...'

                withCredentials([
                    usernamePassword(
                        credentialsId: "${DOCKERHUB_CREDENTIAL_ID}",
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASSWORD'
                    )
                ]) {
                    sh '''
                        set +x

                        IMAGE="${DOCKERHUB_USERNAME}/${DOCKERHUB_REPOSITORY}:${IMAGE_TAG}"

                        echo "Logging into Docker Hub..."

                        printf '%s' "$DOCKER_PASSWORD" | \
                        docker login \
                        --username "$DOCKER_USER" \
                        --password-stdin

                        echo "Pulling latest application image..."

                        docker pull "$IMAGE"

                        echo "Stopping previous application container..."

                        docker stop "$CONTAINER_NAME" || true

                        echo "Removing previous application container..."

                        docker rm "$CONTAINER_NAME" || true

                        echo "Starting new application container..."

                        docker run -d \
                            --name "$CONTAINER_NAME" \
                            --restart unless-stopped \
                            -p 9090:80 \
                            "$IMAGE"

                        docker logout
                    '''
                }
            }
        }

        stage('Verify Deployment') {
            agent {
                label 'deploy-server'
            }

            steps {
                echo 'Verifying application deployment...'

                sh '''
                    echo "Checking container status..."

                    RUNNING=$(docker inspect \
                        -f '{{.State.Running}}' \
                        "$CONTAINER_NAME")

                    if [ "$RUNNING" != "true" ]; then
                        echo "ERROR: Application container is not running."
                        docker logs "$CONTAINER_NAME" || true
                        exit 1
                    fi

                    echo "Checking application HTTP response..."

                    SUCCESS=false

                    for i in $(seq 1 15); do
                        if curl -fsS http://localhost:9090/ > /dev/null; then
                            SUCCESS=true
                            break
                        fi

                        echo "Waiting for application..."
                        sleep 2
                    done

                    if [ "$SUCCESS" != "true" ]; then
                        echo "ERROR: Application health check failed."
                        docker logs "$CONTAINER_NAME" || true
                        exit 1
                    fi

                    echo "Application deployed successfully!"
                    echo "Access: http://DEPLOY_SERVER_IP:9090"
                '''
            }
        }
    }

    post {
        success {
            echo 'Company Landing Page deployment completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Please check Jenkins console output.'
        }

        always {
            echo 'Jenkins pipeline execution finished.'
        }
    }
}
