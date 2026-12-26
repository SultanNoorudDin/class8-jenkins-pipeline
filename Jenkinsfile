pipeline {
    agent any

    environment {
        APP_NAME = "flask-ci-project"
    }

    triggers {
        githubPush()
    }

    stages {
        stage("Checkout") {
            steps {
                checkout scm
            }
        }

        stage("Install") {
            steps {
                sh """
                    python3 -m venv venv
                    . venv/bin/activate
                    pip install --upgrade pip
                    pip install -r requirements.txt
                """
            }
        }

        stage("Test") {
            steps {
                sh """
                    . venv/bin/activate
                    pytest -v --junitxml=results.xml
                """
            }
            post {
                always {
                    junit "results.xml"
                }
            }
        }
    }

    post {
        success {
            echo "Pipeline succeeded for ${APP_NAME} (Build #${env.BUILD_NUMBER})"
        }
        failure {
            echo "Pipeline failed — check Console Output."
        }
        always {
            cleanWs()
        }
    }
}
