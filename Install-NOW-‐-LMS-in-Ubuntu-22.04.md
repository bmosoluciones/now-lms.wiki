# Install NOW - LMS in Ubunut 24.04

## Update the system with:

sudo apt update && sudo apt upgrade -y

## Install required packakes with:

sudo apt install -y python3 python3-venv python3-pip python3.12-venv git nginx postgresql redis-server certbot python3-certbot-nginx cron

## Create a sudo user:

sudo adduser usuario
sudo usermod -aG sudo usuario
su - usuario

## Crear el directorio para la instalación:

sudo mkdir -p /opt/now-lms
sudo chown -R $USER:$USER /opt/now-lms
cd /opt/now-lms

## Create en python virtual env:

python3 -m venv venv
source venv/bin/activate

## Install NOW - LMS:

pip install --upgrade pip
pip install now-lms

## Check install:

lmsctl version

## Create a run.py entry point:

touch /opt/now-lms/run.py
nano /opt/now-lms/run.py


from now_lms import create_app

app = create_app()


## Setup postgresql

sudo -u postgres psql

## Init the database:
export DATABASE_URL=postgresql://now_lms_user:strongpassword@localhost/now_lms_db
export LMS_ADMIN=admin
export LMS_PASWD=admin
/opt/now_lms/venv/bin/lmsctl database init


CREATE USER now_lms_user WITH PASSWORD 'strongpassword';
CREATE DATABASE now_lms_db OWNER now_lms_user;
GRANT ALL PRIVILEGES ON DATABASE now_lms_db TO now_lms_user;

## Setup redis

sudo systemctl enable redis-server
sudo systemctl start redis-server
redis-cli ping

## Setup systemd 

sudo chown -R www-data:www-data /opt/now-lms

sudo touch /etc/systemd/system/now-lms.service
sudo nano /etc/systemd/system/now-lms.service

[Unit]
Description=NOW-LMS Gunicorn Service
After=network.target postgresql.service redis-server.service

[Service]
User=www-data
Group=www-data
WorkingDirectory=/opt/now-lms
Environment="PATH=/opt/now-lms/venv/bin"
Environment="FLASK_ENV=production"
Environment="FLASK_APP=now_lms"
Environment="NOW_LMS_SECRET_KEY=change_mheloholajsjsksksksksksksske"
Environment="NOW_LMS_DATABASE_URL=postgresql+psycopg2://now_lms_user:strongpassword@localhost/now_lms_db"
Environment="NOW_LMS_REDIS_URL=redis://127.0.0.1:6379/0"
Environment="NOW_LMS_DATA_DIR=/opt/now-lms/data"
Environment="NOW_LMS_THEMES_DIR=/opt/now-lms/themes"
ExecStart=/opt/now-lms/venv/bin/gunicorn --workers 4 --bind 127.0.0.1:8000 run:app
Restart=always
RestartSec=5
TimeoutStopSec=30

[Install]
WantedBy=multi-user.target


sudo systemctl daemon-reload
sudo systemctl enable --now now-lms
sudo systemctl status now-lms


