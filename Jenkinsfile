pipeline {
    agent any
    stages {
        stage('Build Docker Image') {
            steps {
                script {
                    echo 'Building Docker Image...'
                    sh 'docker build -t app .'
                }
            }
        }
        stage('Stop Old Container') {
            steps {
                script {
                    // Ignore errors if the container doesn't exist yet
                    sh 'docker stop my-running-app || true'
                    sh 'docker rm my-running-app || true'
                }
            }
        }
        stage('Run Docker Container') {
            steps {
                script {
                    echo 'Running Docker Container...'
                    sh 'docker run -d -p 80:80 --name my-running-app app'
                }
            }
        }
        stage('Push to Docker Hub') {
            steps {
                script {
                    withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', passwordVariable: 'DOCKER_PASS', usernameVariable: 'DOCKER_USER')]) {
                        sh "docker login -u ${DOCKER_USER} -p ${DOCKER_PASS}"
                        sh "docker tag app ${DOCKER_USER}/app:latest"
                        sh "docker push ${DOCKER_USER}/app:latest"
                    }
                }
            }
        }
    }
}
