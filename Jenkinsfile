
pipeline {
    agent any

    environment {
        DOCKER = 'C:\\Users\\student\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Repository checkout completed'
            }
        }

        stage('Build Application') {
            steps {
                bat 'dir'
                echo 'Application build completed'
            }
        }

        stage('Check Docker') {
            steps {
                bat '"%DOCKER%" --version'
                bat '"%DOCKER%" ps'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat '"%DOCKER%" build -t kishore0703/exp5.00:latest .'
            }
        }

        stage('Push Docker Image') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub_credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    bat '''
                        echo %DOCKER_PASS% | "%DOCKER%" login -u %DOCKER_USER% --password-stdin
                        "%DOCKER%" push kishore0703/exp5.00:latest
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Pipeline executed successfully!'
        }
        failure {
            echo 'Pipeline execution failed!'
        }
    }
}
