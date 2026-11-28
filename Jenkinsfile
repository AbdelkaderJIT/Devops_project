pipeline {
    agent any

    options {
        disableConcurrentBuilds(abortPrevious: true)
    }

    environment {
        BACK_IMAGE  = 'gadraaii/devops-backend'
        FRONT_IMAGE = 'gadraaii/devops-frontend'
    }

    triggers {
        githubPush()
        cron('H 2 * * *')
    }

    stages {
        stage('GIT') {
            steps {
                git branch: 'main', url: 'https://github.com/AbdelkaderJIT/Devops_project.git'
            }
        }
        stage('Build') {
            steps {
                dir('backend') { sh 'mvn clean compile' }
            }
        }
        stage('Tests') {
            steps {
                dir('backend') { sh 'mvn test' }
            }
        }
        stage('SonarQube') {
            steps {
                dir('backend') {
                    withSonarQubeEnv('sonarqube') {
                        sh 'mvn org.sonarsource.scanner.maven:sonar-maven-plugin:sonar'
                    }
                }
            }
        }
        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }
        stage('Package') {
            steps {
                dir('backend') { sh 'mvn package -DskipTests=true' }
            }
        }
        stage('Docker Images') {
            steps {
                dir('backend')  { sh 'docker build -t $BACK_IMAGE:$BUILD_NUMBER -t $BACK_IMAGE:latest .' }
                dir('frontend') { sh 'docker build -t $FRONT_IMAGE:$BUILD_NUMBER -t $FRONT_IMAGE:latest .' }
            }
        }
        stage('Push Docker Hub') {
            steps {
                catchError(buildResult: 'UNSTABLE', stageResult: 'FAILURE') {
                    withCredentials([usernamePassword(credentialsId: 'dockerhub', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                        retry(3) {
                            sh 'echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin'
                            sh 'docker push $BACK_IMAGE:$BUILD_NUMBER'
                            sh 'docker push $BACK_IMAGE:latest'
                            sh 'docker push $FRONT_IMAGE:$BUILD_NUMBER'
                            sh 'docker push $FRONT_IMAGE:latest'
                        }
                    }
                }
            }
        }
        stage('Deploy Minikube') {
            when {
                expression { currentBuild.currentResult == 'SUCCESS' }
            }
            steps {
                sh 'kubectl get nodes'
                sh 'for f in k8s/*.yaml; do sed "s/IMAGE_TAG/$BUILD_NUMBER/g" "$f" | kubectl apply -f -; done'
                sh 'kubectl rollout status deployment/mysql-db --timeout=600s'
                sh 'kubectl rollout status deployment/devops-backend --timeout=600s'
                sh 'kubectl rollout status deployment/devops-frontend --timeout=300s'
                sh 'kubectl get pods,svc'
            }
        }
    }

    post {
        always {
            sh 'docker logout || true'
        }
    }
}
