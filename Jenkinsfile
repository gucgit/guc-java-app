pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                sh '''
                    cd guc-backend/guc-backend
                    mvn clean package -DskipTests
                '''
            }
        }

        stage('Test') {
            steps {
                sh '''
                    cd guc-backend/guc-backend
                    mvn test
                '''
            }
        }
    }
}