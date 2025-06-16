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
sudo -u postgres psql -c "CREATE DATABASE lmsctl1;"
sudo -u postgres psql -c "GRANT ALL ON SCHEMA public TO lmsctl1;"
sudo -u postgres psql -c "GRANT ALL PRIVILEGES ON DATABASE lmsctl1 TO lmsctl1;"
sudo -u postgres psql -c "ALTER DATABASE lmsctl1 OWNER TO lmsctl1;"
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

## Setup the NOW - LMS Database

```
DATABASE_URL=postgresql+pg8000://lmsctl1:lmsctl1@127.0.0.1:5432/lmsctl1 ADMIN_USER=adminuser ADMIN_PSWD=veryverysecurepassword /opt/sunshine/venv/bin/flask --app now_lms setup
```
You will get a output like this:
```
02:18:23:2323 - WARNING - now_lms.config:144 : Utilizando configuración predeterminada.
02:18:23:2323 - INFO - now_lms.config:145 : La configuración predeterminada no se recomienda para uso en entornos reales.
02:18:23:2323 - WARNING - now_lms.config:161 : Se detecto URL de conexion vía variable de entorno.
02:18:23:2323 - CRITICAL - now_lms.config:162 : URL de conexión a la base de datos sobre escrita por variable de entorno.
02:18:23:2323 - INFO - now_lms.config:213 : Utilizando el motor de base de datos PostgreSQL.
02:18:23:2323 - INFO - now_lms:348 : Creando esquema de base de datos.
02:18:24:2424 - INFO - now_lms.db.initial_data:630 : Creando usuario administrador.
02:18:24:2424 - INFO - now_lms:378 : NOW - LMS iniciado correctamente.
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