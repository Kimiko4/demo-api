pipeline {
    agent any

    environment {
        REGISTRY   = 'docker.io'
        IMAGE_NAME = 'kimiko44/demo-api'
    }

    options {
        skipDefaultCheckout(true)
        timeout(time: 30, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '15'))
        disableConcurrentBuilds()
    }

    stages {
        stage('Checkout') {
            steps {
                script {
                    def scmVars = checkout scm
                    env.IMAGE_TAG = "${env.BUILD_NUMBER}-${scmVars.GIT_COMMIT.take(7)}"
                }
                echo "Tag de l'image : ${env.IMAGE_TAG}"
            }
        }

        stage('Install') {
            agent {
                docker {
                    image 'node:22-alpine'
                    reuseNode true
                    args '-e npm_config_cache=/tmp/.npm'
                }
            }
            steps {
                sh 'npm ci'
            }
        }

        stage('Lint et Tests') {
            parallel {
                stage('Lint') {
                    agent {
                        docker {
                            image 'node:22-alpine'
                            reuseNode true
                            args '-e npm_config_cache=/tmp/.npm'
                        }
                    }
                    steps {
                        sh 'npm run lint'
                    }
                }
                stage('Tests') {
                    agent {
                        docker {
                            image 'node:22-alpine'
                            reuseNode true
                            args '-e npm_config_cache=/tmp/.npm'
                        }
                    }
                    environment {
                        JEST_JUNIT_OUTPUT_DIR = 'reports'
                    }
                    steps {
                        sh 'npx jest --ci --coverage --reporters=default --reporters=jest-junit'
                    }
                    post {
                        always {
                            junit allowEmptyResults: true, testResults: 'reports/junit.xml'
                        }
                    }
                }
            }
        }

        stage('Build image') {
            steps {
                sh 'docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .'
            }
        }

        stage('Scan sécurité') {
            steps {
                sh '''
                    set +e
                    docker run --rm \
                      -v /var/run/docker.sock:/var/run/docker.sock -v trivy-cache:/root/.cache/ \
                      aquasec/trivy:latest image \
                      --exit-code 1 --severity CRITICAL --scanners vuln --quiet --no-progress \
                      ${IMAGE_NAME}:${IMAGE_TAG} > trivy-report.txt 2>&1
                    RC=$?
                    grep -E "alpine|Total:|CRITICAL" trivy-report.txt | head -n 20
                    echo "Code retour Trivy : $RC"
                    exit $RC
                '''
            }
        }

        stage('Push') {
            when { branch 'main' }
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
                                                  usernameVariable: 'DOCKER_USER',
                                                  passwordVariable: 'DOCKER_PASS')]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                        docker push ${IMAGE_NAME}:${IMAGE_TAG}
                        docker tag ${IMAGE_NAME}:${IMAGE_TAG} ${IMAGE_NAME}:latest
                        docker push ${IMAGE_NAME}:latest
                    '''
                }
            }
        }

        stage('Déploiement recette') {
            when { branch 'main' }
            steps {
                sh '''
                    docker rm -f demo-api-recette || true
                    docker run -d --name demo-api-recette -p 3001:3000 \
                      -e APP_VERSION=${IMAGE_TAG} ${IMAGE_NAME}:${IMAGE_TAG}
                '''
            }
        }

        stage('Smoke test') {
            when { branch 'main' }
            steps {
                sh '''
                    for i in 1 2 3 4 5; do
                      if docker exec demo-api-recette wget -qO- http://localhost:3000/health | grep -q ok; then
                        echo "Smoke test OK"
                        exit 0
                      fi
                      echo "Essai $i/5 : service pas encore prêt, nouvelle tentative dans 5 s"
                      sleep 5
                    done
                    echo "Smoke test KO"
                    exit 1
                '''
            }
        }

        stage('Validation production') {
            when { branch 'main' }
            steps {
                input message: 'Déployer en production ?', ok: 'Déployer'
                echo "Déploiement en production simulé de ${IMAGE_NAME}:${IMAGE_TAG}"
            }
        }
    }

    post {
        always {
            sh 'docker logout || true'
            cleanWs()
        }
        success {
            echo "Pipeline réussi : ${IMAGE_NAME}:${IMAGE_TAG}"
            mail to: "${env.NOTIFY_EMAIL}",
                 subject: "SUCCÈS : ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                 body: "Le pipeline est vert.\nImage : ${env.IMAGE_NAME}:${env.IMAGE_TAG}\nDétails : ${env.BUILD_URL}"
        }
        failure {
            echo "Pipeline en échec, voir les logs du stage en rouge."
            mail to: "${env.NOTIFY_EMAIL}",
                 subject: "ÉCHEC : ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                 body: "Le pipeline a échoué.\nDétails : ${env.BUILD_URL}"
        }
    }
}
