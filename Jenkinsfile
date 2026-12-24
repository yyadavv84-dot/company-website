
pipeline {

    agent none

    options {
        skipDefaultCheckout(true)
        timestamps()
        disableConcurrentBuilds()
    }

    environment {
        DOCKERHUB_USERNAME = 'DOCKERHUB_USERNAME'
        DOCKERHUB_REPOSITORY = 'DOCKERHUB_REPOSITORY'
        DOCKER_IMAGE = "${DOCKERHUB_USERNAME}/${DOCKERHUB_REPOSITORY}"
        CONTAINER_NAME = 'company-website'
        HOST_PORT = '9090'
    }

    stages {

        // ==================================
        // BUILD STAGE
        // Runs only on build-server
        // ==================================

        stage('Build and Push Docker Image') {

            agent {
                label 'build-server'
            }

            stages {

                stage('Checkout GitHub Repository') {

                    steps {
                        git branch: 'main',
                            url: 'GITHUB_REPOSITORY_URL'
                    }
                }

                stage('Build Docker Image') {

                    steps {
                        script {
                            env.IMAGE_TAG = "${env.BUILD_NUMBER}"

                            sh """
                                docker build \
                                  -t ${DOCKER_IMAGE}:${IMAGE_TAG} \
                                  -t ${DOCKER_IMAGE}:latest .
                            """
                        }
                    }
                }

                stage('Docker Hub Login') {

                    steps {
                        withCredentials([
                            usernamePassword(
                                credentialsId: 'DOCKERHUB_CREDENTIAL_ID',
                                usernameVariable: 'DH_USER',
                                passwordVariable: 'DH_TOKEN'
                            )
                        ]) {

                            sh '''
                                set +x

                                printf '%s' "$DH_TOKEN" |
                                docker login \
                                  --username "$DH_USER" \
                                  --password-stdin
                            '''
                        }
                    }
                }

                stage('Push Docker Image') {

                    steps {
                        sh """
                            docker push ${DOCKER_IMAGE}:${IMAGE_TAG}
                            docker push ${DOCKER_IMAGE}:latest
                        """
                    }
                }

                stage('Docker Hub Logout') {

                    steps {
                        sh 'docker logout || true'
                    }
                }
            }
        }

        // ==================================
        // DEPLOYMENT STAGE
        // Runs only on deploy-server
        // ==================================

        stage('Deploy Application') {

            agent {
                label 'deploy-server'
            }

            stages {

                stage('Pull Docker Image') {

                    steps {

                        withCredentials([
                            usernamePassword(
                                credentialsId: 'DOCKERHUB_CREDENTIAL_ID',
                                usernameVariable: 'DH_USER',
                                passwordVariable: 'DH_TOKEN'
                            )
                        ]) {

                            sh '''
                                set +x

                                printf '%s' "$DH_TOKEN" |
                                docker login \
                                  --username "$DH_USER" \
                                  --password-stdin
                            '''

                            sh """
                                docker pull ${DOCKER_IMAGE}:${BUILD_NUMBER}
                            """
                        }
                    }
                }

                stage('Remove Previous Container') {

                    steps {
                        sh '''
                            docker rm -f company-website || true
                        '''
                    }
                }

                stage('Run New Container') {

                    steps {

                        sh """
                            docker run -d \
                              --name ${CONTAINER_NAME} \
                              --restart unless-stopped \
                              -p ${HOST_PORT}:80 \
                              ${DOCKER_IMAGE}:${BUILD_NUMBER}
                        """
                    }
                }

                stage('Verify Deployment') {

                    steps {

                        sh '''
                            set -eu

                            echo "Checking container status..."

                            docker inspect \
                              --format='{{.State.Status}}' \
                              company-website |
                              grep -x running

                            echo "Checking application HTTP response..."

                            for attempt in $(seq 1 15); do

                                if curl -fsS \
                                  http://127.0.0.1:9090/ \
                                  -o /dev/null; then

                                    echo "Deployment successful!"
                                    exit 0
                                fi

                                sleep 2
                            done

                            echo "Deployment verification failed!"
                            docker logs company-website
                            exit 1
                        '''
                    }
                }

                stage('Docker Hub Logout') {

                    steps {
                        sh 'docker logout || true'
                    }
                }
            }
        }
    }

    post {

        success {
            echo 'Company Landing Page deployed successfully!'
            echo 'Application URL: http://DEPLOY_SERVER_IP:9090'
        }

        failure {
            echo 'Pipeline failed. Check Jenkins console output.'
        }

        always {
            echo 'Jenkins pipeline execution completed.'
        }
    }
}
