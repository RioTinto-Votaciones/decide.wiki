Welcome to the decide-tinto-votaciones wiki!

Los miembros del grupo somos:

<table>
  <tr>
    <th>Apellidos</th>
    <th>Nombre</th>
    <th>Horas</th>
    <th>Commits</th>
    <th>Incremento</th>
  </tr>
  <tr>
    <td>Esquen Saavedra</td>
    <td>Lizseth Katherine</td>
    <td>26</td>
    <td>4</td>
    <td>El sistema permite crear preguntas para poner el orden de preferencia</td>
  </tr>
<tr>
    <td>Pardo López</td>
    <td>Luis</td>
    <td>26</td>
    <td>6</td>
    <td>El sistema permite crear preguntas de sí o no</td>
  </tr>
<tr>
    <td>Sanchez Mateos</td>
    <td>Francisco Javier</td>
    <td>29</td>
    <td>14</td>
    <td>El sistema permite rellenar un campo por lo que se redirigirá a la votación</td>
</tr>
<tr>
    <td>Lucas Lozano</td>
    <td>Jaime</td>
    <td>27</td>
    <td>17</td>
    <td>El sistema permite crear partidos políticos para añadirlo a la votación</td>
</tr>
<tr>
    <td>Regadera Mejías</td>
    <td>José Francisco</td>
    <td>27</td>
    <td>8</td>
    <td>El sistema tras hacer un tally crea 2 ficheros un txt y un zip</td>
</tr>
</table>

El grupo de trabajo ha optado por la opción de trabajar por parejas. Se han asignado parejas de programadores a las distintas tareas del proyecto, para así dar la posibilidad a los miembros del equipo de recibir ayuda de otro a la hora de realizarlas. 

El reparto se ha hecho de manera equitativa, asignando a cada pareja las tareas que esta consideraba que podía desarrollar mejor, quedando cada tarea a cargo de una pareja distinta. Además, cada miembro del equipo ha de trabajar en 2 tareas, según el reparto, así que la carga de trabajo es igual para cada integrante.

<h3>Descripción del sistema</h3>
El subsistema desarrollado ha sido votaciones. Este subsistema se compone de votaciones y preguntas que un usuario que aparezca en el censo puede votar desde cabina.
Los incrementos añadidos han sido: preguntas con orden, preguntas de sí o no, url personalizable, almacenar tally, political party. Las preguntas con orden pueden crearse y añadirse a la votación. Las preguntas de sí o no se crean como si fuera una pregunta aparte. La url es un campo que debe añadirse al crear la votación para que poder acceder a la votación desde la url elegida. El almacenar tally crea 2 ficheros al ejecutarlo: un fichero txt con el recuento y otro fichero zip que contiene ese txt. Political party te permite crear un partido político para añadirselo a la votación.

<h3>Entorno de desarrollo</h3>
El entorno que hemos usado ha sido el visual code, Xubuntu18.04, subsistema Linux para Windows y virtualbox. Para hacer funcionar el subsistema hay que clonar el repositorio dentro de un directorio vacio, seguidamente deberá crear un entorno virtual de python con el comando:
python -m venv <nombre>
Una vez, hecho esto realizará: source <nombre>/bin/activate
Después deberá dirigirse al directorio donde se encuentre el local_settings.example.py y copiarlo pero con el nombre de local_settings.py: 

<p>ALLOWED_HOSTS = ["*"] </p>


<p>MODULES = [ </p>
	<p>'authentication', </p>
	<p>'base', </p>
	<p>'booth', </p>
	<p>'census', </p>
	<p>'mixnet', </p> 
	<p>'postproc', </p>
	<p>'store', </p> 
	<p>'visualizer', </p>
	<p>'voting', </p> 
<p> ] </p>

<p> APIS = { </p>
	<p> 'authentication': 'http://localhost:8000', </p>
	<p> 'base': 'http://localhost:8000', </p>
	<p> 'booth': 'http://localhost:8000', </p>
	<p> 'census': 'http://localhost:8000', </p> 
	<p> 'mixnet': 'http://localhost:8000', </p>
	<p> 'postproc': 'http://localhost:8000', </p>
	<p> 'store': 'http://localhost:8000', </p> 
	<p> 'visualizer': 'http://localhost:8000', </p>
	<p> 'voting': 'http://localhost:8000', </p>
<p> } </p>

<p> BASEURL = 'http://localhost:8000' </p>

<p> DATABASES = { </p>
	<p>'default': { </p>
    	<p>'ENGINE': 'django.db.backends.postgresql', </p>
    	<p>'NAME': '<Nombre de la base de datos>', </p>
    	<p>'USER': '<Nombre del usuario dueño de la base de datos>', </p>
    	<p>'PASSWORD': '<Contraseña del usuario>', </p>
    	<p>'HOST': 'localhost', </p>
    	<p>'PORT': '5432', </p>
	<p> } </p>
<p>} </p>

<p> # number of bits for the key, all auths should use the same number of bits </p>
<p> KEYBITS = 256 </p>

<p> STATIC_URL = '/static/' </p>

Una vez, hecho el local_settings.py con los cambios pertinentes; se debe hace un ./manage.py migrate y un ./manage.py runserver para correrlo en localhost desde ubuntu. En caso de usar una máquina virtual, el procedimiento es el mismo pero usando al final ./manage.py runserver 0:8000 