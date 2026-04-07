pipeline {
    agent any

    environment {
        IMAGE_NAME = "your-dockerhub/node-app"
        TAG = "${BUILD_NUMBER}"
    }

    stages {

        stage('Checkout') {
            steps {
                git 'https://github.com/your-repo/my-app.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    docker.build("${IMAGE_NAME}:${TAG}")
                }
            }
        }

        stage('Push Image') {
            steps {
                script {
                    docker.withRegistry('', 'dockerhub-credentials') {
                        docker.image("${IMAGE_NAME}:${TAG}").push()
                    }
                }
            }
        }

        stage('Deploy to Kubernetes using Helm') {
            steps {
                sh """
                helm upgrade --install my-app ./helm-chart \
                --set image.repository=${IMAGE_NAME} \
                --set image.tag=${TAG}
                """
            }
        }
    }
}
