# Installing NOW - LMS on Ubuntu 24.04 LTS

## Update the System

```
sudo apt update && sudo apt upgrade -y
```

## Install Required Packages

```
sudo apt install -y python3 python3-venv python3-pip python3.12-venv git nginx postgresql redis-server certbot python3-certbot-nginx cron acl
```

## Create a Sudo User

```
sudo adduser usuario
sudo usermod -aG sudo usuario
sudo usermod -aG www-data usuario
su - usuario
```

## Create Application Directories

```
sudo mkdir -p /opt/now-lms
sudo mkdir -p /opt/now-lms/data
sudo mkdir -p /opt/now-lms/themes
cd /opt/now-lms
```

## Configure Permissions

```
sudo groupadd nowlms || true
sudo usermod -aG nowlms usuario
sudo usermod -aG nowlms www-data
sudo chown -R usuario:nowlms /opt/now-lms
sudo chmod -R 750 /opt/now-lms
sudo chown -R "$USER":nowlms /opt/now-lms/data /opt/now-lms/themes
sudo chmod -R 770 /opt/now-lms/data /opt/now-lms/themes
sudo find /opt/now-lms/data -type d -exec chmod g+s {} ;
sudo find /opt/now-lms/themes -type d -exec chmod g+s {} ;
sudo setfacl -R -m u:www-data:rwx /opt/now-lms/data
sudo setfacl -dR -m u:www-data:rwx /opt/now-lms/data
sudo setfacl -R -m u:www-data:rwx /opt/now-lms/themes
sudo setfacl -dR -m u:www-data:rwx /opt/now-lms/themes
ls -ld /opt/now-lms /opt/now-lms/data /opt/now-lms/themes
getfacl /opt/now-lms/data | head -n 30
```

This setup ensures secure ownership and permissions for the application directory (`/opt/now-lms`). It creates a shared group (`nowlms`), assigns appropriate ownership, enforces restrictive permissions, and uses ACLs to guarantee that both your main user and Gunicorn (`www-data`) have the required access to writable directories (`data`, `themes`).

## Create a Python Virtual Environment

```
python3 -m venv venv
source venv/bin/activate
```

## Install NOW-LMS

```
/opt/now-lms/venv/bin/pip install --upgrade pip
/opt/now-lms/venv/bin/pip install now-lms
/opt/now-lms/venv/bin/lmsctl version
```

## Create the WSGI Entry Point

```
touch /opt/now-lms/wsgi.py
nano /opt/now-lms/wsgi.py
```

Paste the following:

```
from now_lms import create_app

app = create_app()
```

This script loads the Flask application and reads configuration from environment variables.

## Configure PostgreSQL

```
sudo -u postgres psql
```

Inside `psql`:

```
CREATE USER now_lms_user WITH PASSWORD 'strongpassword';
CREATE DATABASE now_lms_db OWNER now_lms_user;
GRANT ALL PRIVILEGES ON DATABASE now_lms_db TO now_lms_user;
\q
```

## Initialize the Database

```
export DATABASE_URL=postgresql+pg8000://now_lms_user:strongpassword@localhost/now_lms_db
export LMS_ADMIN=admin
export LMS_PASWD=admin
/opt/now_lms/venv/bin/lmsctl database init
```

## Setup Redis

```
sudo systemctl enable redis-server
sudo systemctl start redis-server
redis-cli ping
```

## Configure systemd Service

```
sudo touch /etc/systemd/system/now-lms.service
sudo nano /etc/systemd/system/now-lms.service
```

Paste:

```
[Unit]
Description=NOW Learning Management System Service
After=network.target postgresql.service redis-server.service

[Service]
User=www-data
Group=www-data
WorkingDirectory=/opt/now-lms
Environment="PATH=/opt/now-lms/venv/bin"
Environment="FLASK_ENV=production"
Environment="FLASK_APP=now_lms"
Environment="SECRET_KEY=change_mheloholajsjsksksksksksksske"
Environment="DATABASE_URL=postgresql+pg8000://now_lms_user:strongpassword@localhost/now_lms_db"
Environment="REDIS_URL=redis://127.0.0.1:6379/0"
Environment="NOW_LMS_DATA_DIR=/opt/now-lms/data"
Environment="NOW_LMS_THEMES_DIR=/opt/now-lms/themes"
ExecStart=/opt/now-lms/venv/bin/gunicorn --workers 6 --bind 127.0.0.1:8000 run:app
Restart=always
RestartSec=5
TimeoutStopSec=30

[Install]
WantedBy=multi-user.target
```

Enable and start the service:

```
sudo systemctl daemon-reload
sudo systemctl enable --now now-lms
sudo systemctl status now-lms
```

## Configure Nginx

```
sudo nano /etc/nginx/sites-available/now-lms
```

Paste:

```
server {
    listen 80;
    server_name your-domain.com;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /static/ {
        alias /opt/now-lms/now_lms/static/;
    }
}
```

Enable the site

```
sudo ln -s /etc/nginx/sites-available/now-lms /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

## Enable HTTPS with Let’s Encrypt

```
sudo certbot --nginx -d your-domain.com
```

## Configure Daily Database Backup

```
nano /opt/now-lms/backup.sh
```

Paste:

```
#!/bin/bash
DATE=$(date +\%Y-\%m-\%d_\%H-\%M)
BACKUP_DIR="/opt/now-lms/backups"
mkdir -p $BACKUP_DIR
pg_dump -U now_lms_user now_lms_db > $BACKUP_DIR/now_lms_$DATE.sql
find $BACKUP_DIR -type f -mtime +7 -delete
```

Make it executable:

```
chmod +x /opt/now-lms/backup.sh
```

Add a cron job:

```
sudo crontab -e
```

Add:

```
0 2 * * * /opt/now-lms/backup.sh
```

Your NOW-LMS instance is now installed, secured, and running under Gunicorn with Nginx and HTTPS support.
