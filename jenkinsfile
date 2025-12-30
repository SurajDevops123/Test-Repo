pipeline {
    agent any
    stages {
         stage('Clean Workspace') {
            steps { deleteDir() }
        }
        stage ('fetching the code') {
            steps { git branch: 'main', url: 'https://github.com/SurajDevops123/Test-Repo.git'}
            }
        stage ('install webserver') {
                steps {sh 'sudo apt install apache2 -y'}
            }
        stage ('deploy the code') {
                steps { sh 'sudo cp * /var/www/html/'}
            }
    }
}
