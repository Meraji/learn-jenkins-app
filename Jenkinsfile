pipeline {
    agent any

    stages {
        stage('Build') {
            agent {
                docker {
                    image 'node:18-alpine'
                    reuseNode true
                }
            }
            steps {
               sh '''
               ls -la
                node --version
                npm --version
                npm ci
                ls -la
                npm test
                '''
            }
        }

        stage ('validate if build/index.html exist') {
            steps {
                sh '''
                test -f ~/build/index.html
                '''
            }
        }
        
        stage ('run tests') {
            steps {
                sh '''
                npm run test:ci
                '''
            }
        }
    }
}
