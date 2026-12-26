
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out source code ...'
                sh 'pwd'
                sh 'ls -la'
            }
        }
        stage('Build') {
            steps {
                echo 'Buildin Application...'
                sh 'echo "Application build completed successfully!"'
            }
        }
        stage('Test') {
            steps {
                echo 'Running application tests...'
                sh 'test -f app/index.html'
                sh 'echo "All tests passed successfully!"'
            }
        }
        stage('Docker Build') {
            steps {
                echo 'Building Docker image...'
                sh 'docker build -t jenkins-cicd-lab:${BUILD_NUMBER} .'
                sh 'docker images'
            }
        }


        stage('Deploy') {
            steps {
                echo 'Deployment stage completed!'
            }
        }
    }
    post {
        success {
            echo 'Pipeline completed successfully!'
        
        }
        failure {
            echo 'Pipeline failed!'
        }
        always {
            echo 'Pipeline execution finished!'
        }
    }

}
