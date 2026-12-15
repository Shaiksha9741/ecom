```groovy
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
                    python3 --version
                    python3 -m venv venv
                    venv/bin/pip install --upgrade pip
                '''
            }
        }

        stage('Install Dependencies') {
            steps {
                sh '''
                    venv/bin/pip install -r requirements.txt
                    venv/bin/pip install gunicorn
                '''
            }
        }

        stage('Django Check') {
            steps {
                sh '''
                    venv/bin/python manage.py check
                '''
            }
        }

        stage('Database Migration') {
            steps {
                sh '''
                    venv/bin/python manage.py migrate
                '''
            }
        }

        stage('Collect Static Files') {
            steps {
                sh '''
                    venv/bin/python manage.py collectstatic --noinput
                '''
            }
        }

        stage('Deployment') {
            steps {
                echo 'Django application deployment completed'
            }
        }
    }

    post {
        success {
            echo 'Django application pipeline successful!'
        }

        failure {
            echo 'Django application pipeline failed!'
        }
    }
}
```
