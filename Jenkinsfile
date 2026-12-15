pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Shaiksha9741/ecom.git'
            }
        }

        stage('Python Setup') {
            steps {
                sh '''
                    echo "Checking uv..."
                    uv --version

                    echo "Installing Python 3.12..."
                    uv python install 3.12

                    echo "Creating virtual environment..."
                    rm -rf venv
                    uv venv --python 3.12 venv

                    echo "Checking Python version..."
                    venv/bin/python --version
                '''
            }
        }

        stage('Install Dependencies') {
            steps {
                sh '''
                    echo "Upgrading pip..."
                    uv pip install --python venv/bin/python --upgrade pip

                    echo "Installing project dependencies..."
                    uv pip install --python venv/bin/python -r requirements.txt

                    echo "Installing Gunicorn..."
                    uv pip install --python venv/bin/python gunicorn
                '''
            }
        }

        stage('Django Check') {
            steps {
                sh '''
                    echo "Checking Django configuration..."
                    venv/bin/python manage.py check
                '''
            }
        }

        stage('Database Migration') {
            steps {
                sh '''
                    echo "Running database migrations..."
                    venv/bin/python manage.py migrate
                '''
            }
        }

        stage('Collect Static Files') {
            steps {
                sh '''
                    echo "Collecting static files..."
                    venv/bin/python manage.py collectstatic --noinput
                '''
            }
        }

        stage('Deployment') {
            steps {
                echo 'Django application build and validation completed successfully.'
                echo 'Gunicorn is installed. Application service deployment is not configured yet.'
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Django Jenkins pipeline completed!'
        }

        failure {
            echo 'FAILURE: Django Jenkins pipeline failed. Check the console output.'
        }

        always {
            echo 'Pipeline execution finished.'
        }
    }
}
