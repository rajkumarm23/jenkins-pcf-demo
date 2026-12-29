pipeline{
    agent any
    tools {
        jdk 'JDK 17'
        maven 'Maven 3.9.14'
    }
    environment {
        APP_NAME = 'jenkins-pcf-demo'
    }
    stages{
        stage('Checkout') {
            steps {
                echo 'Fetching source code from github repo...'
                checkout scm
            }
        }
        stage('Build') {
            steps {
                echo 'Building the application...'
                bat 'mvn clean compile'
            }
        }
        stage('Unit Test') {
            steps {
                echo 'Running unit tests...'
                bat 'mvn test'
            }
        }
        stage('Package') {
            steps {
                echo 'Packaging the application...'
                bat 'mvn clean package -DskipTests'
            }
        }
        stage('artifact') {
            steps {
                echo 'Archiving the artifact...'
                archiveArtifacts artifacts: '**/target/*.jar', fingerprint: true
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deploying the application...'
                // Add deployment steps here
                bat 'cf push %APP_NAME% -f manifest.yml'
            }
        }
    }
    Post{

        success {
            echo 'Pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed. Please check the logs.'
        }
        always {
             echo 'Pipeline execution completed'

        }
    }
}
