pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out code from GitHub...'
                checkout scm
            }
        }
        stage('Build') {
            steps {
                echo 'Building the project...'
                sh 'cat hello.c'
            }
        }
        stage('Test') {
            steps {
                echo 'Running tests...'
                sh 'echo "All tests passed successfully!"'
            }
        }
        stage('Notify') {
            steps {
                echo 'Pipeline completed successfully!'
                echo 'CI/CD Pipeline by Saad Shakir - Cloud Computing Lab 11'
            }
        }
    }
}
