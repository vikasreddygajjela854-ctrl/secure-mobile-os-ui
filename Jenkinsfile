pipeline {
    agent any

    environment {
        IMAGE_NAME     = 'vikasgajjela/secure-mobile-os-ui'
        IMAGE_TAG      = 'latest'
        CONTAINER_NAME = 'secure-mobile-os-ui-live'
        HOST_PORT      = '8081'
    }

    stages {
        stage('1. Checkout') {
            steps {
                checkout scm
            }
        }

        stage('2. Validate Project Files') {
            steps {
                script {
                    if (isUnix()) {
                        sh 'test -f Dockerfile && test -f index.html && test -f script.js && test -f style.css'
                        sh 'ls -la'
                    } else {
                        bat 'if not exist Dockerfile exit /b 1'
                        bat 'if not exist index.html exit /b 1'
                        bat 'if not exist script.js exit /b 1'
                        bat 'if not exist style.css exit /b 1'
                        bat 'dir'
                    }
                }
            }
        }

        stage('3. Clean Docker Rebuild') {
            steps {
                script {
                    if (isUnix()) {
                        sh "docker build --no-cache -t ${IMAGE_NAME}:${IMAGE_TAG} ."
                    } else {
                        bat "docker build --no-cache -t ${IMAGE_NAME}:${IMAGE_TAG} ."
                    }
                }
            }
        }

        stage('4. Push to Docker Hub') {
            steps {
                script {
                    withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                        if (isUnix()) {
                            sh 'echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin'
                            sh "docker push ${IMAGE_NAME}:${IMAGE_TAG}"
                        } else {
                            bat 'echo %DOCKER_PASS% | docker login -u %DOCKER_USER% --password-stdin'
                            bat "docker push ${IMAGE_NAME}:${IMAGE_TAG}"
                        }
                    }
                }
            }
        }

        stage('5. Deploy Container') {
            steps {
                script {
                    if (isUnix()) {
                        sh "docker rm -f ${CONTAINER_NAME} || true"
                        sh "docker run -d --name ${CONTAINER_NAME} -p ${HOST_PORT}:80 ${IMAGE_NAME}:${IMAGE_TAG}"
                    } else {
                        bat "docker rm -f ${CONTAINER_NAME} 2>nul || exit /b 0"
                        bat "docker run -d --name ${CONTAINER_NAME} -p ${HOST_PORT}:80 ${IMAGE_NAME}:${IMAGE_TAG}"
                    }
                }
            }
        }

        stage('6. Container Health Check') {
            steps {
                script {
                    if (isUnix()) {
                        sh "sleep 3 && docker ps --filter name=${CONTAINER_NAME}"
                    } else {
                        bat "timeout /t 3 /nobreak >nul && docker ps --filter name=${CONTAINER_NAME}"
                    }
                }
            }
        }

        stage('7. Verify Live Website') {
            steps {
                script {
                    if (isUnix()) {
                        sh "curl -f -s -o /dev/null -w '%{http_code}\\n' http://localhost:${HOST_PORT}"
                    } else {
                        bat "curl -f -s -o nul -w \"%%{http_code}\\n\" http://localhost:${HOST_PORT}"
                    }
                }
            }
        }
    }
}