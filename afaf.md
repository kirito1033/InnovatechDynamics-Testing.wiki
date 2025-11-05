Requisitos del Sistema
Sistema Operativo: Debian 11, 12 o posterior (estable)

Procesador: CPU de 64 bits

Memoria RAM: Mínimo 2 GB (recomendado 4 GB o más)

Permisos: Usuario con permisos sudo

Paso 1: Actualizar el sistema
bash
sudo apt update
sudo apt upgrade -y
Paso 2: Instalar Docker Engine
2.1 Instalar dependencias
bash
sudo apt install apt-transport-https ca-certificates curl software-properties-common gnupg lsb-release -y
2.2 Añadir el repositorio oficial de Docker
bash
curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/debian $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
2.3 Instalar Docker
bash
sudo apt install docker-ce docker-ce-cli containerd.io -y
Paso 3: Verificar la instalación
bash
docker --version
# Salida esperada:
# Docker version 24.x.x, build xxxxxxx
Paso 4: Habilitar y arrancar el servicio de Docker
bash
sudo systemctl enable docker
sudo systemctl start docker
Paso 5: Permitir usar Docker sin sudo (opcional y recomendado)
bash
sudo usermod -aG docker $USER
# Cierra la sesión y vuelve a ingresar para aplicar el cambio
Paso 6: Probar Docker con un contenedor de ejemplo
bash
docker run hello-world
Salida esperada:

text
Hello from Docker!
This message shows that your installation appears to be working correctly.
Paso 7: Comandos Básicos de Docker
7.1 Gestión de Imágenes
bash
# Descargar una imagen:
docker pull nginx

# Listar imágenes descargadas:
docker images

# Buscar imágenes en Docker Hub:
docker search ubuntu

# Eliminar una imagen:
docker rmi nombre_imagen
7.2 Gestión de Contenedores
bash
# Crear y ejecutar un contenedor:
docker run -d -p 8080:80 nginx

# Listar contenedores activos:
docker ps

# Listar todos los contenedores (incluidos los detenidos):
docker ps -a

# Detener un contenedor:
docker stop id_contenedor

# Iniciar un contenedor detenido:
docker start id_contenedor

# Reiniciar un contenedor:
docker restart id_contenedor

# Eliminar un contenedor:
docker rm id_contenedor

# Ver logs de un contenedor:
docker logs id_contenedor

# Acceder a un contenedor (shell interactiva):
docker exec -it id_contenedor bash
7.3 Limpieza del sistema
bash
# Eliminar contenedores detenidos:
docker container prune

# Eliminar imágenes no utilizadas:
docker image prune

# Limpieza completa (contenedores, imágenes, redes, volúmenes no usados):
docker system prune -a
Paso 8: Crear tu Primera Aplicación con Docker (Node.js)
8.1 Crear la estructura del proyecto
bash
mkdir mi-primera-app-docker
cd mi-primera-app-docker
8.2 Inicializar proyecto Node.js
bash
npm init -y
npm install express
8.3 Crear el archivo principal index.js
js
const express = require('express');
const app = express();
const PORT = 3000;

app.get('/', (req, res) => res.send('¡Hola desde Docker en Linux Debian! 🐳'));

app.get('/api/info', (req, res) => {
  res.json({
    mensaje: 'Mi primera aplicación con Docker en Debian',
    version: '1.0.0',
    fecha: new Date()
  });
});

app.listen(PORT, '0.0.0.0', () => {
  console.log(`Servidor corriendo en http://localhost:${PORT}`);
});
8.4 Crear .dockerignore
text
node_modules
npm-debug.log
.env
.git
.gitignore
README.md
8.5 Crear Dockerfile
text
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .

EXPOSE 3000

CMD ["node", "index.js"]
8.6 Verificar la estructura del proyecto
text
mi-primera-app-docker/
├── node_modules/
├── .dockerignore
├── Dockerfile
├── index.js
├── package.json
└── package-lock.json
8.7 Construir la imagen
bash
docker build -t mi-aplicacion:v1 .
8.8 Ejecutar el contenedor
bash
docker run -d -p 3000:3000 --name mi-app mi-aplicacion:v1
8.9 Verificar que el contenedor está corriendo
bash
docker ps
Salidas esperadas:

text
CONTAINER ID   IMAGE              COMMAND           STATUS         PORTS                    NAMES
xxxxxxx        mi-aplicacion:v1   "node index.js"   Up 5 seconds   0.0.0.0:3000->3000/tcp   mi-app
8.10 Probar la aplicación
Abre tu navegador en:

text
http://localhost:3000
Y la API:

text
http://localhost:3000/api/info
Paso 9: Ver los logs y administrar el contenedor
Ver logs
bash
docker logs mi-app
Detener el contenedor
bash
docker stop mi-app
Iniciar el contenedor
bash
docker start mi-app
Reiniciar el contenedor
bash
docker restart mi-app
Eliminar el contenedor
bash
docker stop mi-app
docker rm mi-app
Eliminar la imagen
bash
docker rmi mi-aplicacion:v1
Acceder a la shell del contenedor
bash
docker exec -it mi-app sh
Solución de Problemas Comunes
Problema 1: "Permission denied" al usar Docker sin sudo

Solución: Añade tu usuario al grupo docker y reinicia sesión:

bash
sudo usermod -aG docker $USER
Problema 2: Docker no inicia como servicio

Solución:

bash
sudo systemctl start docker
sudo systemctl enable docker
Problema 3: "Cannot connect to Docker daemon"

Solución: Verifica que Docker esté iniciado con:

bash
sudo systemctl status docker
Recursos Adicionales
[Documentación oficial de Docker](https://docs.docker.com/)

[Docker Hub](https://hub.docker.com/)

[Documentación oficial de Debian](https://www.debian.org/doc/)

[Node.js](https://nodejs.org/)