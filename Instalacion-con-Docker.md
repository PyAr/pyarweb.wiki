### Via [Docker](http://docker.com)

1. Instalar [docker-compose](https://docs.docker.com/compose/install/) de la manera recomendada
   para tu sistema operativo. 


2. Hacé un fork y cloná el proyecto localmente.


3. Inicializá la base de datos.

        $ docker-compose run --rm web ./initialize.sh


4. Levantá los servicios

        $ docker-compose up -d

¡Listo! Visitá la dirección [`http://localhost:8000`](http://localhost:8000) para ver el sitio.


De ahora en más, para ejecutar comandos dentro del container debés precederlos con `docker-compose run web`.
Por ejemplo, para entrar en el shell de django, ejecutá:

        $ docker-compose run --rm web python3 manage.py shell

También podés ejecutar `docker-compose run web bash` y directamente *pasarte* a la consola bash del
contenedor

5. Ejecutar tests. 

Siempre antes de hacer push probá tus tests y valida pep8 ejecutando:

        $ docker-compose run --rm web flake8
        $ docker-compose run --rm web python3 manage.py shell