pipeline {
    agent any

    tools {
        maven 'Maven3'
    }

    stages {
        stage('Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                bat 'mvn clean compile'
            }
        }

        stage('Automated Testing (JUnit)') {
            steps {
                bat 'mvn test'
            }
            post {
                always {
                    junit '**/target/surefire-reports/*.xml'
                }
            }
        }

        stage('Deploy to Staging') {
            steps {
                bat '''
                    mvn package -DskipTests
                    if not exist "C:\\staging-app" mkdir "C:\\staging-app"
                    copy /Y target\\*.jar "C:\\staging-app\\"
                '''
            }
        }
    }

    post {
        success {
            echo 'All JUnit tests passed! Application deployed to C:\\staging-app\\'
        }
        failure {
            echo 'Build or JUnit tests failed! Deployment aborted.'
        }
    }
}
