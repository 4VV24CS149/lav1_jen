pipeline {
    agent any

    environment {
        DOCKER = 'C:\\Users\\lavan\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe'
    }

    stages {

        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
            steps {
                echo 'Verifying Python syntax...'
                bat 'python -m py_compile app.py'
            }
        }

        stage('3. Build & Tag Docker Image') {
            steps {
                echo 'Building Docker image...'
                bat '"%DOCKER%" build -t localhost:5000/student-demo-app:%BUILD_NUMBER% -t localhost:5000/student-demo-app:latest .'
            }
        }

        stage('4. Push Image to Registry') {
            steps {
                echo 'Pushing Docker image...'
                bat '"%DOCKER%" push localhost:5000/student-demo-app:%BUILD_NUMBER%'
                bat '"%DOCKER%" push localhost:5000/student-demo-app:latest'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed. Check Console Output.'
        }
    }
}
