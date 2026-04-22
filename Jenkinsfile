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
        stage('Deploy Staging') {
            when {
                branch 'develop'
            }
            steps {
                echo "Deploiement en STAGING !"
            }
        }
    }
}
