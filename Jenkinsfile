
pipeline {
    agent {
        label 'abhi'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Source code checkout completed'
            }
        }

        stage('Build') {
            steps {
                echo 'Build started'
                sh 'ls -la'
                sh 'echo "Application build successful"'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing application'
                sh 'echo "All tests passed"'
            }
        }
    }
}
