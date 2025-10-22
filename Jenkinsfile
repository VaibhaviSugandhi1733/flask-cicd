pipeline {
    agent any

    environment {
        DOCKERHUB_CREDENTIALS = 'dockerhub-creds'
        IMAGE_NAME = "vaibhavisugandhi1733/flask-jenkins-cicd"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                script {
                    GIT_SHORT_COMMIT = sh(script: "git rev-parse --short HEAD", returnStdout: true).trim()
                    env.IMAGE_TAG = "${GIT_SHORT_COMMIT}"
                }
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'python3 -m venv venv'
                sh '. venv/bin/activate && pip install -r requirements.txt'
            }
        }

        stage('Run Tests') {
            steps {
                sh '. venv/bin/activate && pytest -v --maxfail=1 --disable-warnings'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh "docker build -t ${IMAGE_NAME}:${IMAGE_TAG} ."
            }
        }

        stage('Push Docker Image') {
            steps {
                withCredentials([usernamePassword(credentialsId: env.DOCKERHUB_CREDENTIALS, usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh 'echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin'
                    sh "docker push ${IMAGE_NAME}:${IMAGE_TAG}"
                    sh "docker tag ${IMAGE_NAME}:${IMAGE_TAG} ${IMAGE_NAME}:latest"
                    sh "docker push ${IMAGE_NAME}:latest"
                }
            }
        }

        stage('Deploy Container') {
            steps {
                sh '''
                    if docker ps -q --filter "name=flask-jenkins-cicd" | grep -q .; then
                        docker stop flask-jenkins-cicd || true
                        docker rm flask-jenkins-cicd || true
                    fi
                    docker pull ${IMAGE_NAME}:${IMAGE_TAG}
                    docker run -d --name flask-jenkins-cicd -p 5000:5000 --restart unless-stopped ${IMAGE_NAME}:${IMAGE_TAG}
                '''
            }
        }
    }

    post {
        success {
            echo "✅ Pipeline succeeded: ${IMAGE_NAME}:${IMAGE_TAG} deployed successfully!"
        }
        failure {
            echo "❌ Pipeline failed."
        }
    }
}
