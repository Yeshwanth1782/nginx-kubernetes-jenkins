pipeline {

    agent any

    environment {
        NAMESPACE = 'nginx'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Verify Kubernetes') {
            steps {
                sh '''
                    echo "Checking Kubernetes connection..."
                    kubectl cluster-info
                    kubectl get nodes
                '''
            }
        }

        stage('Create Namespace') {
            steps {
                sh '''
                    kubectl apply -f namespace.yml
                '''
            }
        }

        stage('Deploy Application') {
            steps {
                sh '''
                    kubectl apply -f nginx-deployment.yml
                '''
            }
        }

        stage('Deploy ClusterIP') {
            steps {
                sh '''
                    kubectl apply -f nginx-clusterip.yml
                '''
            }
        }

        stage('Deploy NodePort') {
            steps {
                sh '''
                    kubectl apply -f nginx-nodeport.yml
                '''
            }
        }

        stage('Deploy HPA') {
            steps {
                sh '''
                    kubectl apply -f nginx-hpa.yml
                '''
            }
        }

        stage('Wait for Deployment') {
            steps {
                sh '''
                    kubectl rollout status deployment/nginx-web \
                    -n ${NAMESPACE} \
                    --timeout=120s
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    echo "===== PODS ====="
                    kubectl get pods -n ${NAMESPACE}

                    echo "===== DEPLOYMENT ====="
                    kubectl get deployment -n ${NAMESPACE}

                    echo "===== SERVICES ====="
                    kubectl get svc -n ${NAMESPACE}

                    echo "===== HPA ====="
                    kubectl get hpa -n ${NAMESPACE}
                '''
            }
        }
    }

    post {

        success {
            echo 'Kubernetes deployment completed successfully.'
        }

        failure {
            echo 'Kubernetes deployment failed.'
        }
    }
}   
