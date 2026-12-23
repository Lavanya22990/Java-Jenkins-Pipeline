
pipeline {

    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Getting code from GitHub'
                checkout scm
            }
        }

        stage('Compile') {
            steps {
                echo 'Compiling Java program'
                sh 'javac HelloWorld.java'
            }
        }

        stage('Build') {
            steps {
                echo 'Running Java application'
                sh 'java HelloWorld'
            }
        }

    }
}
