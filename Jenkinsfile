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
        stage('Tests') {
            when {
                branch 'feature/test'
            }
            steps {
                echo "Execution des tests sur feature/test !"
            }
        }
    }
}
