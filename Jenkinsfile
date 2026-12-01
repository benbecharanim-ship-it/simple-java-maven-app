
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

        stage('Build') {
            steps {
                sh 'mvn -B -DskipTests clean package'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn -B test'
            }
        }

        stage('Execution') {
            steps {
                sh 'java -jar target/my-app-1.0-SNAPSHOT.jar'
            }
        }

        stage('Image') {
            steps {
                sh 'docker build -t ranimbecha/bibliotheque:${BUILD_NUMBER} .'
            }
        }

        stage('Push') {
            steps {
                withCredentials([string(credentialsId: 'docker_hub_pwd', variable: 'DOCKERHUB_TOKEN')]) {
                    sh '''
                        echo "$DOCKERHUB_TOKEN" | docker login -u ranimbecha --password-stdin
                        docker push ranimbecha/bibliotheque:${BUILD_NUMBER}
                        docker logout
                    '''
                }
            }
        }
    }
}

