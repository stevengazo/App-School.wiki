# Bienvenido a la documentación de Escuelita Hispanoamericana!!!

Este es un proyecto desarollado para fines didacticos. Si deseas usarlo o realizar modificaciones sientete libre de realizar un Fork del proyecto.

#Autores del Proyecto
* Nelsi Aguilar
* Susan Rojas
* Genesis Perez
* Steven Gazo

## Descripción del Proyecto
Proyecto del curso del Programación III de la Universidad Hispanoamericana, de la carrera de Ingeniería Informática. El proyecto consiste en un sistema web para la administración de una escuela y/o colegio. Este sistema esta basado en un patrón de diseño MVC. Los modulos creados según los criterios del proyecto son los siguientes:

* Módulo de Administración
* Módulo de Alumnos
* Módulo de Profesores
* Modulo de Padres

Adicionalmente, se trabajos la administración de los siguientes elementos dentro del mismo:

* Gestión de Notas
* Gestión de Asignaturas
* Gestión de Horarios
* Gestión de Ausencias

Este proyecto presenta la implementación de varias tecnologias, para cual se detallarán más adelante.

## Objectivo del proyecto

Construir un sistema web funcional, basado en un modelo MVC, en conjunto con tecnologias open source para la creación de un sistema administrativo para  gestión de una escuela o colegio.

***

## Técnologias usadas y lenguajes de Programación
En el proyecto se realizó bajo un patrón de diseño MVC para la gestión basica del acceso al controlador y el login. Para la gestión interna de los usuarios y demás modulos, se utilizo un API  (web service) el cual administra el CRUD Básico del proyecto.
 
* **API (Web Service)** este se construyó utilizando como base PHP como lenguaje de programación.

* **Controllers** este utiliza PHP como lenguaje de programación, en conjunto con smarty para las vistas.

* **Frontend** se construyó utilizando, plantillas de Smarty, javascript para la logica, bootstrap en el apartado grafico  y html. Para tareas de retorno e inserción de datos se uso Jquery a nivel básico para la ejecución por medio de AJAX. Las respuestas del Servidor se dan por medio de JSON y elementos HTML, según la necesidad del proyecto.

* **Base de datos** la base de datos corresponde a un modelo relacional, usando MySQL.

* **Entorno desarrollo y pruebas** el stack usado para el proyecto corresponde a XAMPP.

### Nota de implementación (versión de desarrollo)
*El proyecto existente usa liberiass como Jquery, Bootstrap 5, un motor MySQl y Smarty.* Adicionalmente el proyecto solamente posee una versión de desarrollo( la versión de producción no ha sido implementada). La mayoria de estos elementos se llaman por referencia o se encuentra instalados de forma local en el proyecto. Para lograr una instancia del mismo deberá seguir los siguientes pasos:
1. Instalar Xampp para el uso de Apache y MySQL o bien tenerlo previamente instalado en el entorno de ejecución.
2. Construcción del modelo de la base de datos e inserción de la información de la base de datos en el archivo conexion.php
3. Descarga e inserción de las liberias de Smarty en la carpeta /libs , el cual podra encontrar en este [enlace a la web del proyecto](https://www.smarty.net/)

# Imagenes del Proyecto
A continuación se ilustra el estado del proyecto

![Screenshot (8)](https://user-images.githubusercontent.com/43178863/186553982-77c3914f-bedb-49b6-bea7-d13ca9bad3b6.png)
![Screenshot (9)](https://user-images.githubusercontent.com/43178863/186553985-f3ab38c7-dcdb-4af0-bc33-3fc362f3c500.png)
![Screenshot (10)](https://user-images.githubusercontent.com/43178863/186553986-aa794eea-150b-4241-a50a-464a703d5ad9.png)
![Screenshot (11)](https://user-images.githubusercontent.com/43178863/186553988-00ad9692-5b28-414f-86f5-40a36a401252.png)
![Screenshot (12)](https://user-images.githubusercontent.com/43178863/186553990-5b060279-cdc1-4c47-925d-af910bd7b327.png)
![Screenshot (13)](https://user-images.githubusercontent.com/43178863/186553992-c50be901-7299-4c5a-8b94-212dca6adf0d.png)
![Screenshot (14)](https://user-images.githubusercontent.com/43178863/186553993-2e87d7a0-ecad-441c-b26e-1ed5cd620d19.png)
