
pipeline {

    agent any

    environment {
        IMAGE_NAME = 'praveenmasthan/finance-service-portal'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Getting source code from GitHub'
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                sh '''
                    python3 -m venv .venv
                    .venv/bin/python -m pip install -r requirements.txt
                '''
            }
        }

        stage('Unit Tests') {
            steps {
                sh '''
                    mkdir -p reports

                    .venv/bin/python -m pytest \
                    --junitxml=reports/junit.xml -v
                '''
            }
        }

        stage('Docker Build') {
            steps {
                echo 'Building Docker Image'

                sh '''
                    docker build \
                    -t $IMAGE_NAME:$BUILD_NUMBER .

                    docker tag \
                    $IMAGE_NAME:$BUILD_NUMBER \
                    $IMAGE_NAME:latest
                '''
            }
        }

        stage('Docker Login') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_TOKEN'
                    )
                ]) {
                    sh '''
                        echo "$DOCKER_TOKEN" | docker login \
                        -u "$DOCKER_USER" \
                        --password-stdin
                    '''
                }
            }
        }

        stage('Docker Push') {
            steps {
                echo 'Pushing Docker Image to Docker Hub'

                sh '''
                    docker push $IMAGE_NAME:$BUILD_NUMBER
                    docker push $IMAGE_NAME:latest
                '''
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: CI and Docker Image Push Completed!'
        }

        failure {
            echo 'FAILED: Check Jenkins Console Output'
        }

        always {
            sh 'docker logout || true'
        }
    }
}

