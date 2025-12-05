## 1. Introducción

**Objetivo:**
Desplegar una aplicación web completa utilizando tecnologías modernas en un entorno Linux simulado con VirtualBox, implementando Debian como sistema operativo base.

**Tecnologías Utilizadas:**
- VirtualBox (virtualización)
- Debian 13 (sistema operativo)
- Node.js y Express.js (backend)
- MariaDB (base de datos)
- HTML, CSS, JavaScript (frontend)
- Systemd (gestión de servicios)

## 2. Configuración del Entorno Virtual

### Descarga de Debian ISO
1. Accede a la [página oficial de Debian](https://www.debian.org/download/) y descarga la imagen ISO más reciente (p. ej., `debian-13.1.0-amd64-netinst.iso`).

![Debian ISO Download](Debian-ISO-Download.png)

### Configuración de VirtualBox
1. Crea una nueva máquina virtual en VirtualBox:
   - Nombre: `debian-web-server`
   - Tipo: Linux (64-bit)
   - Memoria: 2 GB RAM
   - Almacenamiento: 20 GB disco dinámico
   - Red: NAT + Adaptador puente
   - Monta la imagen ISO descargada.

![VirtualBox Configuración](VirtualBox-Debian-Config.png)

### Especificaciones de la Máquina Virtual
- Procesadores: 2
- Memoria de vídeo: 16 MB
- Audio: ICH AC97
- Controlador USB: OHCI/EHCI

## 3. Instalación de Debian 13

### Proceso de Instalación
1. Inicia la VM desde la ISO.
2. Sigue el asistente gráfico:
   - Selecciona idioma y zona horaria.
   - Configura red (DHCP).
   - Establece contraseñas de root y usuario.
   - Particionado automático del disco.
   - Selecciona paquetes mínimos: SSH server, utilidades estándar.

![Instalación Debian Paso](Debian-Instalacion-Screenshot.png)

### Primer Arranque
1. Reinicia la VM tras la instalación.
2. Ingresa con el usuario y verifica inicio.

## 4. Configuración del Sistema

### Actualización y Herramientas Básicas
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl wget git vim
```

### Creación de Usuario Developer
```bash
sudo adduser developer
usermod -aG sudo developer
```

### Instalación de Node.js
```bash
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt install -y nodejs
sudo npm -v
sudo node -v
```

## 5. Instalación y Configuración de MariaDB

### Instalación
```bash
sudo apt install mariadb-server mariadb-client
```

### Seguridad y Configuración de Base de Datos
```bash
sudo mysql -u root
CREATE DATABASE webapp_db;
CREATE USER 'webapp_user'@'localhost' IDENTIFIED BY 'ContraseñaSegura123!';
GRANT ALL PRIVILEGES ON webapp_db.* TO 'webapp_user'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

### Verificación del servicio
```bash
sudo systemctl status mariadb
```

## 6. Configuración de Red

1. Apaga la VM y entra a configuración de red en VirtualBox.
2. Selecciona “Adaptador puente”; elije tu interfaz física (ejemplo: Intel(R) Dual Band Wireless-AC 8265).
3. Inicia la VM y ejecuta:

```bash
ip a
```

Obtén la IP para acceder desde otros dispositivos de la red local.

## 7. Despliegue de la Aplicación

### Clonación de repositorio
```bash
cd ~/my_project
git clone https://github.com/diehercasvan/NODEJS.git
cd NODEJS
code . # abrir en VS Code
```

### Backend y Frontend
Configura archivos `.env`, instala dependencias y ejecuta los servicios:

```bash
npm install
npm run dev # backend
# Para el frontend usa Live Server desde VS Code en la carpeta correspondiente.
```

## 8. Verificación y Pruebas

### Prueba de Base de Datos
Verifica conexión y estructura con el usuario creado.
```bash
mysql -u webapp_user -p -e "SHOW DATABASES;"
```

### Prueba de API Backend
```bash
curl -X GET http://localhost:3000/api_v1/user -H "Content-Type: application/json"
```

### Prueba de Frontend
Accede vía navegador a la IP y puerto configurados.

---

**Notas**:
- Si necesitas agregar capturas del entorno específico, agrégalas bajo cada sección
- La estructura se puede ampliar para registrar problemas, pasos alternativos o configuraciones avanzadas.

**Fuentes de apoyo:** Documentación interna del taller SENA y manuales oficiales.

---
**Actualizado a Noviembre 2025**
