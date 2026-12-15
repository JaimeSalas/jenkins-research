pipeline {
    agent none

    stages {
        stage('Audit Nodejs 24 Dependencies') {
            agent {
                docker {
                    image 'node:24-alpine'
                }
            }
            steps {
                dir("${WORKSPACE}/solution") {
                    sh 'node -v'
                    sh 'npm audit --audit-level=high --json > npm-audit-report.json'
                }
            }
            post {
                always {
                    // Path is relative to the workspace root
                    archiveArtifacts artifacts: 'solution/npm-audit-report.json', allowEmptyArchive: true
                }
            }
        }
    }
}