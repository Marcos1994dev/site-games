pipeline {
    agent any

    environment {
        // Substitua pelo ID das credenciais SSH que você configurou no Jenkins
        SSH_CREDENTIALS_ID = 'ssh-deploy-key'
        DEPLOY_SERVER = 'usuario@ip-ou-host-da-sua-maquina'
        DEPLOY_PATH = '/caminho/do/deploy'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'git@github.com:SEU_USUARIO/create-web-server.git',
                    credentialsId: SSH_CREDENTIALS_ID
            }
        }

        stage('Build') {
            steps {
                sh '''
                    echo "Rodando build..."
                    npm install
                    npm run build
                '''
            }
        }

        stage('Deploy') {
            steps {
                sshagent(credentials: [SSH_CREDENTIALS_ID]) {
                    sh '''
                        echo "Copiando arquivos para o servidor..."
                        rsync -avz --delete ./dist/ ${DEPLOY_SERVER}:${DEPLOY_PATH}
                        echo "Deploy concluído!"
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Pipeline finalizada com sucesso 🚀'
        }
        failure {
            echo 'Falhou ❌'
        }
    }
}
