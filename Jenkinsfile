pipeline {
    agent any
    
    environment {
        DOCKERHUB_CREDENTIALS = credentials('dockerhub-creds')
        IMAGE_NAME = "DockerHub/docker-demo"  
        IMAGE_TAG = "v1.0"
    }

    stages {
        stage('Stage 1: Pull Code from GitHub') {
            steps {
                echo 'Pulling code from GitHub...'
                git 'https://github.com/AlishbaMughal64858/Source-Code-Management.git'
            }
        }

        stage('Stage 2: Build Docker Image') {
            steps {
                echo 'Building Docker Image...'
                sh 'docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .'
            }
        }

        stage('Stage 3: Push Image to Docker Hub') {
            steps {
                echo 'Pushing Docker Image to DockerHub...'
                sh 'echo $DOCKERHUB_CREDENTIALS_PSW | docker login -u $DOCKERHUB_CREDENTIALS_USR --password-stdin'
                sh 'docker push ${IMAGE_NAME}:${IMAGE_TAG}'
            }
        }
    }
    
    post {
        always {
            sh 'docker logout'
        }
    }
}
