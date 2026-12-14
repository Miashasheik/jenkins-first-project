
pipeline {
    agent {
        label 'SAMPLE'
    }
    parameters {
        choice(
        name: 'ENVIRONMENT',
        choices: ['dev', 'qa', 'prod'],
        description: 'Select environment'
    )
    }
    environment {
        DOCKER_IMAGE = 'maahirasheik/jenkins-first-project'
    }

    stages {
        stage('Check Agent') {
            steps {
                echo 'Running on Jenkins Agent'
                sh 'hostname'
                sh 'whoami'
                sh 'java -version'
            }
        }

        stage('Check Workspace') {
            steps {
                sh 'pwd'
                sh 'ls -l'
            }
        }

        stage('GitHub Authentication') {
            steps {
                git branch: 'main',
            credentialsId: 'github-token',
            url: 'https://github.com/Miashasheik/jenkins-first-project.git'
            }
        }

        stage('Test') {
            steps {
                sh 'test -f index.html'
                echo 'Test passed'
            }
        }

        stage('Failure Practice') {
            steps {
                catchError(
            buildResult: 'SUCCESS',
            stageResult: 'SUCCESS'
        ) {
                    sh 'exit 1'
                }

                echo 'Failure was handled'
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
            docker --version
            docker build -t $DOCKER_IMAGE:$BUILD_NUMBER .
        '''
            }
        }

        stage('Docker Hub Login') {
            steps {
                withCredentials([
            usernamePassword(
                credentialsId: 'dockerhub-credentials',
                usernameVariable: 'DOCKER_USER',
                passwordVariable: 'DOCKER_PASS'
            )
        ]) {
                    sh '''
                echo "$DOCKER_PASS" | docker login \
                    -u "$DOCKER_USER" --password-stdin
            '''
                }
            }
        }

        stage('Docker Push') {
            steps {
                sh 'docker push $DOCKER_IMAGE:$BUILD_NUMBER'
            }
        }

        stage('Build') {
            steps {
                echo "Selected environment: ${params.ENVIRONMENT}"
                echo 'Preparing application'
                echo "Build Number: ${BUILD_NUMBER}"
                echo "Job Name: ${JOB_NAME}"
                echo "Workspace: ${WORKSPACE}"
                sh 'ls -l'
            }
        }

        stage('Credentials Practice') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'demo-credential',
                        usernameVariable: 'MY_USER',
                        passwordVariable: 'MY_PASSWORD'
                    )
                ]) {
                    sh '''
                        echo "Username is: $MY_USER"
                        echo "Password is hidden"
                    '''
                }
            }
        }

        stage('Install Nginx') {
            steps {
                sh 'sudo dnf install nginx -y'
            }
        }

        stage('Deploy to prod') {
            when {
                expression {
                    params.ENVIRONMENT == 'prod'
                }
            }
            steps {
                echo 'Deploying to Prod server'
                sh 'sudo cp index.html /usr/share/nginx/html/index.html'
            }
        }


        stage('Production Approval') {
            when {
                expression {
                    params.ENVIRONMENT == 'prod'
                }
            }
            steps {
                input message: 'Approve production deployment?',
              ok: 'Approve'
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
                sh 'curl -f http://localhost'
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
            echo 'Pipeline execution finished'
        }
    }
}
