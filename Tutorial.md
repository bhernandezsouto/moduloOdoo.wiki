### # Preparacion:
### # Abriremos la maquina virtual con Odoo.
### # Con el programa PuTTY (en caso de no tenerlo dejo el link de descarga http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html, recomendable descargar el .exe) estableceremos la conexion con 192.168.0.25 y se nos abrira la consola
### # Inicien con usuario root y su contraseña 
### # Nos posicionamos en la carpeta de Odoo con el siguiente comando: cd /opt/odoo
### # Iniciamos Odoo con el siguiente comando: ./odoo.py
### # En el NetBeans crearemos un nuevo proyecto PHPAplications ponemos el nombre del proyecto y avanzamos, en la siguiente ventana cambiaremos la opción “Run As” a Remote Web Site (FTP, SFTP); y en la opción de RemoteConnection si no la tenemos crearemos una coneccion para conectar con la maquina virtual con Odoo, le damos “add” y nos pedirá el nombre de la coneccion puede ser cualquiera y en la opción connectionType cambiaremos a SFTP, una vez creada tenemos que poner la dirección ip a la que vamos a conectar (192.168.0.25), usuario de admin y contraseña y en Initial Directory pondremos la siguiente ruta: “/opt/odoo/addons” y hemos terminado de crear la conexión la seleccionamos para nuestro proyecto y luego tenemos que cambiar el Upload Directory en la ventana de la creación del nuevo proyecto, pondremos /openacademy
### # Ahora eliminamos los archivos que están en la capeta SourseFiles.
### # Tutorial Para hacer un Módulo
### # Volveremos a abrir otra consola. Abriendo PuTTY nuevamente y estableciendo la conexión con la ip que usamos antes, ponemos usuario root y contraseña; nos ubicamos en la caperta odoo con el siguiente comando: /opt/odoo y utilizaremos el comando odoo.py scaffold openacademy addons
### # En el proyecto de NetBeans hacemos click derecho en SourceFiles y le damos Upload, nos saldrá una ventana y tenemos que seleccionar todo lo que esta en esa carpeta le damos aceptar y tendremos todos los archivos de base de un módulo
### # Definemos un “New Data Model” en el archivo /models/models.py incluiremos el codigo
### # # class Course(models.Model):
### # #     _name = 'openacademy.course'

### # #     name = fields.Char(string="Title", required=True)
### # #     description = fields.Text()
### # Definiremos una Demostration Data en el archivo /demo/demo.xml podremos el siguiente condigo;
### #      <data>
### #         <record model="openacademy.course" id="course0">
### #             <field name="name">Course 0</field>
### #             <field name="description">Course 0's description

### # Can have multiple lines
### #             </field>
### #         </record>
### #         <record model="openacademy.course" id="course1">
### #             <field name="name">Course 1</field>
### #             <!-- no description for this one -->
### #         </record>
### #         <record model="openacademy.course" id="course2">
### #             <field name="name">Course 2</field>
### #             <field name="description">Course 2's description</field>
### #         </record>
### #     </data>
