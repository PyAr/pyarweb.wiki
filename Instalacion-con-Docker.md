### Via [Docker](http://docker.com) (No soportada por el momento):

1. Instalar [docker-compose](https://docs.docker.com/compose/install/) de la manera recomendada
   para tu sistema operativo. 


2. Hacé un fork y cloná el proyecto localmente.


2. Construir la imágen para la aplicación. Esto bajará e instalará todas las dependencias dentro
   de un contenedor, sin modificar el equipo anfitrión:

        $ cd path/to/pyarweb
        $ docker-compose build

3. Inicializá la base de datos.

        $ docker-compose run web ./initialize.sh


4. Levantá los servicios

        $ docker-compose up -d

¡Listo! Visitá la dirección [`http://localhost:8000`](http://localhost:8000) para ver el sitio.
Un usuario administrador `admin` con password `admin` ya debería estar cargado.

De ahora en más, para ejecutar comandos dentro del container debés precederlos con `docker-compose run web`.
Por ejemplo, para entrar en el shell de django, ejecutá:

        $ docker-compose run web python3 manage.py shell

También podés ejecutar `docker-compose run web bash` y directamente *pasarte* a la consola bash del
contenedor
