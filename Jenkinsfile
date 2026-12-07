pipeline {
    agent any

    stages {

        stage('Clone Code') {
            steps {
                git branch: 'main', url: 'https://github.com/balajeypumo-ctrl/JenkinsGitBa-.git'
            }
        }

        stage('Run Code') {
            steps {
                bat '"C:\\Users\\PumoAWS\\Desktop\\Jenkins\\Bala.py'
            }
        }

    }
}
