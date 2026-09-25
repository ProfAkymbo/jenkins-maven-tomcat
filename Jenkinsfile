pipeline {
    agent any

    tools {
        maven 'Maven3'
    }

    stages {
        stage('compile code') {
            steps {
                sh 'mvn compile'
            }
        }
    }
        
        stage('package app') {
            steps {
                sh 'mvn package'
            }
        }

    }
}
