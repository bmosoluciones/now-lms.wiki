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