
pipeline {
    agent any

    stages {

        stage('Welcome') {
            steps {
                echo 'Welcome to Jenkins Pipeline'
                echo 'Starting Build Process'
            }
        }

        stage('Check System') {
            steps {
                bat 'echo Checking Windows System'
                bat 'hostname'
                bat 'whoami'
                bat 'date /t'
                bat 'time /t'
            }
        }

        stage('Directory Information') {
            steps {
                bat 'echo Current Directory'
                bat 'cd'
                bat 'echo Directory Contents'
                bat 'dir'
            }
        }

        stage('File Operations') {
            steps {
                bat 'echo Creating a File'
                bat 'echo Hello Jenkins > sample.txt'
                bat 'echo Displaying File Content'
                bat 'type sample.txt'
            }
        }

        stage('Build Complete') {
            steps {
                echo 'Build Completed Successfully'
                bat 'echo Jenkins Pipeline Execution Completed'
            }
        }
    }

    post {
        success {
            echo 'Pipeline Status: SUCCESS'
        }

        failure {
            echo 'Pipeline Status: FAILED'
        }

        always {
            echo 'Thank You!'
        }
    }
}
