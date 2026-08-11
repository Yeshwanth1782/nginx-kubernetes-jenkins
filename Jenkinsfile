pipeline {

    agent any

    environment {
        NAMESPACE = 'nginx'
        KUBECONFIG = '/var/lib/jenkins/.kube/config'
        PATH = "/usr/local/bin:${env.PATH}"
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
                    echo "Checking Kubernetes..."
                    kubectl config current-context
                    kubectl get nodes
                    kubectl cluster-info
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
            echo 'Deployment successful!'
        }

        failure {
            echo 'Deployment failed!'
        }
    }
} 
