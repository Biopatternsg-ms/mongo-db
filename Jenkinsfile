pipeline {
    agent any

    environment {
        NETWORK_NAME = 'general-network'
    }

    stages {
        stage('Prepare Network') {
            steps {
                echo "Verifying network ${NETWORK_NAME}"
                sh "docker network inspect ${NETWORK_NAME} >/dev/null 2>&1 || docker network create ${NETWORK_NAME}"
            }
        }

        stage('Run MongoDB Service') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: '06a41492-8765-49c4-91f6-b759260140f0',
                        usernameVariable: 'MONGO_USER',
                        passwordVariable: 'MONGO_PASSWORD'
                    )
                ]) {
                    echo 'Validating docker compose configuration'
                    sh 'docker compose config -q'
                    echo 'Starting the MongoDB container and waiting for healthy status'
                    sh 'docker compose up -d --wait --wait-timeout 60'
                }
            }
        }
    }

    post {
        failure {
            echo 'MongoDB deployment failed — recent container logs:'
            sh 'docker compose logs --tail=50 || true'
        }
    }
}
