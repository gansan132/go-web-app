
pipeline {
    agent any

    environment {
        APP_NAME = 'secure-devsecops-go-app'
        IMAGE_TAG = "jenkins-${BUILD_NUMBER}"
        IMAGE_NAME = "${APP_NAME}:${IMAGE_TAG}"
        REPORT_DIR = 'security/reports'

        AWS_REGION = 'ap-south-2'
        ECR_REPOSITORY = 'secure-devsecops-go-app'
        ECR_PUSH_ROLE_ARN = 'arn:aws:iam::829786863239:role/SecureDevSecOps-ECR-Push-Role'
        ECR_REGISTRY = '829786863239.dkr.ecr.ap-south-2.amazonaws.com'
        ECR_URI = '829786863239.dkr.ecr.ap-south-2.amazonaws.com/secure-devsecops-go-app'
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
        stage('Push Image to AWS ECR') {
            steps {
                sh '''#!/usr/bin/env bash
                    set -euo pipefail
                    set +x

                    cleanup_ecr() {
                        docker logout "$ECR_REGISTRY" >/dev/null 2>&1 || true
                        unset AWS_ACCESS_KEY_ID
                        unset AWS_SECRET_ACCESS_KEY
                        unset AWS_SESSION_TOKEN
                    }
                    trap cleanup_ecr EXIT

                    echo "Assuming restricted ECR publishing role..."

                    ROLE_JSON="$(aws sts assume-role \
                      --role-arn "$ECR_PUSH_ROLE_ARN" \
                      --role-session-name "jenkins-${BUILD_NUMBER}" \
                      --region "$AWS_REGION" \
                      --output json)"

                    export AWS_ACCESS_KEY_ID="$(printf '%s' "$ROLE_JSON" | python3 -c 'import json,sys; print(json.load(sys.stdin)["Credentials"]["AccessKeyId"])')"
                    export AWS_SECRET_ACCESS_KEY="$(printf '%s' "$ROLE_JSON" | python3 -c 'import json,sys; print(json.load(sys.stdin)["Credentials"]["SecretAccessKey"])')"
                    export AWS_SESSION_TOKEN="$(printf '%s' "$ROLE_JSON" | python3 -c 'import json,sys; print(json.load(sys.stdin)["Credentials"]["SessionToken"])')"

                    unset ROLE_JSON

                    echo "Authenticating Docker with ECR..."

                    aws ecr get-login-password \
                      --region "$AWS_REGION" \
                    | docker login \
                      --username AWS \
                      --password-stdin "$ECR_REGISTRY"

                    echo "Tagging security-scanned image..."

                    docker tag "$IMAGE_NAME" "$ECR_URI:$IMAGE_TAG"

                    echo "Pushing image to ECR..."

                    docker push "$ECR_URI:$IMAGE_TAG"

                    echo "Verifying image in ECR..."

                    aws ecr describe-images \
                      --repository-name "$ECR_REPOSITORY" \
                      --image-ids imageTag="$IMAGE_TAG" \
                      --region "$AWS_REGION" \
                      --query 'imageDetails[0].{Tag:imageTags[0],Digest:imageDigest,Size:imageSizeInBytes}' \
                      --output table

                    echo "ECR image publishing completed."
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
            sh '''
                docker image rm -f "$IMAGE_NAME" || true
                docker image rm -f "$ECR_URI:$IMAGE_TAG" || true
            '''
        }
    }
}
