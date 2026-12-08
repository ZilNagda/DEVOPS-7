
pipeline {
    agent any

    environment {
        IMAGE_NAME = 'devsecops-app'
        CONTAINER_NAME = 'devsecops-container'
    }

    stages {

        stage('Checkout Source Code') {
            steps {
                checkout scm
                echo 'Source code fetched successfully'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} .'
            }
        }

        stage('Filesystem Security Scan') {
            steps {
                sh '''
                trivy fs \
                  --format json \
                  --output trivy-fs-report.json \
                  --exit-code 1 \
                  --severity HIGH,CRITICAL .
                '''
            }
        }

        stage('Docker Image Security Scan') {
            steps {
                sh '''
                trivy image \
                  --format json \
                  --output trivy-image-report.json \
                  --exit-code 1 \
                  --severity HIGH,CRITICAL \
                  ${IMAGE_NAME}:${BUILD_NUMBER}
                '''
            }
        }

        stage('Deploy Application') {
            steps {
                sh '''
                docker rm -f ${CONTAINER_NAME} || true

                docker run -d \
                  --name ${CONTAINER_NAME} \
                  -p 8080:80 \
                  ${IMAGE_NAME}:${BUILD_NUMBER}
                '''
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: '*report.json',
                allowEmptyArchive: true
        }

        success {
            echo 'Application deployed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check the build logs and security reports.'
        }
    }
}