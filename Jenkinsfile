pipeline {
    agent any

    tools {
        jdk 'JDK-21'
        maven 'Maven-3.9.9'
    }

    stages {
        stage('Outils') {
            steps {
                sh 'java -version'
                sh 'mvn -v'
            }
        }
    }
}pipeline {
    agent any

    stages {
        stage('Outils') {
            steps {
                sh 'java -version'
                sh 'mvn -v'
            }
        }
    }
}
