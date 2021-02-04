En este apartado de la wiki se tratarán los procesos, técnicas y herramientas para la gestión de las liberaciones, despliegue y entregas del proyecto.

Para desarrollar nuestra aplicación, una vez completada al 100% la rama develop, esta ha sido subida a master, desde la que hemos comenzado el despliegue en Heroku y seguido unos pasos:

    
* Actualización del requirements.txt:

```
Django==2.0
pycryptodome==3.6.6
djangorestframework==3.7.7
django-cors-headers==2.1.0
requests==2.18.4
django-filter==1.1.0
psycopg2==2.8.4
django-rest-swagger==2.2.0
coverage==4.5.2
django-nose==1.4.6
jsonnet==0.12.1
```

    
* Cambio al local_settings.py:

```
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
     'NAME': 'decide',
        'USER': 'decide',
        'PASSWORD':'decide',
        'HOST': 'localhost',
        'PORT': 5432,
    }
}

BASEURL = 'http://localhost:8000'

APIS = {
    'authentication': 'http://localhost:8000',
    'base': 'http://localhost:8000',
    'booth': 'http://localhost:8000',
    'census': 'http://localhost:8000',
    'mixnet': 'http://localhost:8000',
    'postproc': 'http://localhost:8000', 
    'store': 'http://localhost:8000',
    'visualizer': 'http://localhost:8000',
    'voting': 'http://localhost:8000',
}
```

