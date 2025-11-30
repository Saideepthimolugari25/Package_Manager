pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out source code...'
                git branch: 'main', url: 'https://github.com/Saideepthimolugari25/Package_Manager.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                echo 'Installing Maven dependencies...'
                bat 'mvn clean install'
            }
        }

        stage('Build') {
            steps {
                echo 'Building the project...'
                bat 'mvn package'
            }
        }

        stage('Test') {
            steps {
                echo 'Running unit tests...'
                bat 'mvn test'
            }
        }

        stage('Archive Artifact') {
            steps {
                echo 'Archiving JAR file...'
                archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
            }
        }
    }

    post {
        success {
            echo '✅ Build completed successfully!'
        }
        failure {
            echo '❌ Build failed. Check Jenkins logs.'
        }
    }
}
