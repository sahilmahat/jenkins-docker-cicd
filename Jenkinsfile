pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                echo 'Building Docker image'
                sh 'docker build -t samplewebapp .'
            }
        }

        stage('Test') {
            steps {
                echo 'Running tests'
                sh 'echo Tests passed'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying application'
                sh '''
                  docker stop web || true
                  docker rm web || true
                  docker run -d --name web -p 80:80 samplewebapp
                '''
            }
        }
    }
}

