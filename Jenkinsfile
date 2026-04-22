pipeline {
    agent any
    stages {
        stage('Info') {
            steps {
                echo "Branch: ${env.BRANCH_NAME}"
            }
        }
        stage('Build') {
            steps {
                echo "Build en cours..."
            }
        }
        stage('Deploy Prod') {
            when {
                branch 'main'
            }
            steps {
                echo "Deploiement en PRODUCTION !"
            }
        }
    }
}
