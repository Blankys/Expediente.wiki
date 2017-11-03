# Indicaciones Previas #

Tenemos por defecto una rama remota master (rama principal) que se utilizará para mantener una versión estable del sistema, por lo que no se trabajará directamente en la rama remota master.

Por lo que se ha creado la rama remota *desarrollo* para que cada miembro del equipo del proyecto "Expediente" agregue frecuentemente sus commits con el progreso de su trabajo y cada vez que se llegue a un punto estable del proyecto, la rama remota desarrollo se fusionará con la rama remota master. Con este flujo de trabajo se pretende mantener una versión funcional del sistema en la rama remota master.

Uno de los beneficios de este flujo de trabajo es por si ocurre algún imprevisto, contratiempo, error, cualquier situación que pueda suceder con el avance del proyecto o sobre alguna de las ramas remotas del repositorio; tendremos la seguridad de recuperar el sistema desde la rama remota master porque mantendrá una versión estable y funcional del sistema (como un back-up)... por lo que también será de utilidad por si no se alcanza a completar las asignaciones o el desarrollo del proyecto, se tiene la seguridad que al menos hay una versión funcional del sistema que se puede entregar porque se conserva en la rama remota master.

Otras de las razones por la que se creó la rama remota desarrollo, es porque todos los miembros del equipo será responsable de mantener actualizado y estable (solo actualizar con código completo y funcional) la versión del sistema en la rama remota desarrollo y no depender de ningún otro miembro del equipo para la integración de actualizaciones. Lo que conlleva a que cada miembro del equipo tendrá que resolver conflictos de versionamiento  que puedan ocasionarse sin tener que dejarle esa carga a un solo miembro del equipo, dando la oportunidad de que cada quien pueda concentrarse en sus asignaciones sin interrupciones.

Por lo tanto no importa la infinidad de ramas locales que cada miembro tenga en su repositorio local, **sólo habrá que respetar subir los commits únicamente a la rama remota desarrollo.**

La rama remota master se irá actualizando periódicamente con las actualizaciones de la rama remota desarrollo en alguno de los siguientes casos:
* Si la versión del sistema en la rama remota desarrollo es estable.
* Después de haber completado por ejemplo un módulo, un requerimiento, etc. y sean funcionales.
* Otros.

## Pasos para Trabajar, Descargar, Actualizar y Subir Cambios de Código ##
### Flujo Normal ###
1) Crear una nueva ***rama local*** a partir de la rama remota ***desarrollo*** del repositorio QLINICSEARCH local.

`git checkout -b desarrollo -f origin/desarrollo`

2) Trabajar en el código de "Expediente" ***sobre la rama local*** seleccionada que se creó en el paso `1`.

3) Después de terminar de trabajar en el código de "Expediente", guardar los cambios agregando los archivos que se desean incluir al ***commit*** y luego crear el commit.

`git add <ruta completa, nombre y extensión de archivo>`

`git commit -m “<comentario descriptivo que explique brevemente el porqué del cambio>”`

4) Limpiar cambios que no se incluirán en el commit.

`git checkout -- . && git clean -fd`

5) Verificar que se guardó el cambio.

`gitk`

6) ***Descargar los últimos cambios*** en la rama desarrollo del ***repositorio "Expediente" remoto*** a la rama desarrollo del ***repositorio "Expediente" local***.

`git fetch origin refs/heads/desarrollo:refs/remotes/origin/desarrollo`

7) Actualizar los cambios de la rama desarrollo del repositorio "Expediente" local a la rama local que se creó en el paso `1`.

`git rebase origin/desarrollo`

En caso que de ***error de conflicto*** al querer actualizar la rama local, seguir los pasos de [Flujo Alternativo](https://gitlab.com/Blankys/QLINICSEARCH/wikis/Flujo-de-Trabajo#flujo-alternativo).

8) ***Subir los cambios*** de la rama desarrollo del repositorio "Expediente" local a la rama desarrollo del repositorio "Expediente" remoto.

`git push origin HEAD:refs/heads/desarrollo`

9) Verificar que el cambio (commit) que se acaba de subir (push) al repositorio "Expediente" remoto, aparezca en el ***historial de confirmaciones de GitLab***.

10) Repetir los pasos del `2` al `9`.

### Flujo Alternativo ###
7.1) Arreglar manualmente el conflicto. Eliminar las ***líneas que agrego Git*** y guardar los cambios del archivo con conflicto.

7.2) Actualizar el commit.

 `git commit -a --amend -m “<comentario descriptivo que explique brevemente el porqué del cambio>”`

`git rebase --continue`

7.3. Continuar con el paso `8`.


# [Recomendaciones](http://www.cristalab.com/tutoriales/buenas-practicas-para-el-uso-de-git-y-github-c112872l/) #

* Registro de cambios: un commit puede tener cientos de cambios o solo un cambio. Lo ideal es crear cambios granulares para que otros desarrolladores puedan entender los cambios que se han realizado, y si algo sale mal pueda ser revertido con facilidad.

* Hacer commits con más frecuencias: realizar esto conlleva a una mayor información para todo el grupo de trabajo sobre los cambios que se han realizado, de esta manera se evitan conflictos a la hora de mezclar los cambios.

* Revisar el código antes de hacer un commit: con esto evitamos rehacer un commit o hacer commits adicionales innecesarios.

* Evitar commits con códigos a la mitad: enviar a un repositorio un commit con métodos o funciones no terminadas es un error que hay que evitarse; hay que compartir código completo.

* Escribir buenos mensajes en los commits: un mensaje ideal sería de un máximo de 72 caracteres que responda las siguientes preguntas: ¿Cuál fue el motivo para el cambio? ¿En qué difiere del código anterior?
