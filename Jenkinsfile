pipeline {

    agent any

    /*******************************
     PARAMETERS
    ********************************/

    parameters {

        choice(
            name: 'ENVIRONMENT',
            choices: ['dev','qa','prod'],
            description: 'Deployment Environment'
        )

        booleanParam(
            name: 'RUN_TESTS',
            defaultValue: true,
            description: 'Run Unit Tests'
        )

    }

    /*******************************
     ENVIRONMENT VARIABLES
    ********************************/

    environment {

        APP_NAME="three-tier-app"

        AWS_REGION="ap-south-1"

        AWS_ACCOUNT_ID="123456789012"

        FRONTEND_IMAGE="${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/frontend"

        BACKEND_IMAGE="${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/backend"

        IMAGE_TAG="${BUILD_NUMBER}"

        GITOPS_REPO="https://github.com/username/three-tier-gitops.git"

    }

    /*******************************
     TOOLS
    ********************************/

    tools {

        jdk 'jdk17'

        nodejs 'node18'

    }

    /*******************************
     STAGES
    ********************************/

    stages {

        /***************************
         CHECKOUT
        ****************************/

        stage('Checkout Source') {

            steps {

                git branch: 'main',
                    credentialsId: 'github-token',
                    url: 'https://github.com/pkkumar1234/3tier_app.git'

            }

        }

        /***************************
         VERIFY
        ****************************/

        stage('Verify Repository') {

            steps {

                sh '''
                pwd
                ls -lrt
                '''

            }

        }

        /***************************
         FRONTEND INSTALL
        ****************************/

        stage('Frontend Install') {

            steps {

                dir('frontend') {

                    sh '''

                    npm install

                    '''

                }

            }

        }

        /***************************
         BACKEND INSTALL
        ****************************/

        stage('Backend Install') {

            steps {

                dir('backend') {

                    sh '''

                    npm install

                    '''

                }

            }

        }

        /***************************
         BUILD APPLICATION
        ****************************/

        stage('Build Application') {

            parallel {

                stage('Frontend Build') {

                    steps {

                        dir('frontend') {

                            sh '''

                            npm run build

                            '''

                        }

                    }

                }

                stage('Backend Build') {

                    steps {

                        dir('backend') {

                            sh '''

                            npm run build || true

                            '''

                        }

                    }

                }

            }

        }

        /***************************
         UNIT TEST
        ****************************/

        stage('Unit Test') {

            when {

                expression {

                    params.RUN_TESTS

                }

            }

            parallel {

                stage('Frontend Test') {

                    steps {

                        dir('frontend') {

                            sh '''

                            npm test -- --watchAll=false || true

                            '''

                        }

                    }

                }

                stage('Backend Test') {

                    steps {

                        dir('backend') {

                            sh '''

                            npm test || true

                            '''

                        }

                    }

                }

            }

        }

        /***************************
         SONARQUBE
        ****************************/

        stage('SonarQube Scan') {

            steps {

                withSonarQubeEnv('SonarQube') {

                    sh '''

                    sonar-scanner \
                    -Dsonar.projectKey=three-tier \
                    -Dsonar.sources=. \
                    -Dsonar.sourceEncoding=UTF-8

                    '''

                }

            }

        }

        /***************************
         QUALITY GATE
        ****************************/

        stage('Quality Gate') {

            steps {

                timeout(time:10,unit:'MINUTES') {

                    waitForQualityGate abortPipeline: true

                }

            }

        }

        /***************************
         TRIVY FILE SYSTEM SCAN
        ****************************/

        stage('Trivy FS Scan') {

            steps {

                sh '''

                trivy fs . \
                --severity HIGH,CRITICAL \
                --exit-code 1

                '''

            }

        }

                /***************************
         DOCKER BUILD
        ****************************/

        stage('Docker Build') {

            parallel {

                stage('Build Frontend Image') {

                    steps {

                        dir('frontend') {

                            script {

                                docker.build(
                                    "${FRONTEND_IMAGE}:${IMAGE_TAG}"
                                )

                            }

                        }

                    }

                }

                stage('Build Backend Image') {

                    steps {

                        dir('backend') {

                            script {

                                docker.build(
                                    "${BACKEND_IMAGE}:${IMAGE_TAG}"
                                )

                            }

                        }

                    }

                }

            }

        }

        /***************************
         TRIVY IMAGE SCAN
        ****************************/

        stage('Trivy Image Scan') {

            parallel {

                stage('Frontend Scan') {

                    steps {

                        sh """

                        trivy image \
                        --severity HIGH,CRITICAL \
                        --exit-code 1 \
                        ${FRONTEND_IMAGE}:${IMAGE_TAG}

                        """

                    }

                }

                stage('Backend Scan') {

                    steps {

                        sh """

                        trivy image \
                        --severity HIGH,CRITICAL \
                        --exit-code 1 \
                        ${BACKEND_IMAGE}:${IMAGE_TAG}

                        """

                    }

                }

            }

        }

        /***************************
         LOGIN AWS ECR
        ****************************/

        stage('Login AWS ECR') {

            steps {

                withCredentials([
                    [
                        $class: 'AmazonWebServicesCredentialsBinding',
                        credentialsId: 'aws-prod'
                    ]
                ]) {

                    sh """

                    aws ecr get-login-password \
                    --region ${AWS_REGION} | \
                    docker login \
                    --username AWS \
                    --password-stdin \
                    ${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com

                    """

                }

            }

        }

        /***************************
         PUSH IMAGES
        ****************************/

        stage('Push Docker Images') {

            parallel {

                stage('Push Frontend') {

                    steps {

                        sh """

                        docker push \
                        ${FRONTEND_IMAGE}:${IMAGE_TAG}

                        """

                    }

                }

                stage('Push Backend') {

                    steps {

                        sh """

                        docker push \
                        ${BACKEND_IMAGE}:${IMAGE_TAG}

                        """

                    }

                }

            }

        }

        /***************************
         CLONE GITOPS REPOSITORY
        ****************************/

        stage('Clone GitOps Repo') {

            steps {

                dir("gitops") {

                    git branch: 'main',
                        credentialsId: 'github-token',
                        url: "${GITOPS_REPO}"

                }

            }

        }

        /***************************
         UPDATE HELM VALUES
        ****************************/

        stage('Update Helm Values') {

            steps {

                dir("gitops") {

                    sh """

                    yq -i '
                    .frontend.image.tag="${IMAGE_TAG}" |
                    .backend.image.tag="${IMAGE_TAG}"
                    ' helm/three-tier-chart/values.yaml

                    """

                }

            }

        }

        /***************************
         COMMIT CHANGES
        ****************************/

        stage('Commit GitOps Changes') {

            steps {

                dir("gitops") {

                    sh """

                    git config user.name "Jenkins"

                    git config user.email "jenkins@company.com"

                    git add .

                    git commit -m "Deploy Build ${IMAGE_TAG}" || true

                    """

                }

            }

        }

        /***************************
         PUSH CHANGES
        ****************************/

        stage('Push GitOps Repository') {

            steps {

                withCredentials([
                    usernamePassword(
                        credentialsId: 'github-token',
                        usernameVariable: 'GIT_USER',
                        passwordVariable: 'GIT_PASS'
                    )
                ]) {

                    dir("gitops") {

                        sh """

                        git push origin main

                        """

                    }

                }

            }

        }

                /***************************
         DEPLOY TO DEV
        ****************************/

        stage('Deploy DEV') {

            when {
                expression {
                    params.ENVIRONMENT == "dev"
                }
            }

            steps {

                echo "Waiting for ArgoCD to Sync DEV"

                sh '''

                sleep 30

                '''

            }

        }

        /***************************
         DEPLOY TO QA
        ****************************/

        stage('Deploy QA') {

            when {
                expression {
                    params.ENVIRONMENT == "qa"
                }
            }

            steps {

                echo "Waiting for ArgoCD to Sync QA"

                sh '''

                sleep 30

                '''

            }

        }

        /***************************
         PRODUCTION APPROVAL
        ****************************/

        stage('Production Approval') {

            when {

                expression {

                    params.ENVIRONMENT == "prod"

                }

            }

            steps {

                input(
                    message: "Deploy to Production?",
                    ok: "Deploy"
                )

            }

        }

        /***************************
         DEPLOY PROD
        ****************************/

        stage('Deploy PROD') {

            when {

                expression {

                    params.ENVIRONMENT == "prod"

                }

            }

            steps {

                echo "ArgoCD will Deploy Production"

                sh '''

                sleep 30

                '''

            }

        }

        /***************************
         CLEANUP
        ****************************/

        stage('Cleanup') {

            steps {

                sh '''

                docker image prune -af

                docker container prune -f

                '''

            }

        }

    }

    /*********************************
     POST
    **********************************/

    post {

        success {

            echo "Pipeline Completed Successfully"

            // slackSend(...)
            // emailext(...)

        }

        failure {

            echo "Pipeline Failed"

            // slackSend(...)
            // emailext(...)

        }

        always {

            cleanWs()

        }

    }

}

