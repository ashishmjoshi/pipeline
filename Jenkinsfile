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
                bat '"C:\Users\ashis\AppData\Local\Programs\Python\Python312\python.exe" test.py'
            }
        }
    }

    post {
        success { echo 'SUCCESS' }
        failure { echo 'FAILURE' }
    }
}
