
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
            echo "Selected environment: ${params.ENVIRONMENT}"
            steps {
                
                echo 'Preparing application'
                sh 'ls -l'
            }
        }

        stage('Test') {
            steps {
                sh 'test -f index.html'
                echo 'Application test successful'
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
    }
}
