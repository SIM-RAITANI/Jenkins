pipeline {
    agent any 

    stages {
        stage('Checkout') {
            steps {
                echo 'Pulling code from GitHub...'
            }
        }
        stage('Build') {
            steps {
                echo 'Building the Docker Image...'
                // In a real scenario, we would run: sh 'docker build -t my-todo-app .'
            }
        }
        stage('Test') {
            steps {
                echo 'Running unit tests...'
                sh 'node app.js' // This simulates a test
            }
        }
        stage('Push to DockerHub') {
            steps {
                echo 'Pushing image to DockerHub...'
            }
        }
    }
}