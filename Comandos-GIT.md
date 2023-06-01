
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
<h2><center>Comandos Git</center></h2>
<p><b>Git checkout -b (nombre de la rama)</b>: Crear la rama y moverse a ella al mismo tiempo.</p><br>
<p><b>Git checkout --(file)</b>: Quita del HEAD un archivo y le pone el estado de no trabajado.</p><br>
<p><b>Git status</b>: Lista un estado actual del repositorio con lista de archivos modificados o agregados.</p><br>
<p><b>Git branch -a</b>: Enumera todas las ramas del repositorio local.</p><br>
<p><b>Git pull origin (nombre de la rama)</b>: Busca los cambios nuevos y actualiza el repositorio.</p><br>
<p><b>Git checkout (nombre de la rama)</b>: Cambiar de rama.</p><br>
<p><b>Git merge (nombre de la rama)</b>: Une el branch actual con el especificado.</p><br>
<p><b>Git rm</b>: Borrar un archivo del repositorio.</p><br>
<p><b>Git fetch</b>: Verifica cambios en el repositorio online con el local.</p><br>
<p><b>Git remote add upstream (URL)</b>: Descargar remote de un fork.</p><br>
<p><b>Git fetch upstream</b>: Merge con master de un fork</p><br>
<p><b>Git checkout --.</b>: Reconstruir el trabajo como estaba antes.también reconstruye los directorios borrados por error a los que se les está dando seguimiento.</p><br>
<p><b>Git branch -m master main</b>: Cambiar el nombre de la rama "master" a "main".</p><br>
<p><b>Git add *.html</b>: Pra juntar todos los cambios hechos en los archivos "html".</p><br>
<p><b>Git (nombre de la carpeta)/*.(extensión)</b>: Añadir los archivos de una extensión determinada dentro de una carpeta.</p><br>
<p><b>Git add (nombre de la carpeta)</b>: Añadir todo lo que está dentro de una carpeta.</p><br>
<p><b>Git status --short</b>: Para ver solo las modificaciones.</p><br>
<p><b>Git config --global alias.(alias) (comando al que queremos crear el alias)</b>: Para crear un alias</p><br>
<p><b>Git alias</b>: Muestra los alias.</p><br>
<p><b>Git lost</b>: Muestra todos los objetos que se han 'perdido'.</p><br>
<p><b>Git broken</b>: Muestra todos los objetos que se han 'soltado' y no son alcanzables.</p><br>
<p><b>Git last</b>: Mostrar el último commit.</p><br>
<p><b>Git lg</b>: Muestra el log en formato gráfico.</p><br>
<p><b>Git lgc</b>: Muestra el log en formato gráfico con colores.</p><br>
<p><b>Git lgb</b>: Muestra el log en formato gráfico con colores y ramas.</p><br>
<p><b>Git pusho</b>: Hacer un push de master a origin.</p><br>
<p><b>Git config --global unset alias.(abreviatura del alias)</b>: Para borrar un alias.</p><br>
<p><b>Git commit -am "mensaje del commit"</b>: Añadir una modificación y hacer un commit.</p><br>
<p><b>Git commit --amend -m "mensaje del commit"</b>: Para arreglar algo mal escrito en el último commit.</p><br>
<p><b>Git tag (nombre del tag)</b>: Crear un tag.</p><br>
<p><b>Git tag -d (nombre del tag)</b>: Borrar el tag.</p><br>
<p><b>Git tag -a (nombre del tag) (número del hash) -m "mensaje del commit"</b>: Ponerle un tag a un commit anterior.</p><br>
<p><b>Git show (nombre del tag)</b>: Para ver más información de un "tag" específico.</p><br>
<h2><center>Comando stash</center></h2>
<p>El comando "stash" se puede usar sin necesidad de crear una rama o hacer un commit. Almacena temporalmente los cambios que hayas hecho en tu código y que no has hecho commit para que puedas trabajar en otra cosa.</p><br>
<p><b>Git stash </b>: Guarda los cambios temporalmente en memoria cuando no quieres hacer un commit aun.</p><br>
<p><b>Git stash save "mensaje"</b>: Guarda un stash con mensaje.</p><br>
<p><b>Git stash list</b>: Muestra  la lista de cambios temporales.</p><br>
<p><b>Git stash pop</b>: Trae de vuelta los cambios que habíamos guardado en el último stash.</p><br>
<p><b>Git stash apply stash@{n}</b>: Trae el stash que necesites con indicar su número dentro de las llaves.</p><br>
<p><b>Git stash drop (nombre del stash)</b>: borra el último stash.</p><br>
<p><b>Git stash clear</b>: Borra todos los stash.</p><br>
<p><b>Git stash show -p "nombre del stash"</b>: Para ver que cambios hay en un stash.</p><br>
<p><b>Git stash pop "nombre del stash"</b>: Para aplicar los cambios en un stash específico.</p><br>
<p><b>Git stash list --stat</b>: Para ver aun más información de los stash.</p><br>