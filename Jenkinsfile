pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Descargando código del repositorio...'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Simulando build del proyecto...'
                bat 'python --version'
                bat 'dir'
            }
        }

        stage('Test') {
            steps {
                echo 'Ejecutando pruebas...'
                bat 'python -m pytest -v'
            }
        }

        stage('Deploy Simulation') {
            steps {
                echo 'Simulando despliegue...'
                bat 'echo Despliegue simulado completado correctamente'
            }
        }
    }

    post {
        success {
            echo 'Pipeline ejecutado correctamente.'
        }
        failure {
            echo 'Pipeline falló.'
        }
    }
}