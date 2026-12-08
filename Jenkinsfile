pipeline {
    agent any

    stages {
        stage('Build') {
            agent {
                docker {
                    image 'node18-alpine'
                    reusenode true
                }
            }
            steps {
               sh '''
               ls -la
                node --version
                npm --version
                npm ci
                ls -la
                '''
            }
        }
    }
}
