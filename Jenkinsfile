pipeline {
    agent any

    stages {

        stage('Clone Code') {
            steps {
                git branch: 'main', url: ''
            }
        }

        stage('Run Code') {
            steps {
                bat '"C:\Users\PumoAWS\Desktop\Jenkins\index'
            }
        }

    }
}
