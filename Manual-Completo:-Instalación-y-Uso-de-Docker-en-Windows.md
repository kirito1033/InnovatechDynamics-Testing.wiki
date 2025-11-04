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

### **7.1 Crear un Dockerfile**

Crea un archivo llamado `Dockerfile` (sin extensión) en tu proyecto:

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

### **7.2 Construir la imagen**

```bash
docker build -t mi-aplicacion:v1 .
```

### **7.3 Ejecutar el contenedor**

```bash
docker run -d -p 3000:3000 --name mi-app mi-aplicacion:v1
```

Ahora tu aplicación estará disponible en `http://localhost:3000`.

---

## **Paso 8: Usar Docker Compose (Multi-contenedores)**

Docker Compose permite gestionar múltiples contenedores. Crea un archivo `docker-compose.yml`:

```yaml
version: '3.8'
services:
  web:
    image: nginx
    ports:
      - "8080:80"
  
  db:
    image: mysql:8
    environment:
      MYSQL_ROOT_PASSWORD: ejemplo
      MYSQL_DATABASE: miapp
    volumes:
      - db-data:/var/lib/mysql

volumes:
  db-data:
```

### **Comandos de Docker Compose**

```bash
# Iniciar todos los servicios
docker compose up -d

# Detener todos los servicios
docker compose down

# Ver logs
docker compose logs

# Reconstruir servicios
docker compose up --build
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