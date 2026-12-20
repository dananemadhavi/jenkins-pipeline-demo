pipeline {
    agent any

    environment {
        APP_NAME = 'jenkins-pipeline-demo'
    }

    stages {
        stage('Checkout Verification') {
            steps {
                sh 'pwd'
                echo 'Source code has been checked out'
                sh 'ls -la'
            }
        }
        
        stage('System Info') {
            steps {
                sh 'hostname'
                sh 'whoami'
                sh 'pwd'
            }
        }


        stage('Build') {
            steps {
                echo 'Starting Build Stage'
                sh 'chmod +x app.sh'
                sh './app.sh'
            }
        }

        stage('Test') {
            steps {
                echo 'Starting Test Stage'
                sh 'chmod +x test.sh'
                sh './test.sh'
            }
        }

        stage('Package') {
            steps {
                echo 'Creating Application Package'
                sh 'mkdir -p dist'
                sh 'cp app.sh version.txt dist/'
                sh 'tar -czf ${APP_NAME}-${BUILD_NUMBER}.tar.gz dist/'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully'
        }
        failure {
            echo 'Pipeline failed'
        }
    }
}
