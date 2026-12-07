
pipeline {
    agent {
        "jenkins-python-agent"
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'python3 -m pip install -r requirements.txt'
            }
        }

        stage('Run Tests') {
            steps {
                sh 'python3 -m pytest -v --junitxml=test-results.xml'
            }
        }

        stage('Publish Test Results') {
            steps {
                junit 'test-results.xml'
            }
        }
    }

    post {
        success {
            echo 'All automated tests passed!'
        }

        failure {
            echo 'Testing failed. Investigate the test results.'
        }

        always {
            echo 'Testing pipeline finished.'
        }
    }
}
