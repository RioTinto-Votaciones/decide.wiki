Realizaremos la integración continua con la herramienta Travis CI, para ello incluiremos un archivo .travis.yml para indicar al entorno virtual de Travis CI cuales serán las dependencias a instalar, la versión de Python, de Django, así como un soporte de base de datos.

Vamos desglosando el contenido de este fichero:

```
language: python
python:
- '3.6'
branches:
  only:
  - master
  - develop
```
Aquí podemos ver que le indicamos a la máquina que use Python versión 3.6, que lance cuando se haga cambios en las ramas master y develop 
