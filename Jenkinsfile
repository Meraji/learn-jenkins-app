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
        
        stage ('Test') {
            agent {
                docker {
                    image 'node:18-alpine'
                    reuseNode true
                }
            }            
            steps {
                sh 'echo Test stage'
                sh 'npm test -- --watchAll=false'
            }
        }

        stage ('E2E') {
            agent {
                docker {
                    image image 'mcr.microsoft.com/playwright:v1.39.0-jammy'
                    reuseNode true
                    args '--ipc=host'
                }
            }
            steps {
                sh '''
                    npm ci

                    npx --yes serve -s build -l 3000 &
                    SERVER_PID=$!

                    trap 'kill "$SERVER_PID" 2>/dev/null || true' EXIT

                    npx --yes wait-on --timeout 60000 http://localhost:3000
                    npx playwright test
                '''
            }
        }
    }

    post {
        always {
            junit 'test-results/junit.xml'
        }
    }
}
