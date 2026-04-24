pipeline {
    agent any

    stages {

        stage('Clone Repository') {
            steps {
                echo "Cloning GitHub repository..."
                git 'https://github.com/Shakthi-lakshmanan-2006/jenkins-demo.git'
            }
        }

        stage('Build') {
            steps {
                echo "Building the application..."
                bat 'javac Main.java'
            }
        }

        stage('Test') {
            steps {
                echo "Running test cases..."
                echo "No test cases available - PASSED"
            }
        }

        stage('Deploy') {
            steps {
                echo "Deploying application..."
                bat 'java Main'
            }
        }
    }

    post {
        success {
            echo "🎉 Deployment Successful!"
        }
        failure {
            echo "❌ Pipeline Failed!"
        }
    }
}
