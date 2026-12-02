pipeline {
    agent any

    options {
        skipDefaultCheckout()
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Ver contenido') {
            steps {
                bat 'dir'
            }
        }

        stage('Validacion') {
            steps {
                bat 'if not exist README.md exit /b 1'
                echo 'Validacion correcta'
            }
        }

        stage('Artefactos') {
            steps {
                archiveArtifacts artifacts: 'README.md',
                                 fingerprint: true
            }
        }
    }

    post {
        success {
            echo 'Pipeline ejecutado correctamente'
        }
        failure {
            echo 'Error durante la ejecucion del pipeline'
        }
    }
}
