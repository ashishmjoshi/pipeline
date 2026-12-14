pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Run Script') {
            steps {
                bat 'python test.py'
            }
        }
    }

    post {
        success { echo 'SUCCESS' }
        failure { echo 'FAILURE' }
    }
}
