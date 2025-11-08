pipeline {
    agent any

    environment {
        DOCKER_IMAGE_BACKEND = 'your-dockerhub-username/estore-backend'
        DOCKER_IMAGE_FRONTEND = 'your-dockerhub-username/estore-frontend'
        DOCKER_TAG = "${env.BUILD_NUMBER}"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Backend') {
            steps {
                dir('backend') {
                    sh 'mvn clean package -DskipTests'
                }
            }
        }

        stage('Test Backend') {
            steps {
                dir('backend') {
                    sh 'mvn test'
                }
            }
        }

        stage('Build Frontend') {
            steps {
                dir('frontend') {
                    sh 'npm install'
                    sh 'npm run build'
                }
            }
        }

        stage('Test Frontend') {
            steps {
                dir('frontend') {
                    sh 'npm test -- --watchAll=false'
                }
            }
        }

        stage('Build Docker Images') {
            steps {
                script {
                    // Build backend image
                    docker.build("${DOCKER_IMAGE_BACKEND}:${DOCKER_TAG}", "-f Dockerfile.backend .")
                    // Build frontend image
                    docker.build("${DOCKER_IMAGE_FRONTEND}:${DOCKER_TAG}", "-f Dockerfile.frontend .")
                }
            }
        }

        stage('Push Docker Images') {
            steps {
                script {
                    docker.withRegistry('https://registry.hub.docker.com', 'docker-credentials') {
                        docker.image("${DOCKER_IMAGE_BACKEND}:${DOCKER_TAG}").push()
                        docker.image("${DOCKER_IMAGE_FRONTEND}:${DOCKER_TAG}").push()
                        docker.image("${DOCKER_IMAGE_BACKEND}:${DOCKER_TAG}").push('latest')
                        docker.image("${DOCKER_IMAGE_FRONTEND}:${DOCKER_TAG}").push('latest')
                    }
                }
            }
        }

        stage('Deploy to Staging') {
            when {
                branch 'develop'
            }
            steps {
                script {
                    // Deploy to staging environment
                    sh 'kubectl apply -f kubernetes/deployment.yml --namespace=staging'
                    sh 'kubectl set image deployment/estore-backend estore-backend=${DOCKER_IMAGE_BACKEND}:${DOCKER_TAG} --namespace=staging'
                    sh 'kubectl set image deployment/estore-frontend estore-frontend=${DOCKER_IMAGE_FRONTEND}:${DOCKER_TAG} --namespace=staging'
                }
            }
        }

        stage('Deploy to Production') {
            when {
                branch 'main'
            }
            steps {
                script {
                    // Deploy to production environment
                    sh 'kubectl apply -f kubernetes/deployment.yml --namespace=production'
                    sh 'kubectl set image deployment/estore-backend estore-backend=${DOCKER_IMAGE_BACKEND}:${DOCKER_TAG} --namespace=production'
                    sh 'kubectl set image deployment/estore-frontend estore-frontend=${DOCKER_IMAGE_FRONTEND}:${DOCKER_TAG} --namespace=production'
                }
            }
        }
    }

    post {
        always {
            // Clean up workspace
            cleanWs()
        }
        success {
            echo 'Pipeline succeeded!'
        }
        failure {
            echo 'Pipeline failed!'
        }
    }
}