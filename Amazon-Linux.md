# Install Now LMS in a Amazon Linux VPS on AWS

## Install NOW LMS in a Virtual Enviroment

```
sudo cd opt
mkdir sunshine
cd shunshine
sudo dnf install -y python3.12 npm git
python3.12 -m venv venv
source venv/bin/activate
git clone https://github.com/bmosoluciones/now-lms.git
cd now-lms
python -m pip install -e .
# NPM Libs
cd now_lms/static/
npm install
cd /opt/sunshine
```

## Setup a Postgresql Server


### Install, initialice and enable the Postgresql service.
```
sudo dnf install -y postgresql17-server
sudo /usr/bin/postgresql-setup --initdb
sudo systemctl enable --now postgresql
```

### Create a database and user
```
sudo -u postgres psql -c "CREATE USER lmsctl1 WITH PASSWORD 'lmsctl1';"
sudo -u postgres psql -c "GRANT ALL PRIVILEGES ON SCHEMA public TO lmsctl1;"
sudo -u postgres psql -c "GRANT CONNECT ON DATABASE lmsctl1 TO lmsctl1;"
sudo -u postgres psql -c "CREATE DATABASE lmsctl1;"
sudo -u postgres psql -c "GRANT ALL PRIVILEGES ON DATABASE lmsctl1 TO lmsctl1;"
sudo -u postgres psql -c "ALTER DATABASE lmsctl1 OWNER TO lmsctl1;"
sudo -u postgres psql -c "ALTER ROLE lmsctl1 CREATEDB;"
sudo -u postgres psql -c "GRANT USAGE ON SCHEMA public TO lmsctl1;"
sudo -u postgres psql -c "GRANT CREATE ON SCHEMA public TO lmsctl1;"
```

Important your conection string will be:

```
postgresql+pg8000://lmsctl1:lmsctl1@127.0.0.1:5432/lmsctl1
```

### Allow the user to conect to the database via TCP with user and password

```
vi /var/lib/pgsql/data/pg_hba.conf 
```

Include this directive:

```
host    all             lmsctl1         0.0.0.0/0            md5
```

Restart the database service

```
postgresql+pg8000://lmsctl1:lmsctl1@127.0.0.1:5432/lmsctl1
```

## Create a run scritp:

```
touch /opt/sunshine/run.py
```

Use this template:

```
from os import environ
from loguru import logger
from waitress import serve

from now_lms import lms_app, init_app

if init_app():
    logger.info("Iniciando NOW Learning Management System")
    serve(app=lms_app, port=int(PORT))
else:
    logger.error("No se pudo iniciar NOW Learning Management System.")
```

## Install and Setup a Reverse Proxy:

```
sudo dnf install -y nginx
sudo systemctl enable --now nginx
```

Edit 