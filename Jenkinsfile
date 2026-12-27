pipeline {
    agent any

    environment {
        AWS_REGION       = 'us-east-1'
        ECR_REGISTRY     = '735566955053.dkr.ecr.us-east-1.amazonaws.com'
        FRONTEND_REPO    = "${ECR_REGISTRY}/devops-challenge-frontend"
        BACKEND_REPO     = "${ECR_REGISTRY}/devops-challenge-backend"
        ECS_CLUSTER      = 'devops-challenge-cluster'
        FRONTEND_SERVICE = 'devops-challenge-frontend-service'
        BACKEND_SERVICE  = 'devops-challenge-backend-service'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Images') {
            steps {
                sh 'docker build -t devops-challenge-frontend:latest ./frontend'
                sh 'docker build -t devops-challenge-backend:latest ./backend'
            }
        }

        stage('Push to ECR') {
            steps {
                withCredentials([[$class: 'AmazonWebServicesCredentialsBinding', credentialsId: 'aws-flavabox']]) {
                    sh '''
                        aws ecr get-login-password --region ${AWS_REGION} | docker login --username AWS --password-stdin ${ECR_REGISTRY}
                        docker tag devops-challenge-frontend:latest ${FRONTEND_REPO}:latest
                        docker tag devops-challenge-backend:latest ${BACKEND_REPO}:latest
                        docker push ${FRONTEND_REPO}:latest
                        docker push ${BACKEND_REPO}:latest
                    '''
                }
            }
        }

        stage('Deploy to ECS') {
            steps {
                withCredentials([[$class: 'AmazonWebServicesCredentialsBinding', credentialsId: 'aws-flavabox']]) {
                    sh '''
                        aws ecs update-service --cluster ${ECS_CLUSTER} --service ${FRONTEND_SERVICE} --force-new-deployment --region ${AWS_REGION}
                        aws ecs update-service --cluster ${ECS_CLUSTER} --service ${BACKEND_SERVICE} --force-new-deployment --region ${AWS_REGION}
                    '''
                }
            }
        }
    }
}