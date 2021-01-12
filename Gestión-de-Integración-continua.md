Realizaremos la integración continua con la herramienta Travis CI, para ello incluiremos un archivo .travis.yml para indicar al entorno virtual de Travis CI cuales serán las dependencias a instalar, la versión de Python, de Django, así como un soporte de base de datos.

Vamos desglosando el contenido de este fichero:

`language: python`
`- '3.6'`
`branches:`
  `only:`
  `- master`
  `- develop`

`services:`
`- postgresql`
`env:`
`- DJANGO=2.0 DB=postgres`
`global:`
`- PGPORT=5432`
`before_install:`
`- cd decide`
`install:`
`- pip install -r ../requirements.txt`
`- pip install codacy-coverage`
`before_script:`
`- cp local_settings.travis.py local_settings.py`
`- psql -c "create user decide with password 'decide'"`
`- psql -c "create database decide owner decide"`
`- python manage.py makemigrations`
`- python manage.py migrate`
`- python manage.py runserver &`
`- coverage run --branch --source=. ./manage.py test `
`- coverage xml`
`- python-codacy-coverage -r coverage.xml`

`script:`
`- python manage.py test`
`addons:`
  `postgresql: '9.6'`