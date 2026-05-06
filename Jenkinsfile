pipeline {
    agent any

    stages {

        stage('Clone') {
            steps {
                git 'https://github.com/shifasrazak26/static-web.git'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying static website...'
            }
        }
    }
}
