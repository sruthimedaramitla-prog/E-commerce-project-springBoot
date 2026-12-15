pipeline {

    agent any

    tools {
        maven 'maven-3.9'
    }

    environment {
        IMAGE_NAME = "ecommerce-app"
        IMAGE_TAG = "${BUILD_NUMBER}"
        DOCKER_REPO = "sruthimedatamitla@gmail.com/ecommerce-app"
    }

    stages {

        stage('Git Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Maven Build') {
            steps {
                sh 'mvn clean package -DskipTests'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('sonarqube') {
                    sh '''
                    mvn org.sonarsource.scanner.maven:sonar-maven-plugin:sonar \
                    -Dsonar.projectKey=ecommerce-project
                    '''
                }
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                docker build \
                -t ${IMAGE_NAME}:${IMAGE_TAG} \
                -t ${IMAGE_NAME}:latest .
                '''
            }
        }

        stage('Docker Tag') {
            steps {
                sh '''
                docker tag ${IMAGE_NAME}:${IMAGE_TAG} ${DOCKER_REPO}:${IMAGE_TAG}
                docker tag ${IMAGE_NAME}:latest ${DOCKER_REPO}:latest
                '''
            }
        }

        stage('Docker Push') {
            steps {

                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {

                    sh '''
                    echo $DOCKER_PASS | docker login \
                    -u $DOCKER_USER \
                    --password-stdin

                    docker push ${DOCKER_REPO}:${IMAGE_TAG}

                    docker push ${DOCKER_REPO}:latest
                    '''
                }
            }
        }
    }
}

