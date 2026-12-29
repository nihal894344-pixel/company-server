
pipeline {

    agent none

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    environment {

        DOCKERHUB_USERNAME = 'DOCKERHUB_USERNAME'
        DOCKERHUB_REPOSITORY = 'DOCKERHUB_REPOSITORY'

        IMAGE_NAME = "${DOCKERHUB_USERNAME}/${DOCKERHUB_REPOSITORY}"

        CONTAINER_NAME = 'company-website'
        HOST_PORT = '9090'
        CONTAINER_PORT = '80'

    }

    stages {

        /*
         * STAGE 1:
         * Fetch GitHub Repository
         */

        stage('Checkout Source Code') {

            agent {
                label 'build-server'
            }

            steps {

                echo 'Checking out GitHub repository...'

                git branch: 'main',
                    url: 'GITHUB_REPOSITORY_URL'

                echo 'Repository checkout completed.'

            }
        }

        /*
         * STAGE 2:
         * Build Docker Image
         */

        stage('Build Docker Image') {

            agent {
                label 'build-server'
            }

            steps {

                echo 'Building Docker image...'

                sh '''
                    docker build \
                    -t ${IMAGE_NAME}:${BUILD_NUMBER} \
                    -t ${IMAGE_NAME}:latest \
                    .
                '''

                echo 'Docker image built successfully.'

            }
        }

        /*
         * STAGE 3:
         * Login and Push Docker Image
         */

        stage('Push Image to Docker Hub') {

            agent {
                label 'build-server'
            }

            steps {

                withCredentials([
                    usernamePassword(
                        credentialsId: 'DOCKERHUB_CREDENTIAL_ID',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASSWORD'
                    )
                ]) {

                    sh '''
                        set +x

                        echo "$DOCKER_PASSWORD" | \
                        docker login \
                        --username "$DOCKER_USER" \
                        --password-stdin

                        docker push ${IMAGE_NAME}:${BUILD_NUMBER}

                        docker push ${IMAGE_NAME}:latest

                        docker logout
                    '''

                }

                echo 'Docker image pushed successfully.'

            }
        }

        /*
         * STAGE 4:
         * Pull Image on Deployment Server
         */

        stage('Pull Image on Deployment Server') {

            agent {
                label 'deployserver'
            }

            steps {

                echo 'Pulling Docker image on deployment server...'

                withCredentials([
                    usernamePassword(
                        credentialsId: 'DOCKERHUB_CREDENTIAL_ID',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASSWORD'
                    )
                ]) {

                    sh '''
                        set +x

                        echo "$DOCKER_PASSWORD" | \
                        docker login \
                        --username "$DOCKER_USER" \
                        --password-stdin

                        docker pull ${IMAGE_NAME}:${BUILD_NUMBER}

                        docker logout
                    '''

                }

                echo 'Docker image pulled successfully.'

            }
        }

        /*
         * STAGE 5:
         * Stop and Remove Old Container
         */

        stage('Remove Previous Container') {

            agent {
                label 'deployserver'
            }

            steps {

                echo 'Removing previous application container...'

                sh '''
                    docker stop ${CONTAINER_NAME} || true

                    docker rm ${CONTAINER_NAME} || true
                '''

                echo 'Previous container removed.'

            }
        }

        /*
         * STAGE 6:
         * Deploy New Container
         */

        stage('Deploy Application') {

            agent {
                label 'deployserver'
            }

            steps {

                echo 'Starting new application container...'

                sh '''
                    docker run -d \
                    --name ${CONTAINER_NAME} \
                    --restart unless-stopped \
                    -p ${HOST_PORT}:${CONTAINER_PORT} \
                    ${IMAGE_NAME}:${BUILD_NUMBER}
                '''

                echo 'Application container started.'

            }
        }

        /*
         * STAGE 7:
         * Verify Deployment
         */

        stage('Verify Deployment') {

            agent {
                label 'deployserver'
            }

            steps {

                echo 'Verifying application deployment...'

                sh '''
                    set -e

                    echo "Checking container status..."

                    docker ps \
                    --filter "name=${CONTAINER_NAME}" \
                    --filter "status=running"

                    echo "Checking application HTTP response..."

                    for attempt in $(seq 1 15); do

                        if curl --fail --silent \
                            http://127.0.0.1:${HOST_PORT}/ \
                            > /dev/null; then

                            echo "Application deployment successful!"

                            exit 0

                        fi

                        echo "Waiting for application to become ready..."

                        sleep 2

                    done

                    echo "Application verification failed."

                    docker logs ${CONTAINER_NAME}

                    exit 1
                '''

            }
        }

    }

    post {

        success {

            echo '''
                =====================================
                COMPANY WEBSITE DEPLOYMENT SUCCESS
                =====================================

                Application deployed successfully.

                Application URL:
                http://DEPLOYMENT_SERVER_IP:9090

                =====================================
            '''

        }

        failure {

            echo '''
                =====================================
                COMPANY WEBSITE DEPLOYMENT FAILED
                =====================================

                Please check the Jenkins console output.

                =====================================
            '''

        }

        always {

            echo 'Jenkins pipeline execution completed.'

        }

    }

}
