pipeline {
    agent any
    tools {
        maven 'Maven3'
    }
    stages {
        stage('checkout code') {
            steps {
                git branch: 'main', url: 'https://github.com/ProfAkymbo/jenkins-maven-tomcat.git'
            }
        }
        stage('package app') {
            steps {
                sh 'mvn package'
            }
        }
    }
}
