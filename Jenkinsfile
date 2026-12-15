pipeline {
    agent none

    environment {
        IMAGE_NAME = "local-node24-app"
        IMAGE_TAG  = "${env.BUILD_NUMBER}"
        FULL_IMAGE = "${IMAGE_NAME}:${IMAGE_TAG}"
        // DIND_ARGS  = "--network jenkins-net -e DOCKER_HOST=tcp://docker:2376 -e DOCKER_CERT_PATH=/certs/client -e DOCKER_TLS_VERIFY=1 -v dind-certs:/certs/client:ro"
    }

    stages {
        // stage('Audit Nodejs 24 Dependencies') {
        //     agent {
        //         docker {
        //             image 'node:24-alpine'
        //         }
        //     }
        //     steps {
        //         dir("${WORKSPACE}/solution") {
        //             sh 'node -v'
        //             sh 'npm audit --audit-level=high --json > npm-audit-report.json'
        //         }
        //     }
        //     post {
        //         always {
        //             // Path is relative to the workspace root
        //             archiveArtifacts artifacts: 'solution/npm-audit-report.json', allowEmptyArchive: true
        //         }
        //     }
        // }

        // stage('Scan Lockfiles') {
        //     agent {
        //         docker {
        //             image 'aquasec/trivy:latest'
        //             args '--entrypoint=""'
        //         }
        //     }
        //     environment {
        //         HOME = '/tmp'
        //         TRIVY_CACHE_DIR = '/tmp/trivy-cache'
        //     }
        //     steps {
        //         dir("${WORKSPACE}/solution") {
        //             sh 'trivy fs --scanners vuln --severity HIGH,CRITICAL --format json -o node-deps-report.json .'
        //             sh 'trivy config --severity HIGH,CRITICAL --exit-code 0 .'
        //         }
        //     }
        //     post {
        //         always {
        //             archiveArtifacts artifacts: 'solution/node-deps-report.json', allowEmptyArchive: true
        //         }
        //     }
        // }

        stage('Build Docker Image') {
            agent any
            
            steps {
                dir("${WORKSPACE}/solution") {
                    sh 'docker build -t ${FULL_IMAGE} .'
                }
            }
        }
    }
}