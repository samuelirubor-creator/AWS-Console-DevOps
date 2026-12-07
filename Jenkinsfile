pipeline {
    agent any

    options {
        disableConcurrentBuilds()
    }

    environment {
        IMAGE = "sammy-store:${BUILD_NUMBER}"
        APP_SERVER = '10.0.2.178'
    }

    triggers {
        pollSCM('* * * * *')
    }

    stages {
        stage('Build') {
            steps {
                // Build the Docker image
                sh 'docker build -t $IMAGE .'
            }
        }

        stage('Test') {
            steps {
                // Verify Nginx configuration and website file
                sh '''
                    docker run --rm "$IMAGE" nginx -t
                    docker run --rm "$IMAGE" \
                        test -s /usr/share/nginx/html/index.html
                '''
            }
        }

        stage('Deploy') {
            steps {
                // Transfer and deploy the image via SSH
                withCredentials([sshUserPrivateKey(
                    credentialsId: 'app-server-ssh',
                    keyFileVariable: 'SSH_KEY',
                    usernameVariable: 'SSH_USER'
                )]) {
                    sh '''
                        docker save "$IMAGE" -o sammy-store.tar

                        scp -i "$SSH_KEY" sammy-store.tar \
                            "$SSH_USER@$APP_SERVER:/tmp/sammy-store.tar"

                        ssh -i "$SSH_KEY" "$SSH_USER@$APP_SERVER" "
                            docker load -i /tmp/sammy-store.tar &&
                            (docker rm -f sammy-store || true) &&
                            docker run -d --name sammy-store \
                            --restart unless-stopped \
                            -p 80:80 $IMAGE
                        "
                    '''
                }
            }
        }
    }

    post {
        always {
            sh 'rm -f sammy-store.tar'
        }
    }
}
