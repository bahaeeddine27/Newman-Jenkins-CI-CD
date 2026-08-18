pipeline {
    agent {
        docker {
            image 'postman/newman:latest'
            args '-u root --entrypoint='
        }
    }

    stages {
        stage ('Lancement des tests') {
            steps {
                sh 'newman run collection.json'
            }
        }
    }
}