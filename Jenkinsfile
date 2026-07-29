pipeline {
    agent any
    environment {
        DOCKERHUB_CREDENTIALS = credentials('dockerhub-creds')
        IMAGE_NAME = "AlishbaMughal64858/docker-demo"  // apna username daal do
        IMAGE_TAG = "v1.0"
    }
    stages {
        stage('Pull Code') {
            steps {
                git 'https://github.com/AlishbaMughal64858/Source-Code-Management.git'
            }
        }
        stage('Build Docker Image') {
            steps {
                bat 'docker build -t %IMAGE_NAME%:%IMAGE_TAG% .'
            }
        }
        stage('Push Image') {
            steps {
                bat 'echo %DOCKERHUB_CREDENTIALS_PSW% | docker login -u %DOCKERHUB_CREDENTIALS_USR% --password-stdin'
                bat 'docker push %IMAGE_NAME%:%IMAGE_TAG%'
            }
        }
    }
}
