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
                npm run build
                '''
            }
        }

        stage ('Verify build') {
            steps {
                sh 'test -f build/index.html'
            }
        }
        
        stage ('Run tests') {
            steps {
                sh 'npm test -- --watchAll=false'
            }
        }
    }
}
