
pipeline {
    agent any

    environment {
        PROD_SERVER = '192.168.1.4'
        DEPLOY_USER = 'deploy'
        APP_DIR     = '/opt/dJApp/DjangoSamp1'
    }

    stages {

        stage('Git Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/HakeemboyGit/DjangoSamp1.git'
            }
        }

        stage('Build') {
            steps {
                sh '''
                    echo "Building application..."
                    # Add your build commands here
                '''
            }
        }

        stage('Deploy to Production') {
            steps {
                withCredentials([sshUserPrivateKey(credentialsId: 'prod-server-ssh', keyFileVariable: 'SSH_KEY')]) {
                    sh '''
                        set -eu

                        tar czf /tmp/app.tar.gz \
                            --exclude=.git \
                            .

                        scp -i "$SSH_KEY" -o StrictHostKeyChecking=no /tmp/app.tar.gz \
                            ${DEPLOY_USER}@${PROD_SERVER}:/tmp/app.tar.gz

                        rm -f /tmp/app.tar.gz

                        ssh -i "$SSH_KEY" -o StrictHostKeyChecking=no ${DEPLOY_USER}@${PROD_SERVER} \
                            "mkdir -p ${APP_DIR} && tar -xzf /tmp/app.tar.gz -C ${APP_DIR} && rm -f /tmp/app.tar.gz
                            cd ${APP_DIR}
                            if [ ! -d venv ]; then
                                python3 -m venv venv
                            fi
                            ./venv/bin/pip install --upgrade pip
                            ./venv/bin/pip install -r requirements.txt
                            "
                    '''
                }
            }
        }

        stage('Restart Application') {
            steps {
                withCredentials([sshUserPrivateKey(credentialsId: 'prod-server-ssh', keyFileVariable: 'SSH_KEY')]) {
                    sh '''
                        ssh -i "$SSH_KEY" -o StrictHostKeyChecking=no ${DEPLOY_USER}@${PROD_SERVER} \
                            "sudo systemctl restart DjangoSamp1"
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Production deployment successful!'
        }

        failure {
            echo 'Production deployment failed!'
        }
    }
}