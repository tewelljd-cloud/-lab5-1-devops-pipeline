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
