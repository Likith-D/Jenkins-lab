pipeline {
    agent any

    environment {
        PATH = "/Users/likithd/.docker/bin:${env.PATH}"
        REGISTRY = "localhost:5001"
        IMAGE_NAME = "student-demo-app"
    }

    stages {
        stage('Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('Build & Test') {
            steps {
                sh 'python3 -m py_compile app.py'
            }
        }

        stage('Build & Tag Image') {
            steps {
                sh "docker build -t ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} -t ${REGISTRY}/${IMAGE_NAME}:latest ."
            }
        }

        stage('Push Image') {
            steps {
                sh "docker push ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}"
                sh "docker push ${REGISTRY}/${IMAGE_NAME}:latest"
            }
        }
    }

    post {
        success {
            echo 'Pipeline executed successfully!'
        }
    }
}
