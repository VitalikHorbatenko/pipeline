pipeline {
    agent any

    stages {
        stage('Workspace info') {
            steps {
                echo "WORKSPACE env var = ${env.WORKSPACE}"
                sh '''
                    echo "pwd:"
                    pwd
                    echo "ls:"
                    ls -la
                '''
            }
        }
    }
}
