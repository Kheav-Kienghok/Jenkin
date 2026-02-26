pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Cloning Repository...'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Building Project...'
                echo 'Add some change to the build'
            }
        }

        stage('Test') {
            steps {
                echo 'Running Tests...'
            }
        }
    }
}
