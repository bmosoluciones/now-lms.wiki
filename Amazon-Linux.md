# Install Now LMS in a Python Virtual Enviroment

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


# Install and Setup a Reverse Proxy:

sudo dnf install -y nginx
sudo systemctl enable --now nginx

Edit 