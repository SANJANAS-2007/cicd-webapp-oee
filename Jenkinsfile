pipeline {
    agent any

    tools {
        jdk 'JDK-25'
        maven 'Maven-3.10.3'
    }

    environment {
        IMAGE_NAME = 'custom-webapp'
    }

    stages {

        // Stage 1: Verify Maven configuration
        stage('Check Maven Configuration') {
            steps {
                dir('app') {
                    bat '''
                        echo Checking pom.xml configuration...
                        type pom.xml
                    '''
                }
            }
        }

        // Stage 2: Build WAR using Maven
        stage('Build WAR') {
            steps {
                dir('app') {
                    bat 'mvn clean package'
                }
            }
        }

        // Stage 3: Validate WAR file
        stage('Validate WAR') {
            steps {
                bat '''
                    if not exist app\\target\\custom-webapp.war (
                        echo WAR file not found!
                        exit /b 1
                    )
                    echo WAR file generated successfully.
                '''
            }
        }

        // Stage 4: Build Docker image and push
        stage('Docker Build & Push') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DH_USER',
                        passwordVariable: 'DH_PASS'
                    )
                ]) {
                    bat '''
                        @echo off
                        echo Logging in to Docker Hub...

                        echo %DH_PASS% | docker login -u "%DH_USER%" --password-stdin
                        if errorlevel 1 exit /b 1

                        echo Building Docker image...

                        docker build -t %DH_USER%/%IMAGE_NAME%:%BUILD_NUMBER% -t %DH_USER%/%IMAGE_NAME%:latest .
                        if errorlevel 1 exit /b 1

                        echo Pushing Docker images...

                        docker push %DH_USER%/%IMAGE_NAME%:%BUILD_NUMBER%
                        if errorlevel 1 exit /b 1

                        docker push %DH_USER%/%IMAGE_NAME%:latest
                        if errorlevel 1 exit /b 1

                        echo Docker image pushed successfully.
                        docker logout
                    '''
                }
            }
        }

        // Stage 5: Deploy to Kubernetes
        stage('Deploy to Kubernetes') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DH_USER',
                        passwordVariable: 'DH_PASS'
                    )
                ]) {
                    bat '''
                        echo Applying Kubernetes deployment...

                        kubectl apply -f k8s/deployment.yaml
                        if errorlevel 1 exit /b 1

                        kubectl apply -f k8s/service.yaml
                        if errorlevel 1 exit /b 1

                        echo Updating deployment image...

                        kubectl set image deployment/custom-webapp custom-webapp=%DH_USER%/%IMAGE_NAME%:%BUILD_NUMBER%
                        if errorlevel 1 exit /b 1

                        echo Waiting for rollout...

                        kubectl rollout status deployment/custom-webapp --timeout=120s
                        if errorlevel 1 exit /b 1
                    '''
                }
            }
        }

        // Stage 6: Newman API testing
        stage('API Health Gate') {
            steps {
                bat '''
                    echo Running API health tests using Newman...

                    newman run tests/postman/postman_collection.json --env-var "baseUrl=http://localhost:30080" --bail

                    if errorlevel 1 exit /b 1

                    echo API health tests passed successfully.
                '''
            }
        }
    }

    post {
        success {
            echo "CI/CD Pipeline completed successfully!"
            echo "Build Number: ${BUILD_NUMBER}"
            echo "Docker Image: custom-webapp:${BUILD_NUMBER}"
        }

        failure {
            echo "CI/CD Pipeline failed!"
            echo "Failed Build Number: ${BUILD_NUMBER}"
        }

        always {
            echo "Pipeline execution completed."
        }
    }
}