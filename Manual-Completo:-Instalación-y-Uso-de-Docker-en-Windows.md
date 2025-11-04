## **Requisitos del Sistema**

Antes de instalar Docker Desktop en Windows, verifica que cumples con los siguientes requisitos:

- **Sistema Operativo**: Windows 10 versión 22H2 (build 19045) o Windows 11 Home, Pro, Enterprise o Education
- **Procesador**: CPU de 64 bits con SLAT (traducción de direcciones de segundo nivel)
- **Memoria RAM**: Mínimo 4 GB (recomendado 8 GB o más)
- **Virtualización**: Debe estar habilitada en la BIOS
- **WSL 2**: Subsistema de Windows para Linux versión 2 instalado y configurado

---

## **Paso 1: Habilitar WSL 2 (Subsistema de Windows para Linux)**

WSL 2 es fundamental para Docker Desktop en Windows, ya que proporciona el motor Linux necesario para ejecutar contenedores.

### **1.1 Verificar si WSL está instalado**

Abre **PowerShell** como administrador (botón derecho en el menú Inicio → PowerShell → Ejecutar como administrador) y ejecuta:

```powershell
wsl --version
```

Si aparece información de la versión, WSL ya está instalado. Si no, continúa con el siguiente paso.

### **1.2 Instalar o actualizar WSL**

En PowerShell como administrador, ejecuta:

```powershell
wsl --install
```

O si ya lo tienes instalado pero necesitas actualizarlo:

```powershell
wsl --update
```

Esto instalará WSL 2 y una distribución de Linux (Ubuntu por defecto).

### **1.3 Configurar tu distribución Linux**

Después de la instalación, se te pedirá:
- Un **nombre de usuario** (sin espacios, en minúsculas)
- Una **contraseña** (no se mostrará mientras la escribes)

Guarda estos datos, los necesitarás más adelante.

### **1.4 Verificar que usas WSL 2**

Confirma que tu distribución usa WSL 2:

```powershell
wsl -l -v
```

Si aparece "VERSION 1", cámbialo a versión 2:

```powershell
wsl --set-version Ubuntu 2
```

Reemplaza "Ubuntu" por el nombre de tu distribución si es diferente.

---

## **Paso 2: Descargar Docker Desktop**

1. Ve a la página oficial de Docker Desktop: https://www.docker.com/products/docker-desktop

2. Haz clic en **"Download for Windows"**

3. Espera a que se descargue el archivo `Docker Desktop Installer.exe`

---

## **Paso 3: Instalar Docker Desktop**

### **3.1 Instalación interactiva (recomendada)**

1. Haz doble clic en el archivo **Docker Desktop Installer.exe** descargado

2. Durante la instalación, asegúrate de marcar la opción:
   -  **"Use WSL 2 instead of Hyper-V"** (Usar WSL 2 en lugar de Hyper-V)

3. Sigue las instrucciones del asistente de instalación y acepta los permisos cuando se soliciten

4. Cuando termine la instalación, haz clic en **"Close"**

5. **Reinicia tu computadora** para completar la instalación

### **3.2 Instalación desde línea de comandos (alternativa)**

Si prefieres instalar desde PowerShell como administrador:

```powershell
Start-Process 'Docker Desktop Installer.exe' -Wait install
```

O desde el símbolo del sistema (CMD):

```cmd
start /w "" "Docker Desktop Installer.exe" install
```

---

## **Paso 4: Configurar Docker Desktop**

### **4.1 Iniciar Docker Desktop**

1. Busca **"Docker Desktop"** en el menú Inicio de Windows y ábrelo

2. La primera vez te pedirá aceptar los términos de servicio

3. Puedes seguir el tutorial interactivo o saltarlo

### **4.2 Configurar integración con WSL 2**

1. Haz clic en el **icono de Docker** en la barra de tareas (área de notificaciones)

2. Selecciona **Settings** (Configuración)

3. Ve a **General** y verifica que esté marcada:
   -  **"Use the WSL 2 based engine"** (Usar el motor basado en WSL 2)

4. Ve a **Resources → WSL Integration**

5. Activa la integración para tu distribución de Linux (Ubuntu, Debian, etc.):
   -  Marca tu distribución instalada

6. Haz clic en **"Apply & Restart"**

---

## **Paso 5: Verificar la Instalación**

### **5.1 Verificar versión de Docker**

Abre **PowerShell** o tu distribución de Linux (Ubuntu) y ejecuta:

```bash
docker --version
```

Deberías ver algo como:
```
Docker version 24.0.7, build afdd53b
```

### **5.2 Probar Docker con un contenedor de prueba**

Ejecuta el siguiente comando:

```bash
docker run hello-world
```

Si todo está bien, verás un mensaje de confirmación que indica que Docker está funcionando correctamente.

Salida esperada:
```
Hello from Docker!
This message shows that your installation appears to be working correctly.
```

---

## **Paso 6: Comandos Básicos de Docker**

Ahora que Docker está instalado, aquí están los comandos esenciales que necesitas conocer.

### **6.1 Gestión de imágenes**

```bash
# Descargar una imagen desde Docker Hub
docker pull nginx

# Listar imágenes descargadas
docker images

# Buscar imágenes en Docker Hub
docker search ubuntu

# Eliminar una imagen
docker rmi nombre_imagen
```

### **6.2 Gestión de contenedores**

```bash
# Crear y ejecutar un contenedor
docker run -d -p 8080:80 nginx

# Listar contenedores en ejecución
docker ps

# Listar todos los contenedores (incluidos los detenidos)
docker ps -a

# Detener un contenedor
docker stop id_contenedor

# Iniciar un contenedor detenido
docker start id_contenedor

# Reiniciar un contenedor
docker restart id_contenedor

# Eliminar un contenedor
docker rm id_contenedor

# Ver logs de un contenedor
docker logs id_contenedor

# Acceder a un contenedor en ejecución
docker exec -it id_contenedor bash
```

### **6.3 Limpieza del sistema**

```bash
# Eliminar contenedores detenidos
docker container prune

# Eliminar imágenes no utilizadas
docker image prune

# Limpieza completa (contenedores, imágenes, redes, volúmenes no usados)
docker system prune -a
```

---

## **Paso 7: Crear tu Primera Aplicación con Docker**

## **Paso 1: Crear la estructura del proyecto**

Abre una terminal (PowerShell, CMD o tu distribución de Linux en WSL)

Crea una carpeta para tu proyecto y entra en ella:

```bash
mkdir mi-primera-app-docker
cd mi-primera-app-docker
```

---

## **Paso 2: Crear la aplicación Node.js**

### **2.1 Inicializar el proyecto Node.js**

Ejecuta el siguiente comando para crear el archivo `package.json`:

```bash
npm init -y
```

Esto creará un archivo `package.json` con la configuración básica.

### **2.2 Instalar Express (framework web)**

Instala Express para crear un servidor web simple:

```bash
npm install express
```

Esto creará la carpeta `node_modules` y el archivo `package-lock.json`.

### **2.3 Crear el archivo principal `index.js`**

Crea un archivo llamado `index.js` en la raíz del proyecto con el siguiente contenido:

```javascript
const express = require('express');
const app = express();
const PORT = 3000;

// Ruta principal
app.get('/', (req, res) => {
  res.send('¡Hola desde Docker! 🐳');
});

// Ruta adicional
app.get('/api/info', (req, res) => {
  res.json({
    mensaje: 'Mi primera aplicación con Docker',
    version: '1.0.0',
    fecha: new Date()
  });
});

// Iniciar servidor
app.listen(PORT, '0.0.0.0', () => {
  console.log(`Servidor corriendo en http://localhost:${PORT}`);
});
```

**Guarda el archivo.**

---

## **Paso 3: Crear el archivo `.dockerignore`**

Este archivo le dice a Docker qué archivos **NO** copiar al contenedor (similar a `.gitignore`).

Crea un archivo llamado `.dockerignore` en la raíz del proyecto con este contenido:

```
node_modules
npm-debug.log
.env
.git
.gitignore
README.md
```

Esto evita copiar archivos innecesarios como `node_modules` (que se instalarán dentro del contenedor).

---

## **Paso 4: Crear el Dockerfile**

Crea un archivo llamado `Dockerfile` (sin extensión, exactamente con ese nombre) en la raíz del proyecto:

```dockerfile
# Usar una imagen base de Node.js
FROM node:18-alpine

# Establecer directorio de trabajo
WORKDIR /app

# Copiar archivos de dependencias
COPY package*.json ./

# Instalar dependencias
RUN npm install

# Copiar el resto del código
COPY . .

# Exponer el puerto
EXPOSE 3000

# Comando para ejecutar la aplicación
CMD ["node", "index.js"]
```

### **Explicación línea por línea:**

- `FROM node:18-alpine`: Usa una imagen base de Node.js versión 18 (Alpine es una versión ligera de Linux)
- `WORKDIR /app`: Crea y establece `/app` como directorio de trabajo dentro del contenedor
- `COPY package*.json ./`: Copia `package.json` y `package-lock.json` al contenedor
- `RUN npm install`: Instala las dependencias de Node.js dentro del contenedor
- `COPY . .`: Copia todo el código restante al contenedor
- `EXPOSE 3000`: Informa que el contenedor escuchará en el puerto 3000
- `CMD ["node", "index.js"]`: Comando que se ejecuta cuando inicia el contenedor

---

## **Paso 5: Verificar la estructura del proyecto**

Tu proyecto debería tener esta estructura:

```
mi-primera-app-docker/
├── node_modules/
├── .dockerignore
├── Dockerfile
├── index.js
├── package.json
└── package-lock.json
```

---

## **Paso 6: Construir la imagen Docker**

Ahora construye la imagen Docker con el siguiente comando (asegúrate de estar en la carpeta del proyecto):

```bash
docker build -t mi-aplicacion:v1 .
```

### **Explicación:**

- `docker build`: Comando para construir una imagen
- `-t mi-aplicacion:v1`: Asigna un nombre (`mi-aplicacion`) y una etiqueta de versión (`v1`) a la imagen
- `.`: Indica que el Dockerfile está en el directorio actual

### **Salida esperada:**

Verás algo como esto mientras Docker construye la imagen:

```
[+] Building 15.3s (10/10) FINISHED
 => [internal] load build definition from Dockerfile
 => => transferring dockerfile: 298B
 => [internal] load .dockerignore
 => [1/5] FROM docker.io/library/node:18-alpine
 => [2/5] WORKDIR /app
 => [3/5] COPY package*.json ./
 => [4/5] RUN npm install
 => [5/5] COPY . .
 => exporting to image
 => => naming to docker.io/library/mi-aplicacion:v1
```

### **Verificar que la imagen se creó:**

```bash
docker images
```

Deberías ver tu imagen `mi-aplicacion` en la lista.

---

## **Paso 7: Ejecutar el contenedor**

Ahora ejecuta el contenedor basado en la imagen que acabas de crear:

```bash
docker run -d -p 3000:3000 --name mi-app mi-aplicacion:v1
```

### **Explicación:**

- `docker run`: Crea y ejecuta un contenedor
- `-d`: Ejecuta el contenedor en segundo plano (modo "detached")
- `-p 3000:3000`: Mapea el puerto 3000 de tu computadora al puerto 3000 del contenedor
- `--name mi-app`: Asigna el nombre "mi-app" al contenedor
- `mi-aplicacion:v1`: Usa la imagen que creaste

### **Salida esperada:**

Verás un ID largo del contenedor, algo como:

```
a7f8d9e6c4b3a1f2e8d7c6b5a4f3e2d1
```

### **Verificar que el contenedor está corriendo:**

```bash
docker ps
```

Deberías ver algo como:

```
CONTAINER ID   IMAGE              COMMAND           STATUS         PORTS                    NAMES
a7f8d9e6c4b3   mi-aplicacion:v1   "node index.js"   Up 5 seconds   0.0.0.0:3000->3000/tcp   mi-app
```

---

## **Paso 8: Probar la aplicación**

Abre tu navegador y ve a:

```
http://localhost:3000
```

Deberías ver el mensaje: **"¡Hola desde Docker! 🐳"**

También prueba la ruta de la API:

```
http://localhost:3000/api/info
```

Verás una respuesta JSON con información de tu aplicación.

---

## **Paso 9: Ver los logs del contenedor**

Para ver los logs de tu aplicación:

```bash
docker logs mi-app
```

Deberías ver:

```
Servidor corriendo en http://localhost:3000
```

---

## **Paso 10: Administrar el contenedor**

### **Detener el contenedor:**

```bash
docker stop mi-app
```

### **Iniciar el contenedor nuevamente:**

```bash
docker start mi-app
```

### **Reiniciar el contenedor:**

```bash
docker restart mi-app
```

### **Eliminar el contenedor (debe estar detenido):**

```bash
docker stop mi-app
docker rm mi-app
```

### **Eliminar la imagen:**

```bash
docker rmi mi-aplicacion:v1
```

---

## **Paso 11 (Opcional): Ejecutar el contenedor en modo interactivo**

Si quieres ver los logs en tiempo real, ejecuta el contenedor sin `-d`:

```bash
docker run -p 3000:3000 --name mi-app-interactivo mi-aplicacion:v1
```

Verás los logs directamente en la terminal. Presiona `Ctrl + C` para detenerlo.

---

## **Paso 12 (Opcional): Acceder al contenedor**

Si quieres explorar dentro del contenedor:

```bash
docker exec -it mi-app sh
```

Esto te dará acceso a la shell del contenedor. Puedes explorar los archivos:

```bash
ls
cat index.js
exit
```

---

## **Resumen de comandos en orden**

```bash
# 1. Crear carpeta del proyecto
mkdir mi-primera-app-docker
cd mi-primera-app-docker

# 2. Inicializar Node.js
npm init -y
npm install express

# 3. Crear archivos index.js, Dockerfile y .dockerignore
# (usando tu editor de código)

# 4. Construir la imagen
docker build -t mi-aplicacion:v1 .

# 5. Ejecutar el contenedor
docker run -d -p 3000:3000 --name mi-app mi-aplicacion:v1

# 6. Ver contenedores en ejecución
docker ps

# 7. Ver logs
docker logs mi-app

# 8. Detener contenedor
docker stop mi-app

# 9. Eliminar contenedor
docker rm mi-app

# 10. Eliminar imagen
docker rmi mi-aplicacion:v1
```
---

## **Solución de Problemas Comunes**

### **Problema 1: "WSL 2 installation is incomplete"**
**Solución**: Actualiza WSL ejecutando `wsl --update` en PowerShell como administrador.

### **Problema 2: Docker Desktop no inicia**
**Solución**: 
- Verifica que la virtualización esté habilitada en la BIOS
- Reinicia el servicio de Docker desde la aplicación o ejecuta `wsl --shutdown` y vuelve a abrir Docker Desktop

### **Problema 3: "Cannot connect to Docker daemon"**
**Solución**: Asegúrate de que Docker Desktop esté en ejecución y que la integración con WSL 2 esté habilitada.

### **Problema 4: Permisos en contenedores**
**Solución**: Añade tu usuario al grupo docker-users:
1. Abre "Computer Management" como administrador
2. Ve a Local Users and Groups → Groups → docker-users
3. Añade tu usuario
4. Cierra sesión y vuelve a iniciarla

---

## **Recursos Adicionales**

- **Documentación oficial de Docker**: https://docs.docker.com/
- **Docker Hub** (repositorio de imágenes): https://hub.docker.com/
- **Documentación de WSL**: https://learn.microsoft.com/es-es/windows/wsl/

---