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
        stage('Deploy to EC2') {
            steps {
                sh '''
                    set -e

                    echo "Tagging verified API image..."
                    docker tag "$API_IMAGE" clinic-management-new-api:latest

                    echo "Tagging verified frontend image..."
                    docker tag "$WEB_IMAGE" clinic-management-new-web:latest

                    echo "Deploying API and frontend..."

                    docker compose \
                      -p clinic-management-new \
                      -f /opt/clinic-management-new/docker-compose.yml \
                      up -d --no-build --force-recreate api web

                    echo "Waiting for API health check..."

                    for i in $(seq 1 30); do
                        if curl -fsS http://127.0.0.1/api/health; then
                            echo "Deployment successful."
                            exit 0
                        fi
                        sleep 5
                    done

                    echo "Deployment health check failed."
                    exit 1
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
