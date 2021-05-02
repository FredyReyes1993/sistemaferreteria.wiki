Welcome to the sistemaferreteria wiki!

Controlador de versiones

Al iniciar un proyecto es necesario establecer una herramienta que nos permita el manejo de versiones, que tenga la capacidad de registrar cambios, recuperación de versiones. Por lo tanto se utiliza el software Git; permitiendo la solución de los posibles problemas de codificación dentro del proceso de desarrollo, cuenta con las características de crear un repositorio local para luego almacenarlo en el repositorio nube Github (remote add origin)  al cual pueden tener acceso los demás miembros del equipo y ellos a la vez pueden crear ramas (branch) del proyecto para apoyar al desarrollo de la aplicación, actualizando el repositorio uniéndolo a la rama principal con la rama creada por algún miembro del equipo (merge).

Sistema de control de versiones distribuido
El sistema de control más recomendable porque eliminan los errores que provocan la utilización de los otros sistemas de control, debido a que los miembros del equipo de desarrollo pueden realizar una copia exacta del servido (control de versiones) hacia su repositorio local. Representa una gran ventaja ya que si el servidor local es borrado accidentalmente los usuarios contienen una copia exacta además permite restarurar versiones anteriores.

Plan de Pruebas Unitarias.

Las pruebas unitarias permitirán al desarrollador re factorizar el código y así tener la garantía de que el sistema sigue funcionando a lo estipulado. Para ello se realizarán casos de prueba para todas las funciones y métodos, lo que se busca es que cada vez que un cambio genere un error, sea más fácil identificarlo y arreglarlo óptimamente.
Se pretende que el código final sea de calidad y tenga una mejora al realizar las pruebas unitarias, de manera que obtengamos un código final limpio y de óptima calidad. 
Para nuestro Plan de Pruebas Unitarias se implementarán las pruebas unitarias que utilizaremos a través de la herramienta JUnit, siendo esta un conjunto de bibliotecas que nos ayudará a producir las pruebas unitarias desde la aplicación JAVA, que es en donde se está generando el código para nuestro sistema de Ferretería. 
  
Plan de Pruebas Integrales

Las pruebas integrales del sistema se aplicarán luego de haber realizado cada prueba unitaria esto con el objetivo de probar los métodos que fueron aplicados durante el desarrollo del mismo. 
De no existir errores o problemas en el código y así también haber finalizado con éxito las pruebas unitarias, seguiremos al test de pruebas integrales, esto con el fin de estar seguros de que no se produce ningún tipo de problema al momento de combina los elementos unitarios. 
El motivo principal de esto es que las revisiones conjuntas de los diferentes elementos estén acordes al objetivo inicial de nuestro sistema. Con esto, se realizará una comprobación para asegurarnos que todo esté funcionando de manera eficiente y óptima en el sistema.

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





