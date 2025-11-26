pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/koreniakoanton/lab4-jenkins.git'
            }
        }

        stage('Build') {
            steps {
                bat '"C:\\Program Files\\Microsoft Visual Studio\\18\\Community\\MSBuild\\Current\\Bin\\amd64\\MSBuild.exe" test_repos.sln /t:Rebuild /p:Configuration=Debug;Platform=x64'
            }
        }

        stage('Test') {
            steps {
                bat 'x64\\Debug\\test_repos.exe --gtest_output=xml:x64\\Debug\\test_report.xml'
            }
        }
    }

    post {
        always {
            junit 'x64/Debug/test_report.xml'
            archiveArtifacts artifacts: 'x64/Debug/test_report.xml', fingerprint: true
        }
    }
}