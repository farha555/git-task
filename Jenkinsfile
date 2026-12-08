pipeline {
    agent any

    triggers {
        pollSCM('H/2 * * * *')
    }

    environment {
        IMAGE = 'farhashibin53/git-task-web'
        TAG   = "${env.BUILD_NUMBER}"
        TMPDIR = '/var/lib/jenkins/tmp'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build image') {
            steps {
                sh 'docker build --pull --no-cache -t $IMAGE:$TAG .'
            }
        }

        stage('Trivy scan') {
            steps {
                sh 'trivy image --timeout 15m --no-progress --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1 $IMAGE:$TAG'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
                                                  usernameVariable: 'DH_USER',
                                                  passwordVariable: 'DH_PASS')]) {
                    sh '''
                        echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin
                        docker push $IMAGE:$TAG
                        docker logout
                    '''
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                withCredentials([file(credentialsId: 'kubeconfig', variable: 'KUBECONFIG')]) {
                    sh '''
                        kubectl --request-timeout=120s apply --validate=false -f k8s/namespace.yaml
                        kubectl --request-timeout=120s apply --validate=false -f k8s/service.yaml
                        sed "s|image: .*|image: $IMAGE:$TAG|" k8s/deployment.yaml | kubectl --request-timeout=120s apply --validate=false -f -
                        kubectl rollout status deployment/git-task-web -n webapp --timeout=600s
                    '''
                }
            }
        }
    }

    post {
        always {
            sh 'docker rmi $IMAGE:$TAG || true'
        }
    }
}
