pipeline {
    agent {
        docker {
            image 'maven:3.9.2-amazoncorretto-17-debian-bookworm'
            args '-v /root/.m2:/root/.m2'
        }
    }
environment {
        MAVEN_OPTS = "-Dmaven.repo.local=/tmp/.m2/repository"
    }
    stages {
        stage('hello') {
            steps {
                echo "hello world 2!"
            }
        }
        stage('Build') {
            steps {
                sh 'mvn -B -DskipTests clean package'
            }
        }
        stage('Test') {
            steps {
                sh 'mvn test'
            }
            post {
                always {
                    junit 'target/surefire-reports/*.xml'
                }
            }
        }
        stage('checkstyle') {
            steps {
                sh 'mvn checkstyle:checkstyle'
                recordIssues(
                    tools: [checkStyle(pattern: '**/target/checkstyle-result.xml')]
                )
            }
        }
        stage('pmd') {
            steps {
                sh 'mvn pmd:pmd'
                sh 'mvn pmd:cpd'
                recordIssues(
                    tools: [pmdParser(pattern: '**/target/pmd.xml')]
                )
                recordIssues(
                    tools: [pmdParser(pattern: '**/target/site/cpd.xml')]
                )
            }
        }
        stage('spotbugs') {
            steps {
                sh 'mvn spotbugs:spotbugs'
                recordIssues(
                    tools: [spotBugs(pattern: '**/target/spotbugsXml.xml')]
                )
            }
        }
    }
    post {
        success {
            archiveArtifacts artifacts: 'target/*.jar'
        }
    }
}
