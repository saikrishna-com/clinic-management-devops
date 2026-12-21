pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '10'))
        timestamps()
    }

    environment {
        API_IMAGE = "clinic-management-api:ci-${BUILD_NUMBER}"
        WEB_IMAGE = "clinic-management-web:ci-${BUILD_NUMBER}"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('API Tests') {
            steps {
                sh '''
                    docker run --rm \
                      --user "$(id -u):$(id -g)" \
                      -e HOME=/tmp \
                      -v "$WORKSPACE:/workspace" \
                      -w /workspace \
                      node:22-bookworm-slim \
                      sh -c '
                        npm ci --prefix services/api &&
                        npm --prefix services/api test
                      '
                '''
            }
        }

        stage('Frontend Build') {
            steps {
                sh '''
                    docker run --rm \
                      --user "$(id -u):$(id -g)" \
                      -e HOME=/tmp \
                      -v "$WORKSPACE:/workspace" \
                      -w /workspace \
                      node:22-bookworm-slim \
                      sh -c '
                        npm ci --prefix services/web &&
                        npm --prefix services/web run build
                      '
                '''
            }
        }

        stage('Docker Image Build') {
            steps {
                sh '''
                    docker build \
                      -f services/api/Dockerfile \
                      -t "$API_IMAGE" .

                    docker build \
                      -f services/web/Dockerfile \
                      -t "$WEB_IMAGE" .
                '''
            }
        }

        stage('Trivy Security Scan') {
            steps {
                sh '''
                    echo "Scanning API image..."
                    trivy image \
                      --severity HIGH,CRITICAL \
                      --exit-code 0 \
                      "$API_IMAGE"

                    echo "Scanning frontend image..."
                    trivy image \
                      --severity HIGH,CRITICAL \
                      --exit-code 0 \
                      "$WEB_IMAGE"
                '''
            }
        }
    }

    post {
        success {
            echo 'CI pipeline completed successfully.'
        }

        failure {
            echo 'CI pipeline failed. Check the failed stage in Jenkins.'
        }
    }
}
