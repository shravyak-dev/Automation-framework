
pipeline {
    agent any

    stages {
        stage('Initialize') {
            steps {
                echo 'Customer Order Automation Started'
            }
        }

        stage('Device Selection') {
            steps {
                echo 'Phone Model: iPhone 16'
                echo 'Storage: 256 GB'
                echo 'Color: Black'
            }
        }

        stage('Plan Selection') {
            steps {
                echo 'Plan Type: Monthly'
                echo 'Plan Price: $35'
            }
        }

        stage('Validation') {
            steps {
                echo 'Customer requirements validated'
            }
        }
    }

    post {
        success {
            echo 'Pipeline executed successfully'
        }

        failure {
            echo 'Pipeline execution failed'
        }
    }
}
