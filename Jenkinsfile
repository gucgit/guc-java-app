pipeline {
    agent any

    parameters {
        choice(
            name: 'BUILD_TYPE',
            choices: ['test', 'package'],
            description: 'Choose what the pipeline should execute'
        )
    }

    stages {

        stage('Test') {
            when {
                expression {
                    params.BUILD_TYPE == 'test'
                }
            }

            steps {
                dir('guc-backend/guc-backend') {
                    sh 'mvn clean test'
                }
            }
        }

        stage('Package') {
            when {
                expression {
                    params.BUILD_TYPE == 'package'
                }
            }

            steps {
                dir('guc-backend/guc-backend') {
                    sh 'mvn clean package -DskipTests'
                }
            }
        }
    }

    post {
        always {
            echo "Build type selected: ${params.BUILD_TYPE}"
        }

        success {
            echo 'Pipeline succeeded'
        }

        failure {
            echo 'Pipeline failed'
        }
    }
}
