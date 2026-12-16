pipeline {

    agent {
        label 'django-deploy'
    }

    environment {
        APP_DIR = '/opt/ecom/app'
        VENV_DIR = '/opt/ecom/venv'
    }

    stages {

        // 1. Checkout source code
        stage('Checkout') {
            steps {
                git branch: 'deplyment',
                    url: 'https://github.com/Shaiksha9741/ecom.git -b deplyment'
            }
        }

        // 2. Python setup on Agent
        stage('Python Setup') {
            steps {
                sh '''
                    echo "Checking uv..."

                    if ! command -v uv >/dev/null 2>&1; then
                        curl -LsSf https://astral.sh/uv/install.sh | \
                        sudo env UV_INSTALL_DIR=/usr/local/bin UV_NO_MODIFY_PATH=1 sh
                    fi

                    uv --version

                    echo "Installing Python 3.12..."

                    uv python install 3.12

                    sudo mkdir -p /opt/ecom
                    sudo chown -R ubuntu:ubuntu /opt/ecom

                    if [ -x "$VENV_DIR/bin/python" ]; then
                        PY_VERSION=$("$VENV_DIR/bin/python" -c \
                            'import sys; print(f"{sys.version_info.major}.{sys.version_info.minor}")')

                        if [ "$PY_VERSION" != "3.12" ]; then
                            rm -rf "$VENV_DIR"
                        fi
                    fi

                    if [ ! -x "$VENV_DIR/bin/python" ]; then
                        uv venv --python 3.12 "$VENV_DIR"
                    fi

                    "$VENV_DIR/bin/python" --version
                '''
            }
        }

        // 3. Install dependencies
        stage('Install Dependencies') {
            steps {
                sh '''
                    echo "Installing project dependencies..."

                    uv pip install \
                        --python "$VENV_DIR/bin/python" \
                        --upgrade pip

                    uv pip install \
                        --python "$VENV_DIR/bin/python" \
                        -r requirements.txt

                    uv pip install \
                        --python "$VENV_DIR/bin/python" \
                        gunicorn
                '''
            }
        }

        // 4. Prepare deployment directory
        stage('Prepare Deployment') {
            steps {
                sh '''
                    echo "Preparing application directory..."

                    sudo mkdir -p "$APP_DIR"
                    sudo chown -R ubuntu:ubuntu /opt/ecom

                    # Preserve the existing database.
                    if [ ! -f "$APP_DIR/db.sqlite3" ] && [ -f "$WORKSPACE/db.sqlite3" ]; then
                        cp "$WORKSPACE/db.sqlite3" "$APP_DIR/db.sqlite3"
                    fi

                    # Preserve existing uploaded media.
                    if [ ! -d "$APP_DIR/media" ] && [ -d "$WORKSPACE/media" ]; then
                        cp -a "$WORKSPACE/media" "$APP_DIR/media"
                    fi

                    mkdir -p "$APP_DIR/media"

                    # Synchronize application code.
                    # Never overwrite the live SQLite database or media.
                    rsync -a --delete \
                        --exclude='db.sqlite3' \
                        --exclude='media/' \
                        --exclude='staticfiles/' \
                        --exclude='.git/' \
                        --exclude='venv/' \
                        --exclude='__pycache__/' \
                        "$WORKSPACE/" "$APP_DIR/"

                    echo "Application files copied."
                '''
            }
        }

        // 5. Django validation
        stage('Django Check') {
            steps {
                sh '''
                    cd "$APP_DIR"

                    "$VENV_DIR/bin/python" manage.py check
                '''
            }
        }

        // 6. Database migration
        stage('Database Migration') {
            steps {
                sh '''
                    cd "$APP_DIR"

                    if [ -f db.sqlite3 ]; then
                        mkdir -p /opt/ecom/backups

                        # Back up SQLite before migration.
                        if command -v sqlite3 >/dev/null 2>&1; then
                            sqlite3 db.sqlite3 \
                                ".backup '/opt/ecom/backups/db-$(date +%Y%m%d-%H%M%S).sqlite3'"
                        else
                            cp db.sqlite3 \
                                "/opt/ecom/backups/db-$(date +%Y%m%d-%H%M%S).sqlite3"
                        fi
                    fi

                    "$VENV_DIR/bin/python" manage.py migrate --noinput
                '''
            }
        }

        // 7. Collect static files
        stage('Collect Static') {
            steps {
                sh '''
                    cd "$APP_DIR"

                    "$VENV_DIR/bin/python" manage.py collectstatic --noinput
                '''
            }
        }

        // 8. Install Nginx and rsync
        stage('Install Web Server') {
            steps {
                sh '''
                    sudo apt-get update

                    sudo apt-get install -y nginx rsync
                '''
            }
        }

        // 9. Configure Gunicorn
        stage('Configure Gunicorn') {
            steps {
                sh '''
                    sudo tee /etc/systemd/system/ecom-django.service > /dev/null <<'EOF'
[Unit]
Description=Django Gunicorn Application
After=network.target

[Service]
User=ubuntu
Group=ubuntu
WorkingDirectory=/opt/ecom/app
Environment="PATH=/opt/ecom/venv/bin"
ExecStart=/opt/ecom/venv/bin/gunicorn --workers 3 --bind 127.0.0.1:8000 ecommerce.wsgi:application
Restart=always

[Install]
WantedBy=multi-user.target
EOF

                    sudo systemctl daemon-reload

                    sudo systemctl enable ecom-django

                    sudo systemctl restart ecom-django
                '''
            }
        }

        // 10. Configure Nginx
        stage('Configure Nginx') {
            steps {
                sh '''
                    sudo tee /etc/nginx/sites-available/ecom-django > /dev/null <<'EOF'
server {
    listen 80 default_server;

    server_name _;

    client_max_body_size 20M;

    location /static/ {
        alias /opt/ecom/app/staticfiles/;
    }

    location /media/ {
        alias /opt/ecom/app/media/;
    }

    location / {
        proxy_pass http://127.0.0.1:8000;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
EOF

                    sudo ln -sfn \
                        /etc/nginx/sites-available/ecom-django \
                        /etc/nginx/sites-enabled/ecom-django

                    sudo rm -f /etc/nginx/sites-enabled/default

                    sudo nginx -t

                    sudo systemctl enable nginx

                    sudo systemctl restart nginx
                '''
            }
        }

        // 11. Application health check
        stage('Health Check') {
            steps {
                sh '''
                    echo "Checking Gunicorn..."

                    sudo systemctl is-active --quiet ecom-django

                    echo "Checking Nginx..."

                    sudo systemctl is-active --quiet nginx

                    echo "Checking Django application..."

                    HTTP_CODE=$(curl -sS -o /dev/null \
                        -w "%{http_code}" \
                        -H "Host: localhost" \
                        http://127.0.0.1/)

                    echo "HTTP Status: $HTTP_CODE"

                    case "$HTTP_CODE" in
                        2??|3??)
                            echo "Application is responding successfully."
                            ;;
                        *)
                            echo "Application health check failed."
                            exit 1
                            ;;
                    esac
                '''
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Django application deployed successfully!'
        }

        failure {
            echo 'FAILURE: Django deployment failed. Check Console Output.'
        }

        always {
            echo 'Deployment pipeline execution completed.'
        }
    }
}
