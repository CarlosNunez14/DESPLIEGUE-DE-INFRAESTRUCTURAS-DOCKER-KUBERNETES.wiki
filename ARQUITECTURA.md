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


![](https://www.google.com/url?sa=i&url=https%3A%2F%2Fjersson.net%2F2019%2F11%2F18%2F3-recursos-para-aprender-docker%2F&psig=AOvVaw2x0Zw1U2lyk4VDuVEQeU2H&ust=1714472099222000&source=images&cd=vfe&opi=89978449&ved=0CBAQjRxqFwoTCOCSwpqY54UDFQAAAAAdAAAAABAE)