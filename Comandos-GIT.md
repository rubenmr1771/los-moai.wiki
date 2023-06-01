
<h1><center>Comandos de Git</center></h1>
<p><b>Git init</b>: Iniciamos GIT en la carpeta donde está el proyecto.</p><br>
<p><b>Git clone (URL)</b>: Clonamos el repositorio de GITHUB.</p><br>
<p><b>Git add .</b>: Añadimos todos los archivos para el commit.</p><br>
<p><b>Git commit -m "mensaje del commit"</b>: Hacemos un commit</p><br>
<p><b>Git push (origin master)</b>: Subimos al repositorio.</p><br>
<p><b>Git add (archivo)</b>: Añadimos el archivo para el commit.</p><br>
<p><b>Git add --all</b>: Añadimos todos los archivos para el commit omitiendo los nuevos.</p><br>
<p><b>Git add *.txt</b>: Añadimos todos los archivos con una extensión específica.</p><br>
<p><b>Git add docs/*.txt</b>: Añadimos todos los archivos dentro de un directorio con una extensión específica.</p><br>
<p><b>Git add docs/</b>: Añadimos todos los archivos dentro de un directorio.</p><br>
<p><b>Git commit -am "mensaje del commit"</b>: Agregar y cargar en el HEAD los cambios realizados.</p><br>
<p><b>Git commit -a</b>: Muestra los conflictos.</p><br>
<p><b>Git push --tag</b>: Subimos un tag.</p><br>
<p><b>Git log</b>: Muestra los logs de los commits.</p><br>
<p><b>Git log --oneline --stat</b>: Muestra los cambios en los commits.</p><br>
<p><b>Git log --oneline --graph</b>: Muestra gráficos de los commits.</p><br>
<p><b>Git diff</b>: Muestra los cambios realizados a un archivo.</p><br>
<p><b>Git reset HEAD (archivo)</b>: Saca un archivo del commit.</p><br>
<p><b>Git reset --soft HEAD^</b>: Devuelve el último commit que se hizo y pone los cambios en staging.</p><br>
<p><b>Git reset --hard HEAD^</b>: Devuelve el último commit y todos los cambios.</p><br>
<p><b>Git reset --hard HEAD^^</b> Devuelve los 2 últimos commits y todos los cambios.</p><br>
<p><b>Git remote add (origin URL)</b>: Agregar repositorio remoto</p><br>
<p><b>Git remote set-url (origin URL).</b>: Cambiar de remoto.</p><br>
<p><b>Git remote -v</b>: Pra ver cuantos archivos remotos tenemos agregados.</p><br>
<p><b>Git remote show origin</b>: Muestra los branches remotos.</p><br>
<p><b>Git branch (nombre de la rama)</b>: Crea un branch (rama).</p><br>
<p><b>Git branch</b>: Lista los branches.</p><br>
<p><b>Git branch -d (nombre de la rama)</b>: Elimina el branch y lo une al master.</p><br>
<p><b>Git branch -D</b>: Elimina el branch sin preguntar.</p><br>
<p><b>Git tag</b>: Muestar una lista de todos los tag.</p><br>
<p><b>Git tag -a (versión) -m "nombre de la versión"</b>: Crea un nuevo tag.</p><br>
<h2><center>Comando rebase</center></h2>
<p>Con el comando rebase se puede cambiar facilmente una serie de confirmaciones, modificando el historial de tu repositorio.<br>
Editar mensajes de confirmación previos.<br>
Combinar varias confirmaciones en una.<br>
Eliminar o revertir confirmaciones que ya no son necesarias.

<p><b>Git rebase (nombre de la rama)</b>: Une el branch actual con el master, esto no se puede ver como un merge.</p><br>
<p><b>Git rebase pick</b>: Indica que el commit o confirmación del cambio se ha incluido.</p><br>
<p><b>Git rebase reword</b>: Después de su uso, la reorganización se detiene y permite modificar el mensaje del commit.</p><br>
<p><b>Git rebase edit</b>: Permite modificar el commi, agregar o eliminar información de éste.</p><br>
<p><b>Git rebase squash</b>: Permite combinar uno o más commits en uno solo</p><br>
<p><b>Git rebase fixup</b>: Similar al comando squash a diferencia de que el commit que se va a fusionar tiene descartado el mensaje.</p><br>
<p><b>Git rebase exec</b>: Ejecuta los comandos de shell contra un commit.</p><br>
<p><b>Git rebase --continue</b>: Cuando resolvemos los conflictos "--continue" contiúa la secuencia del rebase donde se pausó.</p><br>
<p><b>Git rebase --skip</b>: Omite el conflicto y sigue su camino.</p><br>
<p><b>Git rebase --abort</b>: Devuelve todo al principio del rebase.</p><br>