
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Downloading resources from GitHub'
                checkout scm
            }
        }

        stage('Check Java') {
            steps {
                echo 'Checking Java version'
                bat 'java --version'
                bat 'javac --version'
            }
        }

        stage('Compile Java Code') {
            steps {
                echo 'Compiling Java Hello App'
                bat 'javac HelloWorld.java'
            }
        }

        stage('Run Java Code') {
            steps {
                echo 'Executing Java Hello App'
                bat 'java HelloWorld'
            }
        }
    }
}
