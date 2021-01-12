Realizaremos la integración continua con la herramienta Travis CI, para ello incluiremos un archivo .travis.yml para indicar al entorno virtual de Travis CI cuales serán las dependencias a instalar, la versión de Python, de Django, así como un soporte de base de datos.

Vamos desglosando el contenido de este fichero:

<syntaxhighlight lang="yaml">
language: python
python:
- '3.6'
branches:
  only:
  - master
  - develop

</syntaxhighlight lang="yaml">
