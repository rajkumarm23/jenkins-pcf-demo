pipeline{
    agent any
    tools {
        jdk 'JDK'
        maven 'Maven'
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
                archiveArtifacts artifacts: '**/target/*.war', fingerprint: true
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deploying to the local Tomcat server...'
                bat 'if not defined TOMCAT_HOME (echo TOMCAT_HOME must point to the local Tomcat installation on this Jenkins agent. & exit /b 1)'
                bat 'if not exist "%TOMCAT_HOME%\\webapps" (echo Tomcat webapps directory not found under TOMCAT_HOME. & exit /b 1)'
                bat 'copy /Y "target\\jenkins-pcf-demo-0.0.1-SNAPSHOT.war" "%TOMCAT_HOME%\\webapps\\jenkins-pcf-demo.war"'
            }
        }
    }
    post{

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
