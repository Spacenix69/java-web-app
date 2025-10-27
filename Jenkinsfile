pipeline {
    agent any
    
    tools {
        maven 'Maven'
        jdk 'JDK11'
    }
    
    stages {
        stage('Checkout') {
            steps {
                checkout scm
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
        
        stage('Deploy to Tomcat') {
            steps {
                script {
                    def tomcatWeb = '/usr/local/tomcat/webapps'
                    def warFile = 'target/java-web-app.war'
                    
                    sh "docker cp ${warFile} tomcat:${tomcatWeb}/java-web-app.war"
                    sh "docker restart tomcat"
                }
            }
        }
    }
    
    post {
        always {
            junit '**/target/surefire-reports/*.xml'
        }
    }
}