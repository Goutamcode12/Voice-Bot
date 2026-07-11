pipeline {
    agent any

    stages {

        stage('Clone Repository') {
            steps {
                echo "Cloning repository..."
                git branch: 'main', url: 'https://github.com/Nakul-M/voicebot-ec2-jenkins.git'
            }
        }

        stage('Setup Python Environment') {
            steps {
                sh '''
                set -e

                echo "Python version:"
                python3 --version

                echo "Creating virtual environment..."
                python3 -m venv venv

                echo "Upgrading pip..."
                venv/bin/pip install --upgrade pip

                echo "Installing dependencies..."
                venv/bin/pip install -r requirements.txt
                '''
            }
        }

        stage('Start Voicebot') {
            steps {
                sh '''
                set -e

                echo "Checking if voicebot is already running..."
                ps aux | grep "src/app.py" || true

                echo "Starting Voicebot..."

                nohup venv/bin/python src/app.py > app.log 2>&1 &

                echo "Waiting for server startup..."
                sleep 5

                echo "Running Python processes:"
                ps aux | grep python || true

                echo "Checking if port 8080 is active..."
                ss -tulnp | grep 8080 || true

                echo "Recent application logs:"
                tail -n 20 app.log || true
                '''
            }
        }
    }

    post {

        success {
            echo "Voicebot deployed successfully!"
        }

        failure {
            echo "Pipeline failed!"
        }

        always {
            echo "Pipeline execution finished."
        }
    }
}
