pipeline {
        agent {
        docker {
            image 'node:18-alpine'
            reuseNode true
        }
    }

    stages {
        stage('Build') {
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
                sh echo 'Test stage'
                sh 'npm test -- --watchAll=false'
            }
        }
    }
}
