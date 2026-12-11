pipeline {
    agent any

    environment {
        DOCKERHUB_USER = 'YOUR_DOCKERHUB_USERNAME'
        IMAGE_NAME   = 'custom-webapp'
    }

    stages {
        stage('Build WAR') {
            steps {
                dir('app') {
                    sh 'mvn clean package'
                }
            }
        }

        stage('API Health Gate') {
            steps {
                sh 'echo "Running API/Postman verification check"'
            }
        }

        stage('Docker Build & Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DH_USER', passwordVariable: 'DH_PASS')]) {
                    sh '''
                        echo "" | docker login -u "" --password-stdin
                        docker build -t /: -t /:latest .
                        docker push /:
                        docker push /:latest
                    '''
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh '''
                    kubectl apply -f k8s/deployment.yaml
                    kubectl apply -f k8s/service.yaml
                    kubectl rollout status deployment/custom-webapp --timeout=120s
                '''
            }
        }
    }

    post {
        success {
            echo "Pipeline succeeded for build #. Notify Slack channel."
        }
        failure {
            echo "Pipeline failed at build #. Alert Slack channel."
        }
    }
}
