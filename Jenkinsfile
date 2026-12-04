pipeline {

    agent any

    environment {
        DOCKER_USER = 'penhass9'
        IMAGE_NAME = 'hello-world'
    }

    stages {

        stage('Git Clone') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/penhass9/Final_Project.git'
            }
        }

        stage('Prepare Image Tag') {
            steps {
                script {
                    env.IMAGE_TAG = "v${env.BUILD_NUMBER}"
                    env.DOCKER_IMAGE = "${env.DOCKER_USER}/${env.IMAGE_NAME}:${env.IMAGE_TAG}"

                    echo "Building image: ${env.DOCKER_IMAGE}"
                }
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                    docker build -t ${DOCKER_IMAGE} .
                '''
            }
        }

        stage('Trivy Scan') {
            steps {
                sh '''
                    trivy image \
                    --ignore-unfixed \
                    --severity HIGH,CRITICAL \
                    --exit-code 1 \
                    ${DOCKER_IMAGE}
                '''
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKER_USERNAME',
                        passwordVariable: 'DOCKER_PASSWORD'
                    )
                ]) {
                    sh '''
                        echo "$DOCKER_PASSWORD" | \
                        docker login \
                        -u "$DOCKER_USERNAME" \
                        --password-stdin

                        docker push ${DOCKER_IMAGE}

                        docker logout
                    '''
                }
            }
        }

        stage('GitOps Update') {
            steps {
                sh '''
                    sed -i "s|penhass9/hello-world:.*|${DOCKER_IMAGE}|" \
                    k8s/deployment.yaml

                    git config user.name "Jenkins"
                    git config user.email "jenkins@example.com"

                    git add k8s/deployment.yaml

                    if ! git diff --cached --quiet; then
                        git commit -m "Update image to ${DOCKER_IMAGE}"
                    else
                        echo "No GitOps changes to commit"
                    fi
                '''
            }
        }

        stage('Git Push') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'github-credentials',
                        usernameVariable: 'GITHUB_USERNAME',
                        passwordVariable: 'GITHUB_TOKEN'
                    )
                ]) {
                    sh '''
                        set +x

                        if ! git diff --cached --quiet; then
                            echo "Unexpected staged changes"
                            exit 1
                        fi

                        if git log -1 --pretty=%s | grep -q "^Update image to"; then
                            git -c http.extraheader="AUTHORIZATION: basic $(printf '%s' "$GITHUB_USERNAME:$GITHUB_TOKEN" | base64 -w0)" \
                            push origin HEAD:main
                        else
                            echo "No new GitOps commit to push"
                        fi
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed!'
        }

        always {
            echo 'Pipeline execution finished.'
        }
    }
}
