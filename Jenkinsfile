pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps {
                echo 'Code already checked out'
            }
        }
        stage('Install') {
            steps {
                sh 'python3 --version'
                sh 'pip3 install -r requirements.txt || true'
            }
        }
        stage('Test') {
            steps {
                sh 'python3 test_app.py'
            }
        }
        stage('Run') {
            steps {
                sh 'python3 app.py'
            }
        }
    }
}
