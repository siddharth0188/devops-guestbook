
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out Guestbook project'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Build stage started'
            }
        }

        stage('Test') {
            steps {
                echo 'Test stage started'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploy stage started'
            }
        }
    }
}