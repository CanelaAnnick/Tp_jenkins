pipeline {
    agent any
    stages {
        stage('Clone') {
            steps {
                git 'https://github.com/ton-compte/ton-projet.git'
            }
        }
        stage('Build') {
            steps {
                sh 'mvn clean compile'
            }
        }
        stage('Test') {
            steps {
                sh 'mvn test'
            }
        }
        stage('Package') {
            steps {
                sh 'mvn package'
            }
        }
        stage('Deploy') {
            steps {
                sh 'cp target/demo-app-1.0-SNAPSHOT.war /path/to/tomcat/webapps/'
            }
        }
    }
}
