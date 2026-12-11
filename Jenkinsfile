
pipeline {
    agent any

    environment {
        APP_NAME = 'secure-devsecops-go-app'
        IMAGE_TAG = "jenkins-${BUILD_NUMBER}"
        IMAGE_NAME = "${APP_NAME}:${IMAGE_TAG}"
        REPORT_DIR = 'security/reports'
    }

    options {
        timestamps()
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Go Tests') {
            steps {
                sh 'go test -v ./...'
            }
        }

        stage('Go Build and Vet') {
            steps {
                sh 'go vet ./...'
                sh 'go build -o /tmp/go-web-app .'
            }
        }

        stage('Semgrep SAST') {
            steps {
                sh '''
                    mkdir -p "$REPORT_DIR"
                    semgrep scan \
                      --config auto \
                      --json \
                      --output "$REPORT_DIR/semgrep-report.json" .
                '''
            }
        }

        stage('Dependency-Check') {
            steps {
                sh '''
                   dependency-check \
                     --project "Secure-DevSecOps-Go-App" \
                     --scan . \
                     --data /var/lib/jenkins/.dependency-check-data \
                     --noupdate \
                     --format HTML \
                     --format JSON \
                     --out "$REPORT_DIR/dependency-check"
                '''
            }
        }

        stage('Go Vulnerability Scan') {
            steps {
                sh '''
                    bash -o pipefail -c "govulncheck ./... 2>&1 | tee '$REPORT_DIR/govulncheck-report.txt'"
                '''
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t "$IMAGE_NAME" .'
            }
        }

        stage('Trivy Image Scan') {
            steps {
                sh '''
                    trivy image \
                      --severity HIGH,CRITICAL \
                      --exit-code 1 \
                      --format json \
                      --output "$REPORT_DIR/trivy-report.json" \
                      "$IMAGE_NAME"
                '''
            }
        }
    }

    post {
        always {
            archiveArtifacts(
                artifacts: 'security/reports/**/*',
                allowEmptyArchive: true,
                fingerprint: true
            )
        }

        success {
            echo 'Secure DevSecOps pipeline completed successfully.'
        }

        failure {
            echo 'Pipeline failed. Review the stage logs and security reports.'
        }

        cleanup {
            sh 'docker image rm -f "$IMAGE_NAME" || true'
        }
    }
}
