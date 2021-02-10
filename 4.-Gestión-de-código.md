
Estructura de commits
========================================

El formato utilizado en los mensajes de los commits será:

* **Type**: grupo de cambios al que pertenece el commit. Puede ser de varios tipos:
    * **Fix**: correción de un error
    * **Feature**: nueva funcionalidad en el sistema o refactorización del código
    * **Doc**: cambios en la documentación
    * **Test**: creación o actualización de tests
 
 * **Subject**: asunto concreto del commit. Se debe utilizar el participio
 * **Issue**: campo opcional. Incidencia a la que hace referencia.
 * **Body**: descripción del contenido del commit. Formato libre. Se debe utilizar la tercera en pretérito perfecto


Estructura de ramas
========================================

Para cada issue hemos creado sus ramas correspondientes para subir el código. Una vez ha sido probado y comprobando que funciona como debería, se hace un merge a la rama develop en la que se comprueba que todas las issues funcionan bien juntas sin conflictos. Cuando todas las issues estén en develop se hará un merge a master