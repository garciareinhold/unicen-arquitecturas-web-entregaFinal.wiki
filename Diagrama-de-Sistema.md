A continuación presentamos el diagrama de sistema junto con una descripción detallada del mismo.
***

<p align="center">
  <img  src="https://github.com/garciareinhold/unicen-arquitecturas-web-entregaFinal/blob/master/images-wiki/DiagramaSistema.png">
</p>

## Descripción del sistema 

### Librerías

#### Jersey v.2.25.1

Framework open-source para desarrollar servicios web REST en Java, provee soporte para JAX-RS, está conformado de los siguientes componentes:

-  **Core Server:** servicios rest basados en anotaciones (jersey-core, jersey-server).
-  **Core Client:** nos ayuda en la comunicación con los servicios rest (jersey-client).
-  **JACKSON** para comunicaciones basadas en lenguaje JSON.

#### Hibernate v.5.2.10.Final

Nos brinda asistencia para el mapeo objeto-relacional de atributos entre una base de datos relacional y el modelo de objetos-entidades de nuestro sistema. Todo esto a través de anotaciones en los beans de las entidades.


#### Driver MySql v.5.1.39

Es el sistema gestor de la base de datos relacional, implementando la API de Java Database Connection.


### Archivos de configuración

#### web.xml

Descriptor de despliegue, componente de aplicaciones J2EE que describe como se despliega nuestra aplicacion web:

- Nombre del servlet.
- Servlet container.
- Package donde se encuentran los controllers de las entidades.
- Mapeo del servlet, en nuestro caso /api/


#### persistence.xml

Nos brinda la capacidad de manejar el Entity Manager, es decir, las clases que serán persistidas, especificar el proveedor de la persistencia, en este caso Hibernate, el nombre de la misma, y la creación de la base de datos especificando el driver de MySQL.


#### pom.xml
Maven, nuestro manejador de dependencias utiliza un Project Object Model (POM) para describir el proyecto de software a construir, sus dependencias de otros módulos y componentes externos, aquí especificamos las librerias/frameworks a utilizar: 

1. Junit
2. MySQL
3. Jackson
4. Jersey


## Flujo-Funcionamiento del sistema

Cuando el cliente hace la consulta a nuestra api a través de los Endpoints que reservamos para cada uno de los servicios sobre los recursos, Jersey se encarga de mapear el controlador con la solicitud, a través de las anotaciones en los controladores de cada entidad. 

Luego, el controlador sencillamente se comunica con el servicio de la entidad correspondiente, es decir, su DAO. En esta capa se ejecutan sentencias JPQL para abstraernos de la capa de la implementación de la base de datos y hacer consultas a la misma con un modelo de objetos.

Retornando la información, el flujo termina armando la response correspondiente a la request del usuario, sea exitosa o no. Se arma el JSON de respuesta junto con su status y es devuelto al usuario.

**Algunos ejemplos de los response de los métodos:**

- 200 OK. Respuesta estándar para peticiones correctas.
- 201 Created. La petición ha sido completada y ha resultado en la creación de un nuevo recurso.
- 404 Not Found. Recurso no encontrado. Se utiliza cuando el servidor web no encuentra la página o recurso solicitado.
- 500 Internal Server Error. Es un código comúnmente emitido por aplicaciones empotradas en servidores web, mismas que generan contenido dinámicamente, por ejemplo aplicaciones montadas en IIS o Tomcat, cuando se encuentran con situaciones de error ajenas a la naturaleza del servidor web.

**Para dar un ejemplo sigamos la secuencia:**

1. Se decide obtener los trabajos de un usuario.
2. La URL:"http://localhost:8080/EntregaArquitectura/api/usuario/trabajos/{id}" 
3. El endpoint:"/usuario/trabajos/{id}" (a través del método correspondiente en el SistemaCACIC)
4. El controller de Usuario es llamado por Jersey y ejecuta la función getTrabajosByUsuario con el id del usuario como parámetro.
5. Se llama al DAO de la entidad Usuario, más especificamente a findTrabajosByUser, que recibe el mismo id como parámetro.
6. El DAO de Usuario a través del entity manager ejecuta la consulta JPQL y retorna el resultado.
7. Así mismo el controller de Usuario lo retorna al SistemaCacic que arma la response con el objeto JSON y el status de la misma.

