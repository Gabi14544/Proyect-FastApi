# DOCKER 
## ¿Que es Docker?
Lo que hace docker es empaquetar una aplicacion para que funcione en todos los dispositivos, de la misma manera,
funciona mediante imagenes y contenedores de docker.

Docker funciona mediante imagenes y  contenedores.Una imagen es la es el paquete del cual se va a crear un contenedor,incluye archivos  de una aplicacion , dependencias, configuracion inicial,etc.

Un contenedor seria una instancia creada a partir de esa imagen , en POO  la `imagen` seria la clase con los atributos
y el `contenedor` seria el objeto que contiene esa clase.

Teniendo en cuenta lo anterior , clave aclarar que una imagen es de solo lectura, esto quiere decir que no ejecuta nada, lo que ejecuta 
esa imagen es el contenedor , se podria decir.Con una sola imagen se pueden crear muchos contenedores.


## Nginx
Se es un servidor web proxy inverso , lo que hace es que escucha al navegador , toma la peticion supongamos al puerto https://127.0.0.0:8000 y lo que hace es que no expone el backend,
otra ventaja es que con nignx puede seleccionarce que puertos escucha , esto centraliza los puertos los cual es mas seguro.
Ejemplo:

### Levanta el Servidor por asi decirlo
  `docker run -d --name prueba -p 127.0.0.1:8080:80 nginx:stable-alpine` 

### Verificar el estado del servidor
  `docler ps` 

### Descripcion de Comandos
`docker run`: Crea un contenedor nuevo y lo arranca.
`-d`: Deja el contenedor funcionando en Segundo plano , esto es para que se ejecute en paralelo
`--name`: Le agrega un nombre al contenedor , en este caso `prueba`.
`nginx:stable-alpine`: Esta es la Imagen y la variable del contenedor desde esta imagen se crea el contenedor.La variable de la Imagen seria `stable-alpine`, es una variante de la imagen `nginx`.
`-p 127.0.0.1:8080:80`:Esta seria el puerto de entreda desde el navegador y el puerto de nginx, el puerto `8080` es el puerto en el cual el navegador envia la peticion y el `80` es el puerto en el cual escucha nginx.El `-p` le indica a docker que publique un puerto.


### Eliminar un Contenedor
En este caso voy a eliminar el contenedor llamado prueba2, pero el problema es que el contenedor se esta ejecutando por lo que deberia terminar el proceso. Para poder eliminarlo correctamente.
para detener el funcionamiento del contenedor se hace con el siguiente comando:
  `docker stop prueba2`
Este comando termina el proceso.Una vez terminado el proceso puedo eliminar el contenedor con el siguiente comando:
  `docker rm prueba2`

## Controlar un Contenedor
`docker run`: Crea un nuevo contenedor.

`docker stop prueba2`: Pausa un Contenedor.

`docker rm prueba2`: Elimina un Contenedor.
 
`docker ps`: Lista los contenedores que estan en ejecucion.

`docker ps -a`: Lista todos los contenedores incluso lo que no estan siendo ejecuados.

`docker start prueba2`: Inicia  el contenedor detenido.

`docker restart prueba2`: Reinicia el contenedor, quiza por algun fallo o para probar algo,etc.

`docker logs prueba2 --tail 10`: Muestra los logs del proceso y si incluyo --tail ,le puedo indicar cuantos logs quiero ver , en este caso 10. Esto sirve para debugear,etc.

`docker stats --no-stream prueba`: Basicamente muestra el estado del contenedor

`docker inspect prueba`: Me da informacion detallada del contenedor en formato json

`docker exec -it prueba sh`:Este comando lo que hace es abrir una terminal sh dentro de un contenedor lo cual me permite ejecutar comandos de bash dentro de esta, tener en cuenta que no todas la imagenes lo permiten lo que significa que se puede limitar.

## Crear una Imagen propia
Para crear una imagen debo crear un archivo dockerfile y un .dockerignore , este archivo tiene el mismo funcionamiento que .gitignore , sirve para que la imagen no contenga el entorno virtual , el pycache ,etc cosas inecesarias que arian de la imagen muy grande incecesariamente.

`FROM python:3.12-slim` :FROM indica que imagen va a usar , en este caso es python:3.12 la vercion recortada(slim) sin herramientas incecesarias ya que viene solo lo fundamental para ejecutarla.

`COPY --from=ghcr.io/astral-sh/uv:latest /uv /uvx /bin/` :`COPY --from` es una forma moderna, en lugar de descargar uv utilizando un instalador de paquetes , lo que hace aca es buscar una imagen uv creada por Astra que es liviana y viene con todo instalado, es mas rapido y mejor.

`WORKDIR /app` :Crea una carpeta dentro del contenedor llamada app , todo lo que venga debajo de esto se movera a esa carpeta.

`COPY pyproject.toml uv.lock ./`:COPY lo que hace es copiar archivos desde mi computadora,desde ahi al contenedor,copiaria lo que hay en `pyproject.toml`.La barra al final ./ hace referencia a la carpeta raiz creada anteriormente , en este caso /app.
 
`RUN uv sync --frozen --no-dev`: RUN ejecuta un comando mientras se construye la imagen,`uv sync` lee pyproject.toml e instala las dependencias del proyecto, `--frozen` le indica a uv que no intente actualizar las verciones , si no que instale lo que dice `uv.lock` , `--no-dev` le dice a uv que no instale herramientas de desarollo como `pytest`ya que estas no se usan en produccion.

`COPY . .` :Copia todo el codigo y el proyecto desde la raiz y lo copia a la carpeta /app que se encuentra dentro del contenedor.Si no cree el .dockerignore y le agregue lo que no quiero que suba , lo subira todo ,es importante crear el .dockerignore.

`EXPOSE 8000`: Es puramente informativo para quien lea el dockerfile , indica en que puerto esta escuchando el contenedor.

`CMD ["uv", "run", "fastapi", "run", "main.py", "--host", "0.0.0.0", "--port", "8000"]`:Este comando se ejecuta por defecto cuando el contenedor arranca , si no le indico nada , hara esto.

`ENV`:
`USER`: Para dar privilegios por lo que entendi

## Construir la Imagen
Para construir una imagen ,lo primero que tengo que hacer es ejecutar el siguiente comando:
    `docker build -t proyecto-1:1.0.0 .` 
`docker build` inicia la cosntruccion de la imagen, `-t` me permite asignar un nombre y una etiqueta a la imagen , en este caso seria `proyecto:1.0.0`,la etiqueta no influye en nada , se puee usar o no. y al  final del comando tendria que adjuntar la carpeta en el cual se encuentra el proyecto , el dockerfile, para que docker sepa como consruirla , en este caso se encuenta en la carpeta proyecto , por lo que ponindo un punto . ya indica la carpeta

`docker image` :Mustra las imagenes que e creado 

`docker image histoy proyecto-2:1.0`:Este comando mustra el historial por asi decirlo de la creacion de las Imagenes,que se reutilizo y cuando se creo

## Editar el archivo del contenedor y verlo en tiempo real sin la necesidad de crear otra imagen cuando modifique el codigo, se hace con el siguiente comando

`docker run -d --name contenedor-2 -p 127.0.0.0:4500:8000 --mount "type=bind,source=${PWD},target=/app/public,readonly" proyecto-2:1.0`

Explicacion:la clave esta en `--mount` que lo que hace es abrir una conexion entre mi carpeta personal y la carpeta dentro del contenedor:
    type=bind :indica que va a conectar la ruta de mi computadora.
    source=${pwd} :Indica cual es la ruta de mi proyecto, pwd mustra la ruta de mi proyecto se podria decir
    target=/app/public :Señala la ubicacion de la carpeta (WORKDIR) de mi proyecto dentro del contenedor
    readonly: Indica que el contenedor puede leer esa carpeta pero no modificarla, esto dentro del contenedor, no fuera.

docker rm -f contenedor-2
##Otra manera de usarlo , en mi caso este si me funciono , ya que uso fastapi este es el indicado

docker run -d \
  --name contenedor-2 \
  -p 127.0.0.1:4500:8000 \
  -e WATCHFILES_FORCE_POLLING=true \ #Este comando hace que el contenedor tenga cuenta los cambios en el disco sin esperar a que el sistema operativo le avise si hay un cambio
  -v "$(pwd)":/app \ #Conecta mi direccion actual con la carpeta /app dentro del contenedor
  -v /app/.venv \
  proyecto-2:1.0 \
  /app/.venv/bin/fastapi dev main.py --host 0.0.0.0 --port 8000
Los cambios de este contenedor son especificos de este contenedor no de la imagen , la imagen contiene la app anterior sin todos los camnbios, para que esos
cambios se apliquen y que lo pueden usar tengo que actualizar la imagen.

## Como conservar los datos con docker:Cuando se crea un programa que ejecuta determinadas acciones , estas duran mientras el programa dure , no tienen memoria 
por lo cual si yo reinicio el contenedor este borra los datos y se empieza desde cero, para que los datos se guarden debo usar bases de datos , en este caso una 
posgreSQL

`docker network create contenedor_red_1` #Crea una red , esto se usa para conectar distintos contenedores.
`docker volume create contenedor_datos` #

## Con todo esto creo que ya tengo el conosimeiento necesario de docker como para un proyecto de mi portafolio , en caso de que necesite algo nuevo lo consultare.


