Nuestro proyecto también cuenta con un microservicio implementado en Java SpringBoot, el mismo era parte de los requerimientos del trabajo práctico y se nos pedía diseñar la funcionalidad de obtener todos los trabajos enviados por un determinado autor, este servicio podrá ser accedido con la siguiente url:

**http://localhost:8080/usuarios/trabajo/{id}**

Para el despliegue del mismo servicio, se deberá importar la carpeta **MicroserviceSisCac/** en un proyecto aparte, ya que la misma se encuentra dentro de la carpeta del proyecto entero (así evitamos tener dos repositorios para la entrega).

Para correrlo basta con correr el archivo **MicroApiApplication.java** y luego probar alguna de las dos url habilitadas para el microservicio:

**http://localhost:8080/usuarios/trabajo/{id}**

**http://localhost:8080/usuarios/{id}**

