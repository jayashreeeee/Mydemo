pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                git 'https://github.com/jayashreeeee/Mydemo.git'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn test'
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                cp target/*.war /opt/homebrew/opt/tomcat/libexec/webapps/
                '''
            }
        }
    }
}
