- **Usuario**


    - Path genérico: "http://localhost:8080/EntregaArquitectura/api/usuario" 


    - Servicios:
        - /
            - Método POST: crea un usuario especificado.
            - Método GET: devuelve todos los usuarios.


        - /{id}
            - Método PUT: hace un update de los campos de un usuario específico con ese id especificados en el json de la request.
            - Método GET: devuelve el usuario con ese id.


        - /{id}/revisados
            - devuelve los trabajos revisados por el usuario con ese id.


        - /trabajo/{id}
            - devuelve los trabajos enviados por el usuario con ese id.


        - /{id}/trabajos/{tema}
            - devuelve los trabajos de autoria o revisados por el usuario con ese id y con ese tema.


        - /{id}/{from}/{to}
            - devuelve las revisiones hechas por el usuario especificado entre las dos fechas especificadas.

***


- **Revision**


    - Path genérico: "http://localhost:8080/EntregaArquitectura/api/revision" 
    - Servicios:
        - /
            - Método POST: crea la revision especificada en el objeto json de la request.
            - Método GET: devuelve todas las revisiones.

***



- **Tema**

  
    - Path genérico: "http://localhost:8080/EntregaArquitectura/api/tema" 
    - Servicios:
        - /
            - Método POST: crea el tema especificado en el objeto json de la request.
            - Método GET: devuelve todos los temas.


        - /{id} 
            - devuelve el tema con ese id.

***


- **Trabajo**

  
    - Path genérico: "http://localhost:8080/EntregaArquitectura/api/trabajos" 
    - Servicios:
        - /
            - Método POST: crea el trabajo especificado en el objeto json de la request.
            - Método GET: devuelve todos los trabajos.


        - /{id}
            - devuelve el trabajo con ese id.


        - /{id}/trabajos/{tema}
            - devuelve del usuario con ese id, los trabajos que tengan ese tema.