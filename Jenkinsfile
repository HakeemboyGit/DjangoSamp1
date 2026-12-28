pipeline {
    agent any

    environment {
        PROD_SERVER = '192.168.1.4'
        DEPLOY_USER = 'deploy'
        APP_DIR = 'opt/dJApp/DjangoSamp1'
    }

    stages {

        stage('Git Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/hakeemboy/USERNAMEDjangoSamp1.git'
            }
        }

        stage('Build') {
            steps {
                sh '''
                    echo "Building application..."
                    # Add your build commands here
                    # Example: npm install && npm run build
                '''
            }
        }

        stage('Deploy to Production') {
            steps {
                sshagent(credentials: ['prod-server-ssh']) {
                    sh '''
                        set -eu

                        tar czf app.tar.gz \
                            --exclude=.git \
                            .

                        scp app.tar.gz \
                            ${DEPLOY_USER}@${PROD_SERVER}:/tmp/app.tar.gz

                        ssh ${DEPLOY_USER}@${PROD_SERVER} \
                            "tar -xzf /tmp/app.tar.gz -C ${APP_DIR} && rm -f /tmp/app.tar.gz"
                    '''
                }
            }
        }

        stage('Restart Application') {
            steps {
                sshagent(credentials: ['prod-server-ssh']) {
                    sh '''
                        ssh ${DEPLOY_USER}@${PROD_SERVER} \
                            "sudo systemctl restart myapp"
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
