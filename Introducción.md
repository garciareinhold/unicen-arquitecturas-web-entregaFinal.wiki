<h1 align="center">Introducción</h1>

En la siguiente documentación nos proponemos a desarrollar la descripcion de los requerimientos del sistema del Congreso Argentino de Ciencias de la Computación, asi como también la explicacion de la arquitectura con la cual desarrollamos el mismo.

Se nos ha brindado un marco en la consigna el cual describia el ambiente con el cual teniamos que desarrollar el sistema. Éste último constaba de un proyecto backend en Java, el IDE JavaEE y en dicho ambiente se integraron las tecnologias necesarias para el desarrollo del sistema, como lo fueron Apache Derby, Hibernate, Jersey entre otras y las librerias y herramientas de soporte como Maven para manejar las dependencias, Git para el versionado de código y JUnit para el test de unidad de las funcionalidades del sistema. 


El objetivo general del programa es poder realizar diferentes consultas a través de diferentes endpoints creados para su finalidad, utilizando los verbos que son parte del protocolo HTTP (get, post, put, delete). Creamos un CRUD básicamente para solicitar recursos, en este caso, sobre un sistema armado como ejemplo al congreso realizado en la universidad CACIC.
No nos vamos a detener a explicar detalladamente la lógica con la que funciona el sistema, pero si mencionamos a continuación los aspectos principales con una breve descripción del contenido y estructura.
       El sistema gestiona usuarios con diferentes roles, en este caso, “autores” y “evaluadores expertos o evaluadores generales”, que depende el caso si tienen conocimientos determinados. A su vez hay una estructura de trabajos que los evaluadores tendrán la capacidad de corregir. Dentro de los distintos tipos de trabajos están los resúmenes, artículos y poster. 
