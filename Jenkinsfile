pipeline {
    agent any

    stages {
        stage('Git Checkout') {
            steps {
                git branch: 'main', credentialsId: 'b12602d9-c2a0-4a27-a55f-0eef7049cd19', url: 'https://github.com/Ammb305/blue-green-prod-deployment.git'
            }
        }
        stage('Hello') {
            steps {
                echo 'Hello World from Blue-Green Deployment'
            }
        }
        stage('Hello') {
            steps {
                echo 'Hello World from Blue-Green Deployment'
            }
        }
        stage('Hello') {
            steps {
                echo 'Hello World from Blue-Green Deployment'
            }
        }
        stage('Hello') {
            steps {
                echo 'Hello World from Blue-Green Deployment'
            }
        }
    }
    
}
