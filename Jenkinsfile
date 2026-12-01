pipeline {
    agent { label 'kubectl' }
    triggers { pollSCM('H/10 * * * *') }
    options { disableConcurrentBuilds() }
    stages {
        stage('Show change') {
            steps {
                sh 'git log -1 --oneline'
            }
        }
        stage('Validate') {
            steps {
                sh 'kubectl apply --dry-run=server -f web-deployment.yaml -f web-service.yaml'
            }
        }
        stage('Deploy') {
            steps {
                sh 'kubectl apply -f web-deployment.yaml -f web-service.yaml'
            }
        }
        stage('Monitor') {
            steps {
                sh 'kubectl rollout status deployment/web-deployment --timeout=300s'
                sh 'kubectl get pods -l app=web -o wide'
                sh 'kubectl get service web-service'
            }
        }
    }
}
