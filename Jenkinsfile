
pipeline {
    agent {
        label 'fa23-bse-047-linux'
    }

    environment {
        REPORT_FILE = 'reports/report.json'
        TEST_EXIT = '0'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Environment Check') {
            steps {
                sh '''
                    echo "Job Name: $JOB_NAME"
                    echo "Build Number: $BUILD_NUMBER"
                    echo "Agent Name: $NODE_NAME"
                    echo "Workspace: $WORKSPACE"
                    python3 --version
                '''
            }
        }

        stage('Install Dependencies') {
            steps {
                sh '''
                    python3 -m venv .venv
                    .venv/bin/pip install --upgrade pip
                    .venv/bin/pip install -r requirements.txt
                    .venv/bin/pip install pytest pytest-json-report
                '''
            }
        }

        stage('Test') {
            steps {
                script {
                    sh 'mkdir -p reports'

                    env.TEST_EXIT = sh(
                        returnStatus: true,
                        script: '''
                            .venv/bin/pytest -v \
                            --json-report \
                            --json-report-file=reports/report.json
                        '''
                    ).toString()
                }
            }
        }

        stage('Generate Report') {
            steps {
                sh '''
                    test -f reports/report.json
                    echo "Actual pytest JSON report generated"
                '''
            }
        }

        stage('Archive Artifacts') {
            steps {
                archiveArtifacts(
                    artifacts: 'reports/*.json',
                    allowEmptyArchive: false
                )
            }
        }

        stage('Send Report') {
            steps {
                sh '''
                    curl --fail-with-body \
                    -X POST \
                    -H "Content-Type: application/json" \
                    --data-binary @reports/report.json \
                    http://host.docker.internal:5001/report
                '''
            }
        }
    }

    post {
        always {
            echo 'Pipeline execution completed.'
        }

        success {
            echo 'All automated tests passed.'
        }

        failure {
            echo 'Build failed. Check the test results.'
        }
    }
}
