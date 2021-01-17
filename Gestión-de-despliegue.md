En este apartado de la wiki se tratarán los procesos, técnicas y herramientas para la gestión de las liberaciones, despliegue y entregas del proyecto.

Para desarrollar nuestra aplicación, una vez completada al 100% la rama develop, esta ha sido subida a master, desde la que hemos comenzado el despliegue en Heroku y seguido unos pasos:

    
* Actualización del requirements.txt:

<p>Django==2.0</p>
<p>pycryptodome==3.6.6</p>
<p>djangorestframework==3.7.7</p>
<p>django-cors-headers==2.1.0</p>
<p>requests==2.18.4</p>
<p>django-filter==1.1.0</p>
<p>psycopg2==2.8.4</p>
<p>django-rest-swagger==2.2.0</p>
<p>coverage==4.5.2</p>
<p>django-nose==1.4.6</p>
<p>jsonnet==0.12.1</p>


    
* Cambio al local_settings.py:

<p>DATABASES = { </p>
<p>    'default': { </p>
<p>        'ENGINE': 'django.db.backends.postgresql', </p>
<p>     'NAME': 'decide', </p>
<p>        'USER': 'decide', </p>
<p>        'PASSWORD':'decide', </p>
<p>        'HOST': 'localhost', </p>
<p>        'PORT': 5432, </p>
<p>    } </p>
<p>} </p>

<p>BASEURL = 'http://localhost:8000' </p>

<p>APIS = { </p>
<p>    'authentication': 'http://localhost:8000', </p>
<p>    'base': 'http://localhost:8000', </p>
<p>    'booth': 'http://localhost:8000', </p>
<p>    'census': 'http://localhost:8000', </p>
<p>    'mixnet': 'http://localhost:8000', </p>
<p>    'postproc': 'http://localhost:8000', </p> 
<p>    'store': 'http://localhost:8000', </p>
<p>    'visualizer': 'http://localhost:8000', </p>
<p>    'voting': 'http://localhost:8000', </p>
<p>} </p>


