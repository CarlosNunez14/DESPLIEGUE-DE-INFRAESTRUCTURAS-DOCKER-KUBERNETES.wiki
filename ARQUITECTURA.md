ARQUITECTURA

Docker usa una arquitectura cliente-servidor. El cliente de Docker habla con el demonio de
Docker que hace el trabajo de crear, correr y distribuir los contenedores. Ambos pueden 
ejecutarse en el mismo sistema, o se puede conectar un cliente a un demonio Docker remoto. El 
cliente Docker y el demonio se comunican vía sockets o a través de una RESTfull API.

Explicamos un poco por orden la arquitectura o funcionamiento de Docker:

El cliente de Docker (Docker Client) es la principal interfaz de usuario para Docker. Él acepta 
comandos del usuario y se comunica con el demonio Docker. El demonio Docker (Docker 
Engine) corre en una máquina anfitriona (host). El usuario no interactúa directamente con el 
demonio, en su lugar lo hace a través del cliente Docker.

![](https://jersson.net/wp-content/uploads/2019/11/docker-architecture.jpg?w=758)
