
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
                    @echo off
                    where docker
                    if errorlevel 1 exit /b 1

                    docker --version
                    if errorlevel 1 exit /b 1

                    docker info
                    if errorlevel 1 exit /b 1
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                bat '''
                    @echo off
                    docker build -t %DOCKER_USER%/%IMAGE_NAME%:%BUILD_NUMBER% .
                    if errorlevel 1 exit /b 1
                '''
            }
        }
        stage('Verify Docker Hub Token') {
    steps {
        withCredentials([usernamePassword(
            credentialsId: 'dockerhub-credentials',
            usernameVariable: 'DOCKER_USERNAME',
            passwordVariable: 'DOCKER_TOKEN'
        )]) {
            powershell '''
                $ErrorActionPreference = "Stop"

                $env:DOCKER_TOKEN | docker login -u $env:DOCKER_USERNAME --password-stdin

                if ($LASTEXITCODE -ne 0) {
                    throw "Docker Hub token verification FAILED"
                }

                Write-Host "Docker Hub token verification SUCCESSFUL"
            '''
        }
    }
}

        stage('Push to Docker Hub') {
    steps {
        withCredentials([usernamePassword(
            credentialsId: 'dockerhub-credentials',
            usernameVariable: 'DOCKER_USERNAME',
            passwordVariable: 'DOCKER_TOKEN'
        )]) {
            powershell '''
                $ErrorActionPreference = "Stop"

                Write-Host "Logging in to Docker Hub..."

                $env:DOCKER_TOKEN | docker login --username $env:DOCKER_USERNAME --password-stdin

                if ($LASTEXITCODE -ne 0) {
                    throw "Docker Hub login failed"
                }

                Write-Host "Pushing Docker image..."

                docker push "$($env:DOCKER_USER)/$($env:IMAGE_NAME):$($env:BUILD_NUMBER)"

                if ($LASTEXITCODE -ne 0) {
                    throw "Docker image push failed"
                }

                Write-Host "Docker image pushed successfully!"
            '''
        }
    }
}
        stage('Deploy to Kubernetes') {
            steps {
                bat '''
                    @echo off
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

        success {
            echo 'CI/CD Pipeline Completed Successfully!'
        }

        failure {
            echo 'CI/CD Pipeline Failed!'
        }
    }
}

