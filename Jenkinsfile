pipeline {
    agent any

    stages {
        stage('Clone') {
            steps {
                git 'https://github.com/preethamkumarthumu/poject-8-eks.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t my-app .'
            }
        }
    }
}
