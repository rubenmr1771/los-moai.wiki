
<h1><center>Comandos Terraform</center></h1>
<p><b>Terraform help</b>: Pedir ayuda sobre los comandos.</p><br>
<p><b>Terraform (comando) help</b>: Pedir ayuda sobre un comando en concreto.</p><br>
<p><b>Terraform -version</b>: Mostrar la versión de Terraform</p><br>
<p><b>Terraform init</b>: Inicialización del directorio de trabajo.</p><br>
<p><b>Terraform init -get-plugins=false</b>: Inicializa el directorio y descarga los proveedores.</p><br>
<p><b>Terraform init -verify-plugins=false</b>: Inicializa el directorio pero no descarga los proveedores.</p><br>
<h2><center>Comandos Get</center></h2>
<p><b>Terraform get</b>: Descarga y actualiza los módulos mencionados en el módulo raiz</p><br>
<p><b>Terraform get -update =true</b>: Los módulos ya descargados se comprobarán en busca de actualizaciones y se actualizarán.</p><br>
<h2><center>Comandos de aprovisionamiento de infraestructura</center></h2>
<p><b>Terraform plan</b>: Crea un plan de ejecución</p><br>
<p><b>Terraform plan -destroy</b>: Muestra un plan de destrucción</p><br>
<p><b>Terraform apply</b>: Ejecuta los cambios en el entorno real.</p><br>
<p><b>Terraform apply -target</b>: Aplica/despliega los cambios sólo en el recurso objetivo</p><br>
<p><b>Terraform destroy -target</b>: Destruye sólo el recurso objetivo y sus dependencias.</p><br>
<p><b>Terraform refresh</b>: Reconcilia el estado del archivo de estado terraform con los recursos del mundo real.</p><br>
<p><b>Terraform providers</b>: Obtiene información de los proveedores usando la configuración actual.</p>>br>
<h2><center>Comandos de Workspaces</center></h2>
<p><b>Terraform workspaces new</b>: Crea un nuevo espcio de trabajo y lo selcciona.</p><br>
<p><b>Terraform workspaces select</b>: Selecciona un espacio de trabajo existente.</p><br>
<p><b>Terraform workspaces list</b>: Lista los espacios de trabajo existentes.</p><br>
<p><b>Terraform workspaces show</b>: Muestra el nombre del espacio de trabajo actual.</p><br>
<p><b>Terraform workspaces delete</b>: Elimina un espacio de trabajo vacio.</p><br>
<h2><center>Comandos de formato y validación</center></h2>
<p><b>Terraform fmt</b>: Código de formato según la norma canóniga HCL.</p><br>
<p><b>Terraform validate</b>: Valida la sintaxis de los archivos de configuración.</p><br>
<h2><center>Comandos de inspección de infraestructura</center>.</h2>
<p><b>Terraform graph</b>: Crea un gráfico de recursos que enumera todos los recursos de la configuración y sus dependencias.</p><br>
<p><b>Terraform output</b>: Enumera todas las salidas del módulo raiz.</p><br>
<p><b>Terraform output instance_public_ip</b>: Lista solo la salida especificada.</p><br>
<p><b>Terraform output -json</b>: Lista todas las salidas en formato JSON.</p><br>
<p><b>Terraform show</b>: Proporciona una salida legible para las personas a partir de un archivo de estado o de plan.</p><br>
<h2><center>Comandos de importación</center></h2>
<p><b>Terraformimport aws_instance.foo i-abed1234</b>: Importa una instancia de AWS i-abed1234 en el recurso AWS_instance llamado foo.</p><br>
<h2><center>Comandos de manipulación de estado</center></h2>
<p><b>Terraform state list</b>: Lista todos los recursos en el archivo de estado.</p><br>
<p><b>Terraform state list aws_instance.my_ec2</b>: Sólo lista el recurso con el nombre dado.</p><br>
<p><b>Terraform state mv</b>: Mueve un elemento en el archivo de estado.</p><br>
<p><b>Terraform state rm</b>: Elimina elementos del archivo de estado.</p><br>
<p><b>Terraform state pull</b>: Extrae del estado actual y lo envía a stdout.</p><br>
<p><b>Terraform state push</b>: Actualiza el estadio remoto desde un archivo de estadolocal.</p><br>
<p><b>Terraform state show aws_instance.my_ec2</b>: Muestra los atributos de un solo recurso.</p><br>
<h2><center>Comandos misceláneos</center></h2>
<p><b>Echo "1+5" | terraform console</b>: Muestra el resultado esperado de una expresión como salida.</p><br>
<p><b>Terraform taint aws_instance.my_ec2</b>: Marca un recurso gestionado por Terraform como contaminado, lo que obliga a destruirlo y volver a crearlo en la siguiente aplicación.</p><br>
<p><b>Terraform untaint aws_instance.my_ec2</b>: Desmarca un recurso gestionado por Terraform como contaminado.</p><br>
<p><b>Terraform force-unlock LOCK_ID</b>: Elimina el bloqueo del estado de la configuración actual.</p><br>
<p><b>Terraform login</b>: Obtiene y guarda un token de API para Terraform Cloud.</p><br>
<p><b>Terraform logout</b>: Elimina las credenciales almacenadas por Terraform login.</p><br>