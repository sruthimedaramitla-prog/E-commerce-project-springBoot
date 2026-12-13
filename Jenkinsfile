pipeline {

    agent any

    tools {
        maven 'maven-3.9'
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
    }
}