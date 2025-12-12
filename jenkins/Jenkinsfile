pipeline {
    agent any

    stages {
        stage('Checkout Repo') {
            steps {
                git 'https://github.com/aravinddurai17/k8s-monitoring.git'
            }
        }

        stage('Install Monitoring Stack') {
            steps {
                sh '''
                kubectl create namespace monitoring || true

                helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
                helm repo update

                helm upgrade --install monitoring prometheus-community/kube-prometheus-stack \
                  -n monitoring --create-namespace
                '''
            }
        }

        stage('Deploy NGINX + Exporter') {
            steps {
                sh '''
                kubectl apply -f nginx/ -n monitoring
                '''
            }
        }

        stage('Apply ServiceMonitor + Alerts') {
            steps {
                sh '''
                kubectl apply -f prometheus/ -n monitoring
                '''
            }
        }

        stage('Deploy Grafana Dashboard') {
            steps {
                sh '''
                kubectl apply -f grafana/ -n monitoring
                '''
            }
        }
    }
}
