pipeline {
    agent any

    tools {
        maven 'Maven'
        jdk 'JDK17'
    }

    environment {
        SONAR_HOST_URL = 'http://localhost:9000'
        SONAR_TOKEN = 'sqp_e7cac587854dca21b601d61dd8fb9d86462feab3'
    }

    stages {

        stage('Checkout Code') {
            steps {
                git branch: 'main', url:'https://github.com/Ambigaa/calculator-demo.git'
            }
        }

        stage('Build') {
            steps {
                bat 'mvn clean package'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                bat "mvn sonar:sonar -Dsonar.projectKey=calculator-demo -Dsonar.host.url=%SONAR_HOST_URL% -Dsonar.login=%SONAR_TOKEN%"
            }
        }

        stage('Deploy to Tomcat') {
    steps {
        bat 'copy target\\calculator-demo-1.0.war "D:\\devops\\apache-tomcat-10.1.54\\webapps\\" '
    }
}
    }
}
