pipeline {
    agent { label 'rootless-docker' }

    options {
        timestamps()
    }

    environment {
        DOCKERHUB_USER = 'achinthawijerathna'
        IMAGE_TAG      = "${BUILD_NUMBER}"
        BACKEND_IMAGE  = "achinthawijerathna/chaceylon-backend"
        FRONTEND_IMAGE = "achinthawijerathna/chaceylon-frontend"
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out Chaceylon project'
                checkout scm
            }
        }

        stage('Environment Check') {
            steps {
                sh '''
                    echo "Checking Jenkins agent..."
                    whoami

                    echo "Checking Docker..."
                    docker --version
                    docker context show
                    docker info | grep -i rootless

                    echo "Checking Docker Compose..."
                    docker compose version

                    echo "Checking Node.js inside Docker..."
                    docker run --rm node:22-alpine node --version
                    docker run --rm node:22-alpine npm --version
                '''
            }
        }

        stage('Backend Dependencies') {
            steps {
                sh '''
                    docker run --rm \
                    -v "$WORKSPACE/backend:/app" \
                    -w /app \
                    node:22-alpine npm ci
                '''
            }
        }

        stage('Frontend Dependencies') {
            steps {
                sh '''
                    docker run --rm \
                    -v "$WORKSPACE/frontend:/app" \
                    -w /app \
                    node:22-alpine npm ci
                '''
            }
        }

        stage('Frontend Lint') {
            steps {
                sh '''
                    docker run --rm \
                    -v "$WORKSPACE/frontend:/app" \
                    -w /app \
                    node:22-alpine npm run lint
                '''
            }
        }

        stage('Frontend Build') {
            steps {
                sh '''
                    docker run --rm \
                    -v "$WORKSPACE/frontend:/app" \
                    -w /app \
                    node:22-alpine npm run build
                '''
            }
        }

        stage('Docker Compose Validation') {
            steps {
                sh '''
                    DB_PASSWORD=ci_test_password \
                    MYSQL_ROOT_PASSWORD=ci_test_root_password \
                    JWT_SECRET=ci_test_jwt_secret \
                    docker compose config -q
                '''
            }
        }

        stage('Docker Image Build') {
            steps {
                sh '''
                    docker build -t $BACKEND_IMAGE:$IMAGE_TAG -t $BACKEND_IMAGE:latest ./backend
                    docker build -t $FRONTEND_IMAGE:$IMAGE_TAG -t $FRONTEND_IMAGE:latest ./frontend
                '''
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
                                 usernameVariable: 'DH_USER',
                                 passwordVariable: 'DH_TOKEN')]) {
                    sh '''
                        echo "$DH_TOKEN" | docker login -u "$DH_USER" --password-stdin

                        docker push $BACKEND_IMAGE:$IMAGE_TAG
                        docker push $BACKEND_IMAGE:latest

                        docker push $FRONTEND_IMAGE:$IMAGE_TAG
                        docker push $FRONTEND_IMAGE:latest
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Chaceylon pipeline completed! Images are on Docker Hub.'
        }
        failure {
            echo 'Chaceylon pipeline failed. Check Console Output.'
        }
        always {
            sh 'docker logout || true'
        }
    }
}