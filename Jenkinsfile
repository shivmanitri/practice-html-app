pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh 'docker build -t practice-html-app .'
            }
        }

        stage('Test') {
            steps {
                sh 'docker images practice-html-app'
            }
        }
    }
}