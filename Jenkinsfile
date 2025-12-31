pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git 'https://github.com/your-username/java-cicd-demo.git'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t java-cicd-demo:1.0 .'
            }
        }

        stage('Run Container') {
            steps {
                sh 'docker run -d java-cicd-demo:1.0'
            }
        }
    }
}