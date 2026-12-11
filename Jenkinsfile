
pipeline {
    agent any

    parameters {
        choice(
            name: 'ENVIRONMENT',
            choices: ['dev', 'qa', 'prod'],
            description: 'Select deployment environment'
        )
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        
        stage('Build') {
            steps {
                echo "Build Number: ${BUILD_NUMBER}"
                echo "Job Name: ${JOB_NAME}"
                echo "Workspace: ${WORKSPACE}"
            }
        }

        // stage('Build') {
        //     steps {
        //         echo "Selected environment: ${params.ENVIRONMENT}"
        //         echo 'Preparing application'
        //         sh 'ls -l'
        //     }
        // }

        // stage('Test') {
        //     steps {
        //         sh 'test -f index.html'
        //         echo 'Application test successful'
        //     }
        // }

        // stage('Test') {
        //     steps {
        //         echo 'Running application tests'
        //         sh 'test -f abc.html'
        //         echo 'Application test successful'
        //     }
        // }

        stage('Test') {
            steps {
                catchError(buildResult: 'UNSTABLE', stageResult: 'FAILURE') {
                    sh 'test -f abc.html'
                }
                echo 'Continuing pipeline after test failure'
            }
        }

        stage('Install Nginx') {
            steps {
                sh '''
                    sudo dnf install nginx -y
                '''
            }
        }

        stage('Deploy') {
            when {
                expression {
                    params.ENVIRONMENT == 'dev'
                }
            }

            steps {
                echo "Deploying application to ${params.ENVIRONMENT}"
                sh '''
                    sudo cp index.html /usr/share/nginx/html/index.html

                '''
            }
        }

        stage('Start Nginx') {
            steps {
                sh '''
                    sudo systemctl enable nginx
                    sudo systemctl restart nginx
                '''
            }
        }

        stage('Verify') {
            steps {
                sh '''
                    curl -f http://localhost
                '''
            }
        }
    }

    post {
        success {
            echo 'Application deployed successfully!'
        }

        failure {
            echo 'Pipeline failed!'
        }
        always {
            echo 'pipeline execution finished '
        }
    }
}
