
pipeline {
    agent any

    environment {
        DOCKER_USER = 'susmithaksp'
        IMAGE_NAME = 'jenkins-k8s-demo1'
         PATH = "C:\\Users\\USER\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin;${env.PATH}"
    }

    stages {

        stage('Check Docker') {
            steps {
                bat '''
                    where docker
                    docker --version
                    docker info
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                bat '''
                    docker build -t %DOCKER_USER%/%IMAGE_NAME%:%BUILD_NUMBER% .
                '''
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USERNAME',
                    passwordVariable: 'DOCKER_TOKEN'
                )]) {
                    bat '''
                        @echo off
                        echo %DOCKER_TOKEN% | docker login -u "%DOCKER_USERNAME%" --password-stdin
                        if errorlevel 1 exit /b 1

                        docker push %DOCKER_USER%/%IMAGE_NAME%:%BUILD_NUMBER%
                        if errorlevel 1 exit /b 1
                    '''
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                bat '''
                    kubectl get nodes
                    if errorlevel 1 exit /b 1

                    kubectl set image deployment/jenkins-demo nginx=%DOCKER_USER%/%IMAGE_NAME%:%BUILD_NUMBER%
                    if errorlevel 1 exit /b 1

                    kubectl rollout status deployment/jenkins-demo --timeout=180s
                    if errorlevel 1 exit /b 1
                '''
            }
        }
    }

    post {
        always {
            bat '''
                @echo off
                where docker >nul 2>&1
                if not errorlevel 1 docker logout
                exit /b 0
            '''
        }
    }
}

