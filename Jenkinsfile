stage('Build Docker Image') {
    steps {
        bat 'docker build -t kishore0703/exp5.00:latest .'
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
                docker login -u %DOCKER_USER% -p %DOCKER_PASS%
                docker push kishore0703/exp5.00:latest
            '''
        }
    }
}
