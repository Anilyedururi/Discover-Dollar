pipeline {
    agent any

    environment {
        Frontapp = "anil1129/frontend"
        Backapp  = "anil1129/backend"
        VM_HOST  = "172.31.14.177"
    }

    stages {

        stage("Git Checkout") {
            steps {
                git branch: 'main',
                    credentialsId: 'Github',
                    url: 'https://github.com/Anilyedururi/Discover-Dollar.git'
            }
        }

        stage("Docker Login") {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'docker-hub',
                    passwordVariable: 'DOCKER_PASS',
                    usernameVariable: 'DOCKER_USER'
                )]) {
                    sh '''
                        echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin
                    '''
                }
            }
        }

        stage("Build & Push Frontend") {
            steps {
                sh '''
                    docker build -t $Frontapp:${BUILD_NUMBER} ./frontend
                    docker push $Frontapp:${BUILD_NUMBER}
                '''
            }
        }

        stage("Build & Push Backend") {
            steps {
                sh '''
                    docker build -t $Backapp:${BUILD_NUMBER} ./backend
                    docker push $Backapp:${BUILD_NUMBER}
                '''
            }
        }

        stage("Deploy to VM") {
            steps {
                withCredentials([
                    sshUserPrivateKey(
                        credentialsId: 'vm-ssh-key',
                        keyFileVariable: 'SSH_KEY',
                        usernameVariable: 'SSH_USER'
                    ),
                    usernamePassword(
                        credentialsId: 'docker-hub',
                        passwordVariable: 'DOCKER_PASS',
                        usernameVariable: 'DOCKER_USER'
                    )
                ]) {
                    sh '''
                        ssh -o StrictHostKeyChecking=no -i $SSH_KEY $SSH_USER@$VM_HOST "
                            echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin &&
                            cd Discover-Dollar
                            docker pull $Frontapp:${BUILD_NUMBER} &&
                            docker pull $Backapp:${BUILD_NUMBER} &&
                            docker compose up -d
                        "
                    '''
                }
            }
        }

    }
}
