       
pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'cithit/tewelljd'
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out Lab 5.1 source code'
                checkout scm
            }
        }

        stage('Static Code Analysis') {
            steps {
                echo 'Running HTMLHint static code testing'
                sh '''
                    npm install --no-save --no-audit htmlhint@0.16.3
                    ./node_modules/.bin/htmlhint index.html
                '''
            }
        }

        stage('Docker Build') {
            steps {
                echo 'Building Docker image'
                sh '''
                    docker build -t ${DOCKER_IMAGE}:build-${BUILD_NUMBER} .
                '''
            }
        }

        stage('Application Test') {
            steps {
                echo 'Verifying Docker image'
                sh '''
                    docker image inspect ${DOCKER_IMAGE}:build-${BUILD_NUMBER}
                    test -s index.html
                '''
            }
        }

        stage('DockerHub Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'roseaw-dockerhub',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login \
                            -u "$DOCKER_USER" --password-stdin
                        docker push ${DOCKER_IMAGE}:build-${BUILD_NUMBER}
                        docker logout
                    '''
                }
            }
        }

        stage('Kubernetes Deploy') {
            steps {
                withCredentials([file(
                    credentialsId: 'tewelljd-fl26',
                    variable: 'KUBECONFIG'
                )]) {
                    sh '''
                        kubectl apply -f deployment.yaml
                        kubectl set image deployment/dev-deployment \
                            nginx=${DOCKER_IMAGE}:build-${BUILD_NUMBER}
                        kubectl rollout status deployment/dev-deployment \
                            --timeout=120s
                    '''
                }
            }
        }

        stage('Deployment Verification') {
            steps {
                withCredentials([file(
                    credentialsId: 'tewelljd-fl26',
                    variable: 'KUBECONFIG'
                )]) {
                    sh '''
                        kubectl get deployments
                        kubectl get pods
                        kubectl get services
                        kubectl get ingress
                        kubectl get endpoints dev-service
                        kubectl get pods --show-labels
                        kubectl describe ingress lab5-1-ingress
                        kubectl run lab5-1-test --image=curlimages/curl:latest --restart=Never --rm -i --command -- curl -v --max-time 10 http://dev-service/
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Lab 5.1 CI/CD pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed. Check the Jenkins console output.'
        }
    }
}
