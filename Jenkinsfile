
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
                      --exclude "$REPORT_DIR/**" \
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

        stage('Update GitOps Manifest') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'github-gitops-push',
                        usernameVariable: 'GIT_USERNAME',
                        passwordVariable: 'GIT_PASSWORD'
                    )
                ]) {
                    sh '''#!/usr/bin/env bash
                        set -euo pipefail
                        set +x

                        echo "Updating GitOps deployment image..."

                        ASKPASS_FILE="$(mktemp)"

                        cleanup_git() {
                            rm -f "$ASKPASS_FILE"
                            unset GIT_USERNAME GIT_PASSWORD
                        }
                        trap cleanup_git EXIT

                        cat > "$ASKPASS_FILE" <<'ASKPASS'
#!/bin/sh
case "$1" in
    *Username*) printf '%s\\n' "$GIT_USERNAME" ;;
    *Password*) printf '%s\\n' "$GIT_PASSWORD" ;;
    *) exit 1 ;;
esac
ASKPASS

                        chmod 700 "$ASKPASS_FILE"
                        export GIT_ASKPASS="$ASKPASS_FILE"
                        export GIT_TERMINAL_PROMPT=0

                        git config user.name "Jenkins CI"
                        git config user.email "jenkins@localhost"

                        python3 - "$ECR_URI" "$IMAGE_TAG" <<'PY'
import re
import sys
from pathlib import Path

ecr_uri, image_tag = sys.argv[1:3]
manifest = Path("gitops/k8s/deployment.yaml")
content = manifest.read_text()

pattern = re.compile(
    r"(?m)^(\\s*image:\\s*)"
    + re.escape(ecr_uri)
    + r":[^\\s#]+(\\s*(?:#.*)?)$"
)

updated, count = pattern.subn(
    lambda match: f"{match.group(1)}{ecr_uri}:{image_tag}{match.group(2)}",
    content
)

if count != 1:
    raise SystemExit(
        f"Expected exactly one application image entry; found {count}. "
        "Manifest was not updated."
    )

manifest.write_text(updated)
print(f"Updated deployment image to {ecr_uri}:{image_tag}")
PY

                        echo "Checking manifest changes..."
                        git diff --check
                        git diff -- gitops/k8s/deployment.yaml

                        git add gitops/k8s/deployment.yaml

                        if git diff --cached --quiet; then
                            echo "No GitOps manifest changes to commit."
                            exit 0
                        fi

                        git commit -m "Update secure app image to ${IMAGE_TAG}"

                        echo "Pushing GitOps change to GitHub..."
                        git push \
                          https://github.com/gansan132/go-web-app.git \
                          HEAD:main

                        echo "GitOps manifest update completed."
                    '''
                }
            }
        }

    }
    post {
        always {
            archiveArtifacts(
                artifacts: 'security/reports/**',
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
