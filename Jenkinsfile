pipeline {
    agent any

    stages {
        stage('1. Build em Container Isolado') {
            steps {
                echo 'Subindo container Docker para compilacao...'
                bat 'docker compose run --rm builder'
            }
        }

        stage('2. Testes em Container Isolado') {
            steps {
                echo 'Subindo container Docker isolado para execucao dos testes...'
                bat 'docker compose run --rm tester'
            }
        }
    }

    post {
        always {
            junit allowEmptyResults: true, testResults: 'test-results.xml'
        }
    }
}
