pipeline {
    agent any
    
    tools {
        terraform 'terraform'
    }

    stages {
        stage('Terraform Version') {
            steps {
                sh 'terraform version'
            }
        }
        stage('Terraform Init') {
            steps {
                sh 'terraform init'
            }
        }
    }
}
