Welcome to the sistemaferreteria wiki!

Controlador de versiones

Al iniciar un proyecto es necesario establecer una herramienta que nos permita el manejo de versiones, que tenga la capacidad de registrar cambios, recuperación de versiones. Por lo tanto se utiliza el software Git; permitiendo la solución de los posibles problemas de codificación dentro del proceso de desarrollo, cuenta con las características de crear un repositorio local para luego almacenarlo en el repositorio nube Github (remote add origin)  al cual pueden tener acceso los demás miembros del equipo y ellos a la vez pueden crear ramas (branch) del proyecto para apoyar al desarrollo de la aplicación, actualizando el repositorio uniéndolo a la rama principal con la rama creada por algún miembro del equipo (merge).

Sistema de control de versiones distribuido
El sistema de control más recomendable porque eliminan los errores que provocan la utilización de los otros sistemas de control, debido a que los miembros del equipo de desarrollo pueden realizar una copia exacta del servido (control de versiones) hacia su repositorio local. Representa una gran ventaja ya que si el servidor local es borrado accidentalmente los usuarios contienen una copia exacta además permite restarurar versiones anteriores.


1 Componentes del sistema
-	Bootstrap
 
-	HTML 
 
-	Java
 
-	JavaScript
 
Manejo de Errores

Se pretende proporcionar de una forma más fácil y óptima para que los usuarios finales nos informen de posibles errores que surjan dentro del sistema de Ferretería a nuestro equipo de desarrollo y que así se nos dificulte menos el poder modificar y mejorar nuestro sistema a través del tiempo.


 Reportes
Con los reportes se espera tener detalles de las actividades realizadas en cada uno de los módulos y de los movimientos que se generan en ellos, los reportes son generados para que se pueda sintetizar de forma práctica la información, obteniendo datos que servirán para tomar decisiones y así realizar un mejor trabajo en las acciones futuras.

Definir la herramienta de versionamiento (ej. git, subversion)
Sistema de control de versiones distribuido

Git es la herramienta más utilizada por la facilidad, eficiencia, confiabilidad del manejo de versiones de proyectos, proporciona las herramientas necesarias para la gestión de ramas, permite la fusión de ramas, gestión distribuida.

Es la aplicación de entonos que nos brinda la simulación de una terminal para tener acceso a las ejecuciones a través de comando de Git. Es un paquete bastante amplio conteniendo Bash, SSH y SCP que permiten la creación de repositorios. Se utilizan los principales comandos:
Crea un repositorio vacío en una carpeta especifica
git init
Permite añadir un archivo en especifico
git add “nombre de archivo”
Agrega todos los archivos 
git add .
Confirmar los cambios, su utiliza el comando commit que permite colocarle una breve descripción.
git commit –am “descripcion”
Revertir el commit lo que esta encerrado entre comilla es el identificador
git revert “identificador” 
Subir los archivos por medio de ramas al servido remoto 
git push origin “nombre de la rama”
Muestra los estados de la rama
git status

Definir repositorio, seguimiento de documentación (wiki)
 Es servicio de repositorio basado en la nube que aloja los sistemas de control de versiones, permite realizar cambios en proyectos compartidos con los miembros del equipo.





