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
                sh 'gcc hello.c -o hello || javac Hello.java'
            }
        }
        stage('Test') {
            steps {
                echo 'Running tests...'
                sh './hello || java Hello'
            }
        }
        stage('Notify') {
            steps {
                echo 'Pipeline completed successfully!'
            }
        }
    }
}
