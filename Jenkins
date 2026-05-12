pipeline {
    agent any

    stages {

        stage('Clone') {
            steps {
                git 'https://github.com/venishar678/selenium-pipeline.git'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean install'
            }
        }

    }
}
