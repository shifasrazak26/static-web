pipeline {
    agent any

    stages {

        stage('Clone') {
            steps {
                git 'https://github.com/shifasrazak26/your-repo-index.html.git'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Building and deploying website...'
            }
        }
    }
}
