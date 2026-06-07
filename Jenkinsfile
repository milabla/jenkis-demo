pipeline {
    agent any
    stages {
        stage('Clone repository') {
            steps {
                echo 'Repository already cloned by Jenkins'
            }
        }
        stage('Build image') {
            steps {
                sh 'docker build -t milablazevska/nginx-demo:latest .'
            }
        }
        stage('Push image') {
            steps {
                sh 'docker push milablazevska/nginx-demo:latest'
            }
        }
    }
}