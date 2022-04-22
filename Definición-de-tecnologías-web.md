Aralí Mata, 
Laurie Diego, 
Santiago Arzaga, 
Angel Corrales, 
Isaac García

## Editores

Frontend 

VS Code

Backend 

VS Code

Tomando en cuenta la experiencia del equipo de desarrollo con este editor, así como las extensiones con las que cuenta para trabajar con Flutter, el kit de desarrollo de software que utilizaremos; consideramos VS Code el editor de código más adecuado para el proyecto.

---

## Base de datos

MySQL en Azure

Debido a la simplicidad de la base de datos diseñada, así como el análisis de los datos requeridos para el desarrollo de ambas aplicaciones web y móvil, consideramos MySQL la opción que va más acorde con lo que buscamos lograr y la experiencia del equipo de desarrollo.

---

## Framework

Frontend 

Flutter

Ya que el objetivo es desarrollar tanto una aplicación web, como una móvil para IOS y Android, Flutter es una excelente opción por la posibilidad de desarrollar para estas plataformas con un el mismo código, así como permitir la visualización de cambios durante la ejecución. Cabe mencionar que más que un framework es un kit de desarrollo de software. Aunque no tenemos experiencia con esta herramienta, decidimos que sería útil aprender una que nos permita desarrollar para las 3 plataformas al mismo tiempo.

Backend 

Django

Por el desconocimiento de la tecnología en este rubro, ya que existe una comunidad y repositorios que avalan este framework en Python para desarrollar API’s que concuerdan con el kit de desarrollo de sowftware Flutter que utilizaremos y la conexión de la base de datos.

---

## Servidor

Frontend

Máquina virtual Azure

Backend

Máquina virtual Azure

La base de datos será implementada en Azure, por lo que utilizar el mismo servicio como servidor resulta conveniente, aparte de que tenemos la opción de usar las herramientas proporcionadas por Azure para estudiantes.

---

## Lenguajes

Frontend

Dart

Usaremos Dart ya que es el lenguaje de programación que se utiliza en Flutter y permite desarrollar a la vez en las 3 plataformas idealmente deseadas.

Backend

Python

Usaremos Python ya que es un lenguaje que se presta mucho para trabajar con data frames y grandes cantidades de datos, también cuenta con librería útiles para el tipo de trabajo que usaremos. Aparte, el equipo ya tiene experiencia trabajando con este lenguaje de programación. 

---

## Cloud

Azure

Usaremos Azure para tener consistencia en el diseño, usando los beneficios de estudiante que tiene la plataform

---

## Librerías

Conectar Backend→Database 

Django REST Framework

Leer XLSX (Excel) 

Pandas

Esta biblioteca de Python permite la lectura de los archivos xlsx para formar datasets que nos permitirán obtener los datos que deseamos.

Crear PDFs

1 opción de: ReportLab,pdfrw,PyPDF2 / PyPDF4,PDFMiner (Por definir)

Existen varias opciones para crear PDFs que funcionan bien con Python, la que usemos será determinada al momento de estar trabajando, dependiendo de las especificaciones que nos dé el socio formador para los archivos. (Creo que lo podemos poner así porque son varias opciones, no sé qué piensen) Se me hace bien.

[https://realpython.com/creating-modifying-pdf/](https://realpython.com/creating-modifying-pdf/)

[https://www.blog.pythonlibrary.org/2021/09/28/python-101-how-to-generate-a-pdf/](https://www.blog.pythonlibrary.org/2021/09/28/python-101-how-to-generate-a-pdf/)

Conectar Frontend→Backend 

Django REST Framework 

[https://medium.com/app-dev-community/flutter-connect-with-django-rest-api-9c2a594cf161](https://medium.com/app-dev-community/flutter-connect-with-django-rest-api-9c2a594cf161)

Usaremos este framework ya que junta las tecnologías que tenemos definidas anteriormente.

---

## Librería UI

Flutter UI→[https://flutterui.design/](https://flutterui.design/)

Usaremos varios elementos de esta librería, ya que no requerimos pntallas muy elaboradas.

---

## Ventajas y Desventajas

### **Flutter**

Ventajas:
* Popularidad creciente
* Curva de aprendizaje relativamente sencilla
* Comunidad activa
* Utiliza Dart, un lenguaje de programación optimizado para creacion de aplicaciones

Desventajas:
* El conjunto de herramientas y librerias son limitadas 
* El soporte a funcionalidades de iOS deja que desear
* Tamaños de archivos grandes
* Tecnologia relativamente nueva

### **Django**

Ventajas:
* Cuenta con muchas funcionalidades incluidas
* Versátil y escalable
* Segura
* Basado en Python, un lenguaje con el cual estamos familiarizados

Desventajas:
* No es adecuado para proyectos pequeños
* No puede manejar multiples requests
* Muchas funcionalidades son dificiles de aprender
* Falta de convenciones definidas

### **Dart**

Ventajas:
* Se puede utilizar en aplicaciones web, servidores, aplicaciones de consola y aplicaciones móviles
* Programación estructurada y flexible
* Lenguaje familiar y fácil de aprender
* Lenguaje basado en clases e interfaces o POO

Desventajas:
* Relativamente nuevo para los programadores
* Los materiales de aprendizaje no están ampliamente disponibles en comparación con JavaScript.

### **Azure**

Ventajas:
* Seguro
* Alta disponibilidad
* Escalable
* Permite usar cualquier framework o herramienta necesaria
* Permite automatizar tareas tediosas

Desventajas:
* Requiere conocimiento considerable para administrarlo correctamente
* No existe una alternativa local (Offline) en caso de que se necesite
* Curva de aprendizaje considerable