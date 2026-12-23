
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Downloading the resources from GitHub'
                checkout scm
            }
        }

        stage('Check Java') {
            steps {
                bat 'java --version'
                bat 'javac --version'
            }
        }

        stage('Compile Java Code') {
            steps {
                echo 'Compiling Java Hello App'
                bat 'javac Hello.java'
            }
        }

        stage('Run Java Code') {
            steps {
                echo 'Executing Java Hello App'
                bat 'java Hello'
            }
        }
    }
}
