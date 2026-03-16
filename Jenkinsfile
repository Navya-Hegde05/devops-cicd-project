pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                sh 'docker build -t devops-flask-app .'
            }
        }

        stage('Deploy to Kubernets') {
            steps {
                sh 'kubectl apply -f k8s/'
                
            }
        }

    }
}