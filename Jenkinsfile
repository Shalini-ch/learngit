pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Building the application...'
                sh 'echo "Simulating build step"'
            }
        }

        stage('Test') {
            steps {
                echo 'Running tests...'
                sh 'echo "All tests passed successfully!"'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying application...'
                sh 'echo "Application deployed successfully!"'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully '
        }
        failure {
            echo 'Pipeline failed '
        }
    }
}
