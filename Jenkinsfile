pipeline {
    agent { label 'rootless-docker' }

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    triggers {
        pollSCM('* * * * *')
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
                    docker --version
                    docker info | grep -i rootless
                    docker compose version
                    terraform -v
                    ansible --version | head -1
                '''
            }
        }

        stage('Backend Dependencies') {
            steps {
                sh 'docker run --rm -v "$WORKSPACE/backend:/app" -w /app node:22-alpine npm ci'
            }
        }

        stage('Frontend Dependencies') {
            steps {
                sh 'docker run --rm -v "$WORKSPACE/frontend:/app" -w /app node:22-alpine npm ci'
            }
        }

        stage('Frontend Lint') {
            steps {
                sh 'docker run --rm -v "$WORKSPACE/frontend:/app" -w /app node:22-alpine npm run lint'
            }
        }

        stage('Frontend Build') {
            steps {
                sh 'docker run --rm -v "$WORKSPACE/frontend:/app" -w /app node:22-alpine npm run build'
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

        // ================= CD PART =================

       stage('Terraform: Read existing Azure VM') {
    steps {
        dir('terraform') {
            sh 'terraform init -input=false'
        }

        script {
            env.VM_IP = sh(
                script: 'terraform -chdir=terraform output -raw public_ip',
                returnStdout: true
            ).trim()
        }
    }
}

        stage('Ansible: Deploy to Azure VM') {
            steps {
               script {
    if (env.VM_IP != '20.214.183.24') {
        error('Unexpected Azure IP. Deployment stopped.')
    }
}
                withCredentials([file(credentialsId: 'chaceylon-env', variable: 'ENV_FILE')]) {
                    sh '''
                        export ANSIBLE_HOST_KEY_CHECKING=False
                        ansible-playbook -i "$VM_IP," -u azureuser \
                          --private-key ~/.ssh/chaceylon_key \
                          -e "env_file=$ENV_FILE image_tag=$IMAGE_TAG" \
                          ansible/deploy.yml
                    '''
                }
            }
        }
    }

    post {
        success {
            echo "Deployed! Website: http://${env.VM_IP}"
        }
        failure {
            echo 'Pipeline failed. Check Console Output.'
        }
        always {
            sh 'docker logout || true'
        }
    }
}