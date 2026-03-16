pipeline {
    agent any

    environment {
        IMAGE_NAME = "hello-flask:v1"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Image') {
            steps {
                sh 'docker build -t $IMAGE_NAME .'
            }
        }

        stage('Test App') {
            steps {
                sh 'docker run -d --name hello-test -p 5000:5000 $IMAGE_NAME'
                sh 'sleep 5'
                sh 'curl -f http://localhost:5000'
            }
            post {
                always {
                    sh 'docker rm -f hello-test || true'
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh 'kubectl apply -f deployment.yaml'
                sh 'kubectl apply -f service.yaml'
            }
        }
    }
}