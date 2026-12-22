pipeline {
    agent {
        label 'yas-local'
    }

    options {
        skipDefaultCheckout(true)
        timestamps()
        disableConcurrentBuilds()

        timeout(time: 15, unit: 'MINUTES')

        buildDiscarder(
            logRotator(numToKeepStr: '10')
        )
    }

    environment {
        PROJECT_NAME = 'YAS'
    }

    stages {

        stage('Checkout Source Code') {
            steps {
                echo 'Checking out source code...'

                deleteDir()

                checkout scm
            }
        }

        stage('Check Environment') {
            steps {
                echo 'Checking agent environment...'

                sh '''
                    hostname
                    whoami
                    pwd
                    java -version
                    git --version
                '''
            }
        }

        stage('Git Information') {
            steps {
                script {
                    env.COMMIT_ID = sh(
                        script: 'git rev-parse --short=12 HEAD',
                        returnStdout: true
                    ).trim()
                }

                echo "Project: ${env.PROJECT_NAME}"
                echo "Branch: ${env.GIT_BRANCH}"
                echo "Commit ID: ${env.COMMIT_ID}"
                echo "Build Number: ${env.BUILD_NUMBER}"
                echo "Workspace: ${env.WORKSPACE}"

                sh 'git log -1 --oneline'
            }
        }

        stage('Validate Project Structure') {
            steps {
                sh '''
                    set -eu

                    echo "Checking YAS project structure..."

                    test -f pom.xml
                    test -f media/pom.xml
                    test -f product/pom.xml
                    test -f cart/pom.xml

                    echo "Project structure is valid"
                '''
            }
        }

        stage('Discover Services') {
            steps {
                sh '''
                    echo "Discovering Maven modules..."

                    find . -mindepth 2 -maxdepth 2 \
                        -name pom.xml | sort
                '''
            }
        }
    }

    post {
        success {
            echo 'YAS Pipeline completed successfully'
        }

        failure {
            echo 'YAS Pipeline failed'
        }

        always {
            echo 'Pipeline finished'
        }
    }
}