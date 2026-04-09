pipeline {
    agent any

    stages {
        stage('Clone Repository') {
            steps {
                git branch: 'main',
                url: 'https://github.com/sudharsan11-25/Insurance_system.git'
            }
        }

        stage('Build Docker Image V1') {
            steps {
                bat 'docker build -t insurance-v1:v1 ./v1'
            }
        }

        stage('Build Docker Image V2') {
            steps {
                bat 'docker build -t insurance-v2:v2 ./v2'
            }
        }

        stage('Build Docker Image V3') {
            steps {
                bat 'docker build -t insurance-v3:v3 ./v3'
            }
        }
    }
}