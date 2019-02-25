Los pasos abajo para la instalación del FI-ADMIN fueron probados bajo servidor Linux con Ubuntu 16.04 LTS.

1. Instalación de los paquetes necesarios como root del servidor (python2.7 y apache2)
```
# apt-get install build-essential
# apt-get install python-dev libxml2-dev libxslt1-dev zlib1g-dev
# apt-get install python-virtualenv
# apt-get install python-mysqldb
# apt-get install python-pip
# apt-get install apache2 libapache2-mod-wsgi
```
2. Creación del ambiente de ejecución del sistema (usuario normal del sistema)

a. Crear estructura de directorio para el sistema (ej.  /home/fi-admin/)
```
user@server:/home$ mkdir fi-admin
```
b. Hacer clone del repositorio de codigos FI-ADMIN del servicio GitHub:
```
user@server:/home/fi-admin$ git clone https://github.com/bireme/fi-admin.git  git
```
c. Hacer clone del repositório de login BIREME Accounts
```
user@server:/home/fi-admin$ git clone  https://github.com/bireme/biremelogin.git biremelogin
```
d. Instalación de los paquetes necesarios del FI-ADMIN bajo virtualenv
```
user@server:/home/fi-admin$ virtualenv env
user@server:/home/fi-admin$ source env/bin/activate
user@server:/home/fi-admin$ pip install --upgrade pip setuptools
user@server:/home/fi-admin$ pip install -r git/requirements.txt
user@server:/home/fi-admin$ pip install mimeparse
user@server:/home/fi-admin$ pip install dateparser
```
e. Creación de enlaces simbólicos
```
user@server:/home/fi-admin$ ln -s git/bireme bireme
user@server:/home/fi-admin$ cd git/bireme
user@server:/home/fi-admin/git/bireme$ ln -s ../../biremelogin/biremelogin biremelogin
user@server:/home/fi-admin/git/bireme$ cd static
user@server:/home/fi-admin/git/bireme/static$ ln -s /home/fi-admin/env/lib/python2.7/site-packages/tinymce/static/django_tinymce/ django_tinymce

user@server:/home/fi-admin/git/bireme/static$ ln -s /home/fi-admin/env/lib/python2.7/site-packages/django/contrib/admin/static/admin/ admin
```

3. Archivo de configuración WSGI

a. Crear arquivo application.wsgi bajo el directorio inicial (ej. /home/fi-admin/) con la configuración abajo:
```
import os, sys
PROJECT_NAME = 'fi-admin'

INSTALL_BASE = '/home/fi-admin/'
PROJECT_BASE = os.path.join(INSTALL_BASE, 'bireme')

sys.path.append(INSTALL_BASE)
sys.path.append(PROJECT_BASE)
sys.path.append(os.path.join(PROJECT_BASE, 'fi-admin'))

os.environ['DJANGO_SETTINGS_MODULE'] = PROJECT_NAME+'.settings'

#import django.core.handlers.wsgi
#application = django.core.handlers.wsgi.WSGIHandler()

from django.core.wsgi import get_wsgi_application
application = get_wsgi_application()
```

4. Configuración del VirtualHost APACHE2
```
<VirtualHost *:80>
    ServerName fi-admin.bvsalud.org

    Alias /robots.txt /home/fi-admin/bireme/static/robots.txt
    Alias /favicon.ico /home/fi-admin/bireme/static/favicon.ico
    Alias /static/ /home/fi-admin/bireme/static/
    Alias /media/ /home/fi-admin/bireme/media/

   <Directory /home/fi-admin/bireme/static>
        AllowOverride All
        Options Indexes FollowSymLinks MultiViews
        Require all granted
    </Directory>

    WSGIApplicationGroup %{GLOBAL}
    WSGIPassAuthorization On
    WSGIDaemonProcess fi-admin user=www-data group=www-data processes=10 threads=50 python-path=/home/fi-admin/env/lib/python2.7/site-packages
    WSGIScriptAlias / /home/fi-admin/application.wsgi

    <Directory /home/fi-admin/>
        WSGIProcessGroup fi-admin
        Require all granted
        AllowOverride All
    </Directory>
    ErrorLog "| /usr/local/httplog/bin/httplog /home/apache-logs/%Y-%m-%d+fi-admin-error.log 5M"
    CustomLog "| /usr/local/httplog/bin/httplog /home/apache-logs/%Y-%m-%d+fi-admin-access.log" combined
</VirtualHost>
```


5. Configuración del FI-ADMIN

La configuración del FI-ADMIN (base de datos, etc) están ubicados en el archivo settings_local.py

a. Crear archivo de configuración del sistema
```    
user@server:/home/fi-admin$ cd git/bireme/fi-admin/
user@server:/home/fi-admin/git/bireme/fi-admin$ cp settings_local.py-SAMPLE settings_local.py
```
b. Configurar datos de acceso para la base de datos y otros ajustes necesarios.
