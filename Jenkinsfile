pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Source code checked out from GitHub'
            }
        }

        stage('Build') {
            steps {
                echo '=== STEP: BUILD APPLICATION ==='
                sh 'python3 --version'
                sh 'python3 app/app.py'
            }
        }

        stage('Test') {
            steps {
                echo '=== STEP: UNIT TESTING ==='
                sh 'python3 tests/test_app.py'
            }
        }

        stage('Package') {
            steps {
                echo '=== STEP: PACKAGE APPLICATION ==='
                sh '''
                    rm -rf dist
                    mkdir -p dist
                    tar -czf dist/jenkins-pipeline-demo-${BUILD_NUMBER}.tar.gz app tests
                    ls -lh dist/
                '''
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying Application to target environment...'
            }
        }
    }

    post {
        success {
            archiveArtifacts artifacts: 'dist/*.tar.gz', fingerprint: true
            echo 'Pipeline Completed Successfully'
        }
        failure {
            echo 'Pipeline Failed - Check Console Output'
        }
        always {
            echo 'Post actions finished'
        }
    }
}
