
pipeline {
    agent any

    options {
        timestamps()
        buildDiscarder(logRotator(
            numToKeepStr: '10'
        ))
        disableConcurrentBuilds()
    }

    environment {
        APP_NAME = 'cicd-training'
        ENVIRONMENT = 'dev'
    }

    parameters {
        choice(
            name: 'DEPLOY_ENV',
            choices: ['dev', 'qa', 'prod'],
            description: 'Select deployment environment'
        )

        booleanParam(
            name: 'RUN_TESTS',
            defaultValue: true,
            description: 'Run automated tests?'
        )
    }

    stages {

        stage('Initialize') {
            steps {
                echo "Application: ${APP_NAME}"
                echo "Selected environment: ${params.DEPLOY_ENV}"
                echo "Build number: ${BUILD_NUMBER}"
            }
        }

        stage('Checkout') {
            steps {
                echo 'Checking out source code'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Building application'
                echo 'Build completed successfully'
            }
        }

        stage('Test') {
            when {
                expression {
                    return params.RUN_TESTS
                }
            }
            steps {
                echo 'Executing automated tests'
                echo 'All tests passed'
            }
        }

        stage('Deployment Preparation') {
            steps {
                echo "Preparing deployment for ${params.DEPLOY_ENV}"
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check Console Output.'
        }

        always {
            echo 'Pipeline execution finished.'
        }
    }
}
