**Versión:** 1.1  
**Fecha:** Diciembre 05, 2025  
**Plataforma:** Render.com  
**Clasificación:** Documentación Técnica

---

## Tabla de Contenido

1. [Introducción](#introducción)
2. [Requisitos Previos](#requisitos-previos)
3. [Preparación de Repositorios](#preparación-de-repositorios)
4. [Configuración en Render](#configuración-en-render)
5. [Despliegue de Aplicación Web](#despliegue-de-aplicación-web)
6. [Despliegue de API Backend](#despliegue-de-api-backend)
7. [Configuración de Base de Datos Clever Cloud](#configuración-de-base-de-datos-clever-cloud)
8. [Configuración de Dominios](#configuración-de-dominios)
9. [Variables de Entorno](#variables-de-entorno)
10. [Monitoreo y Logs](#monitoreo-y-logs)
11. [Troubleshooting](#troubleshooting)
12. [Checklist Final](#checklist-final)

---

## 1. Introducción

Este documento proporciona una guía completa para desplegar simultáneamente la aplicación web CodeIgniter 4 y la API Node.js del proyecto Innovatech Dynamics en la plataforma **Render.com**, con base de datos alojada en **Clever Cloud**.

### Componentes a Desplegar

| Componente | Repositorio | Runtime | URL |
|-----------|------------|---------|-----|
| **Web** | kirito1033/Innovatech---MVC-V.2.0 | Docker (PHP 8.1+) | https://innovatech-mvc-v-2-0.onrender.com |
| **API** | Valery1029/Innovatech-API-NodeJS | Node.js 18 | https://innovatech-api.onrender.com |
| **Base de Datos** | Clever Cloud | MySQL 8.0+ | [Configurar en Clever Cloud] |

### Ventajas de esta Arquitectura

- Web desplegado con Docker para máxima compatibilidad  
- API Node.js nativa con despliegue automático  
- Base de datos dedicada en Clever Cloud  
- SSL/TLS incluido (HTTPS automático)  
- Escalabilidad horizontal  
- Monitoreo y logs en tiempo real  
- Variables de entorno seguras  

---

## 2. Requisitos Previos

### Antes de Comenzar, Asegúrate de Tener:

1. **Cuenta GitHub** con acceso a los repositorios:
   - https://github.com/kirito1033/Innovatech---MVC-V.2.0
   - https://github.com/Valery1029/Innovatech-API-NodeJS

2. **Cuenta Render.com** (gratuita)
   - Acceso a: https://render.com
   - Dashboard: https://dashboard.render.com

3. **Cuenta Clever Cloud** (para base de datos)
   - Acceso a: https://clever-cloud.com
   - Console: https://console.clever-cloud.com

4. **Conocimientos básicos de:**
   - Git y GitHub
   - Variables de entorno
   - API RESTful
   - CodeIgniter 4
   - Docker (conceptos básicos)

### Verificación de Repositorios

```bash
# Clonar repositorio web localmente para verificar estructura
git clone https://github.com/kirito1033/Innovatech---MVC-V.2.0.git
cd Innovatech---MVC-V.2.0
ls -la
# Verificar presencia de: app/, public/, composer.json, .env.example

# Clonar repositorio API para verificar estructura
git clone https://github.com/Valery1029/Innovatech-API-NodeJS.git
cd Innovatech-API-NodeJS
ls -la
# Verificar presencia de: src/, package.json, .env.example
```

---

## 3. Preparación de Repositorios

### 3.1 Preparación del Repositorio Web (CodeIgniter 4 con Docker)

El repositorio debe estar en la rama `main` o `master` con la estructura correcta.

#### Verificar archivo composer.json

```bash
cd Innovatech---MVC-V.2.0
cat composer.json
```

Debe contener:

```json
{
  "name": "innovatech/web",
  "description": "Innovatech Web Application",
  "require": {
    "php": ">=8.1",
    "codeigniter4/framework": "^4"
  }
}
```

#### Crear/Actualizar archivo .env para producción

```bash
# Copiar archivo .env.example
cp .env.example .env.production

# Editar .env.production (se configurará en Render)
```

#### Crear archivo Dockerfile

En la **raíz del proyecto web**, crear archivo `Dockerfile` (sin extensión):

```dockerfile
# Dockerfile - Aplicación Web CodeIgniter 4
FROM php:8.1-apache

# Instalar extensiones PHP necesarias
RUN apt-get update && apt-get install -y \
    libpq-dev \
    libonig-dev \
    libxml2-dev \
    zip \
    unzip \
    curl \
    git \
    && rm -rf /var/lib/apt/lists/*

# Instalar extensiones PHP requeridas
RUN docker-php-ext-install \
    pdo \
    pdo_mysql \
    mbstring \
    xml \
    curl \
    json

# Habilitar módulo rewrite de Apache
RUN a2enmod rewrite

# Establecer directorio de trabajo
WORKDIR /var/www/html

# Copiar archivos del proyecto
COPY . /var/www/html/

# Instalar Composer
COPY --from=composer:latest /usr/bin/composer /usr/bin/composer

# Instalar dependencias de PHP
RUN composer install --no-dev --optimize-autoloader

# Configurar permisos
RUN chown -R www-data:www-data /var/www/html \
    && chmod -R 755 /var/www/html \
    && chmod -R 777 /var/www/html/writable

# Configurar VirtualHost de Apache
RUN cat > /etc/apache2/sites-available/000-default.conf <<'EOF'
<VirtualHost *:80>
    ServerName localhost
    DocumentRoot /var/www/html/public
    
    <Directory /var/www/html/public>
        AllowOverride All
        Require all granted
        
        <IfModule mod_rewrite.c>
            RewriteEngine On
            RewriteCond %{REQUEST_FILENAME} !-f
            RewriteCond %{REQUEST_FILENAME} !-d
            RewriteRule ^(.*)$ index.php/$1 [L]
        </IfModule>
    </Directory>
    
    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
EOF

# Puerto expuesto
EXPOSE 80

# Comando de inicio
CMD ["apache2-foreground"]
```

**Explicación del Dockerfile:**

- **FROM php:8.1-apache** - Usa imagen oficial de PHP 8.1 con Apache preinstalado
- **RUN apt-get update** - Instala dependencias del sistema necesarias
- **docker-php-ext-install** - Instala extensiones PHP requeridas (PDO, MySQL, etc.)
- **a2enmod rewrite** - Habilita módulo de reescritura de URLs de Apache
- **WORKDIR** - Define directorio de trabajo dentro del contenedor
- **COPY** - Copia archivos del proyecto al contenedor
- **composer install** - Instala dependencias PHP definidas en composer.json
- **chown/chmod** - Ajusta permisos para que Apache pueda escribir en directorios
- **VirtualHost** - Configura Apache para servir CodeIgniter correctamente
- **EXPOSE 80** - Expone puerto 80 (HTTP)
- **CMD** - Inicia Apache cuando se ejecuta el contenedor

#### Crear archivo .dockerignore

En la raíz del proyecto web, crear `.dockerignore` (similar a .gitignore, pero para Docker):

```
.git
.gitignore
.env
.env.*.php
writable/logs/*
writable/cache/*
node_modules/
npm-debug.log
.DS_Store
Thumbs.db
.vscode/
.idea/
vendor/
```

#### Crear archivo .htaccess (si no existe)

```apache
# .htaccess
<IfModule mod_rewrite.c>
    RewriteEngine On
    RewriteBase /
    RewriteCond %{REQUEST_FILENAME} !-f
    RewriteCond %{REQUEST_FILENAME} !-d
    RewriteRule ^(.*)$ public/index.php/$1 [L]
</IfModule>
```

### 3.2 Preparación del Repositorio API (Node.js)

#### Verificar archivo package.json

```bash
cd Innovatech-API-NodeJS
cat package.json
```

Debe contener:

```json
{
  "name": "innovatech---api-nodejs",
  "version": "1.0.0",
  "main": "index.js",
  "type": "module",
  "scripts": {
    "start": "node index.js",
    "dev": "npx nodemon src/index.js"
  },
  "dependencies": {
    "axios": "^1.13.2",
    "bcryptjs": "^3.0.3",
    "dotenv": "^16.6.1",
    "express": "^5.1.0",
    "express-validator": "^7.2.1",
    "jsonwebtoken": "^9.0.2",
    "md5": "^2.3.0",
    "morgan": "^1.10.0",
    "mysql2": "^3.14.0",
    "nodemailer": "^7.0.6"
  },
  "devDependencies": {
    "nodemon": "^3.1.9"
  },
  "engines": {
    "node": "18.x",
    "npm": "9.x"
  }
}
```

#### Crear/Actualizar archivo .env para producción

```bash
cp .env.example .env.production
```

Contenido de `.env.production`:

```
NODE_ENV=production
PORT=3000
LOG_LEVEL=info

# Base de Datos (se configurará con Clever Cloud)
DB_HOST=tu_host_mysql.rds.amazonaws.com
DB_PORT=3306
DB_NAME=innovatech_prod
DB_USER=root
DB_PASSWORD=tu_contraseña_bd

# JWT
JWT_SECRET=tu_clave_jwt_muy_segura_y_larga_aqui

# URLs
API_URL=https://innovatech-api.onrender.com
WEB_URL=https://innovatech-mvc-v-2-0.onrender.com

# APIs Externas
FACTUS_API_KEY=tu_api_key_factus
FACTUS_API_SECRET=tu_api_secret_factus

PAYU_MERCHANT_ID=tu_merchant_id
PAYU_ACCOUNT_ID=tu_account_id
PAYU_API_KEY=tu_payu_api_key
```

#### Crear archivo Procfile

```
# Procfile (en la raíz del proyecto API)
web: npm install && npm start
```

### 3.3 Commit y Push a GitHub

```bash
# Desde el directorio del proyecto web
git add .
git commit -m "Configurar despliegue Docker en Render"
git push origin main

# Desde el directorio del proyecto API
git add .
git commit -m "Configuración para despliegue en Render"
git push origin main
```

---

## 4. Configuración en Render

### 4.1 Crear Cuenta y Conectar GitHub

1. **Acceder a Render.com:**
   - URL: https://render.com
   - Click en "Sign up"
   - Usar cuenta GitHub para registro

2. **Autorizar Render en GitHub:**
   - Render solicitará permisos
   - Seleccionar repositorios a autorizar
   - Confirmar autorización

3. **Dashboard:**
   - Ir a: https://dashboard.render.com
   - Debería mostrar tus repositorios disponibles

### 4.2 Estructura Recomendada en Render

```
Dashboard Render
├── innovatech-web (Web Service con Docker)
│   ├── Status: Deployed
│   ├── URL: https://innovatech-mvc-v-2-0.onrender.com
│   └── Runtime: Docker
│
└── innovatech-api (Web Service Node.js)
    ├── Status: Deployed
    ├── URL: https://innovatech-api.onrender.com
    └── Runtime: Node 18
```

---

## 5. Despliegue de Aplicación Web

### 5.1 Crear Nuevo Web Service con Docker

**Paso 1: Ir a Dashboard**
- Dashboard → Click en "New +"
- Seleccionar "Web Service"

**Paso 2: Conectar Repositorio**
- Seleccionar: `kirito1033/Innovatech---MVC-V.2.0`
- Branch: `main` (o la rama de producción)

**Paso 3: Configurar Web Service para Docker**

Render debería detectar automáticamente el Dockerfile. Si no:

```
Nombre del Servicio: innovatech-web
Entorno: Docker (debería detectarse automáticamente)
Build Command: (dejar vacío - Render usa Dockerfile)
Start Command: (dejar vacío - Render usa CMD del Dockerfile)
Plan: Free (o Starter según necesidad)
Región: Ohio (o más cercana a tus usuarios)
```

**Paso 4: Agregar Variables de Entorno**

```
CI_ENVIRONMENT = production
app.baseURL = https://innovatech-mvc-v-2-0.onrender.com/
app.CSRFProtection = true
app.forceGlobalSecureRequests = true

# Base de Datos (Clever Cloud)
database.default.hostname = tu_host_cleverclouud.eu
database.default.database = innovatech_prod
database.default.username = innovatech_user
database.default.password = [tu_contraseña_segura]

# API
app.apiURL = https://innovatech-api.onrender.com

# Logs
log.threshold = 3
log.path = /var/tmp/
```

**Paso 5: Desplegar**
- Click en "Deploy"
- Docker construirá la imagen (5-15 minutos)
- Render mostrará URL: https://innovatech-mvc-v-2-0.onrender.com

### 5.2 Monitorear Despliegue

```
Sección "Logs" en dashboard:
- Watch logs in real-time
- Fases esperadas:
  1. Building Docker image...
  2. Installing dependencies...
  3. Starting Apache server...
  4. Service is live at https://innovatech-mvc-v-2-0.onrender.com
```

**Errores Comunes en Despliegue:**

| Error | Solución |
|-------|----------|
| `Dockerfile not found` | Verificar que Dockerfile está en raíz del repo |
| `composer install failed` | Verificar que composer.json existe y es válido |
| `Fatal error: Class not found` | Instalar dependencias: `composer install` |
| `Cannot write to log file` | Permisos en carpeta writable: `chmod 777 writable/` |
| `Database connection failed` | Verificar credenciales de Clever Cloud en variables |

### 5.3 Prueba de Accesibilidad

```bash
# Verificar que la app está activa
curl -I https://innovatech-mvc-v-2-0.onrender.com

# Response esperado:
# HTTP/1.1 200 OK
# Content-Type: text/html; charset=UTF-8

# Acceder a la app
curl https://innovatech-mvc-v-2-0.onrender.com
```

---

## 6. Despliegue de API Backend

### 6.1 Crear Nuevo Web Service para API

**Paso 1: Dashboard → New + → Web Service**

**Paso 2: Conectar Repositorio**
- Seleccionar: `Valery1029/Innovatech-API-NodeJS`
- Branch: `main` (o rama de producción)

**Paso 3: Configurar Web Service**

```
Nombre del Servicio: innovatech-api
Entorno: Node
Build Command: npm ci
Start Command: npm start
Plan: Free (o Starter)
Región: Ohio (misma que web)
```

**Paso 4: Agregar Variables de Entorno**

```
NODE_ENV = production
PORT = 3000
LOG_LEVEL = info

# Base de Datos (Clever Cloud)
DB_HOST = tu_host_cleverclouud.eu
DB_PORT = 3306
DB_NAME = innovatech_prod
DB_USER = innovatech_user
DB_PASSWORD = [tu_contraseña_segura]

# JWT
JWT_SECRET = [clave_aleatoria_de_32_caracteres_minimo]

# URLs
API_URL = https://innovatech-api.onrender.com
WEB_URL = https://innovatech-mvc-v-2-0.onrender.com

# APIs Externas (Factus)
FACTUS_API_KEY = [tu_api_key]
FACTUS_API_SECRET = [tu_api_secret]

# APIs Externas (PayU)
PAYU_MERCHANT_ID = [tu_merchant_id]
PAYU_ACCOUNT_ID = [tu_account_id]
PAYU_API_KEY = [tu_payu_api_key]
```

**Paso 5: Desplegar**
- Click en "Deploy"
- Render instalará dependencias (npm ci)
- Inicia servidor Node.js

### 6.2 Monitorear Despliegue

```bash
# Los logs mostrarán:
# npm installing...
# npm dependencies installed
# Server listening on port 3000
```

### 6.3 Prueba de API

```bash
# Test de endpoint básico
curl https://innovatech-api.onrender.com/api/health

# Response esperado:
# {"status": "ok", "timestamp": "2025-12-05T..."}

# Test de autenticación
curl -X POST https://innovatech-api.onrender.com/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "admin@innovatech.com",
    "password": "tu_contraseña"
  }'

# Response esperado:
# {
#   "success": true,
#   "token": "eyJhbGciOiJIUzI1NiIs...",
#   "user": {...}
# }
```

---

## 7. Configuración de Base de Datos Clever Cloud

### 7.1 Crear Instancia MySQL en Clever Cloud

**Paso 1: Acceder a Clever Cloud**

1. Navegar a: https://console.clever-cloud.com
2. Iniciar sesión o crear cuenta
3. Dashboard: https://console.clever-cloud.com/dashboard

**Paso 2: Crear Nueva Aplicación**

- Click en "Create"
- Seleccionar "MySQL"
- Rellenar datos:

```
Nombre de la aplicación: innovatech-mysql
Plan: Starter (gratuito para desarrollo) o Plan de pago para producción
Versión: MySQL 8.0.x (última disponible)
Región: Europa (EU) o más cercana a tus usuarios
```

**Paso 3: Configurar Acceso**

Clever Cloud generará automáticamente:
- **Host:** `tu_host.databases.clever-cloud.com`
- **Puerto:** `3306`
- **Base de datos:** `innovatech_prod` (crear manualmente)
- **Usuario:** `uhxxxxxxxxxx` (username automático)
- **Contraseña:** `pxxxxxxxxxx` (password automático)

### 7.2 Obtener Credenciales de Conexión

**Desde Console de Clever Cloud:**

1. Ir a tu aplicación MySQL
2. Sección "Information" o "Connection"
3. Copiar detalles de conexión:

```
Connection String:
mysql://uhxxxxxxxxxx:pxxxxxxxxxx@tu_host.databases.clever-cloud.com:3306/innovatech_prod

O por separado:
Host: tu_host.databases.clever-cloud.com
Puerto: 3306
Usuario: uhxxxxxxxxxx
Contraseña: pxxxxxxxxxx
```

### 7.3 Crear Base de Datos en Clever Cloud

**Opción 1: Desde MySQL Workbench (recomendado)**

```bash
# Conectarse a Clever Cloud
mysql -h tu_host.databases.clever-cloud.com \
  -u uhxxxxxxxxxx -p

# Ingresa la contraseña

# Crear base de datos
mysql> CREATE DATABASE innovatech_prod 
       CHARACTER SET utf8mb4 
       COLLATE utf8mb4_unicode_ci;

# Verificar
mysql> SHOW DATABASES;
```

**Opción 2: Desde línea de comandos local**

```bash
# Crear BD directamente
mysql -h tu_host.databases.clever-cloud.com \
  -u uhxxxxxxxxxx -p \
  -e "CREATE DATABASE innovatech_prod CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
```

### 7.4 Configurar BD en Aplicaciones Render

**Para la Web (CodeIgniter 4):**

En Dashboard Render → innovatech-web → Settings → Environment:

```
database.default.hostname = tu_host.databases.clever-cloud.com
database.default.port = 3306
database.default.database = innovatech_prod
database.default.username = uhxxxxxxxxxx
database.default.password = pxxxxxxxxxx
database.default.DBDriver = MySQLi
```

**Para la API (Node.js):**

En Dashboard Render → innovatech-api → Settings → Environment:

```
DB_HOST = tu_host.databases.clever-cloud.com
DB_PORT = 3306
DB_NAME = innovatech_prod
DB_USER = uhxxxxxxxxxx
DB_PASSWORD = pxxxxxxxxxx
```

### 7.5 Crear Tablas en BD

**Opción 1: Ejecutar migraciones CodeIgniter**

```bash
# Conectar a la BD remota con credenciales Clever Cloud
mysql -h tu_host.databases.clever-cloud.com \
  -u uhxxxxxxxxxx -p innovatech_prod < schema.sql
```

**Opción 2: Usar migraciones CodeIgniter 4**

```bash
# Localmente, actualizar .env con credenciales Clever Cloud
# Luego ejecutar
php spark migrate
```

**Opción 3: Script SQL manual**

```bash
# Crear archivo migration.sql con estructura de tablas
mysql -h tu_host.databases.clever-cloud.com \
  -u uhxxxxxxxxxx -p innovatech_prod < migration.sql
```

### 7.6 Verificar Conectividad

**Desde terminal local:**

```bash
# Test de conexión
mysql -h tu_host.databases.clever-cloud.com \
  -u uhxxxxxxxxxx -p \
  -e "SELECT 1"

# Debería retornar:
# +---+
# | 1 |
# +---+
```

**Desde Render (logs de la app):**

```bash
# Revisar en Dashboard → Logs
# Buscar mensajes como:
# "Successfully connected to database"
# "Database connection established"
```

### 7.7 Backups Automáticos en Clever Cloud

Clever Cloud incluye backups automáticos. Para configurarlos:

1. Console.clever-cloud.com → Tu aplicación MySQL
2. Sección "Backups"
3. Configurar:
   - Frecuencia: Diaria (recomendado)
   - Retención: 30 días
   - Ubicación: Por defecto

---

## 8. Configuración de Dominios

### 8.1 Conectar Dominio Personalizado

Si tienes dominio (ej: innovatech.com):

**Paso 1: Ir a Web Service Settings**
- Dashboard → innovatech-web → Settings
- Sección "Domains"
- Click en "Add domain"

**Paso 2: Ingresar Dominio**
```
Domain: innovatech-mvc-v-2-0.onrender.com (o tu dominio personalizado)
```

**Paso 3: Configurar DNS**

Render generará registros CNAME. En tu proveedor de DNS:

```
Para Web (innovatech.com):
  Nombre: (root)
  Tipo: ALIAS/ANAME
  Valor: innovatech-mvc-v-2-0.onrender.com

Para API (api.innovatech.com):
  Nombre: api
  Tipo: CNAME
  Valor: innovatech-api.onrender.com
```

### 8.2 SSL/TLS Automático

Render incluye certificados Let's Encrypt gratuitos:
- Se renovarán automáticamente
- HTTPS habilitado por defecto
- No requiere configuración adicional

---

## 9. Variables de Entorno

### 9.1 Lista Completa de Variables Necesarias

**Web Service (CodeIgniter 4):**

```env
# Ambiente
CI_ENVIRONMENT = production

# URLs
app.baseURL = https://innovatech-mvc-v-2-0.onrender.com/
app.CSRFProtection = true
app.forceGlobalSecureRequests = true

# Base de Datos (Clever Cloud)
database.default.hostname = tu_host.databases.clever-cloud.com
database.default.port = 3306
database.default.database = innovatech_prod
database.default.username = uhxxxxxxxxxx
database.default.password = pxxxxxxxxxx
database.default.DBDriver = MySQLi

# API Externa
app.apiURL = https://innovatech-api.onrender.com

# Logging
log.threshold = 3
log.path = /tmp/
```

**API Service (Node.js):**

```env
# Ambiente
NODE_ENV = production
PORT = 3000

# Base de Datos (Clever Cloud)
DB_HOST = tu_host.databases.clever-cloud.com
DB_PORT = 3306
DB_NAME = innovatech_prod
DB_USER = uhxxxxxxxxxx
DB_PASSWORD = pxxxxxxxxxx

# JWT
JWT_SECRET = [clave_aleatoria_min_32_caracteres]
JWT_EXPIRATION = 24h

# URLs
API_URL = https://innovatech-api.onrender.com
WEB_URL = https://innovatech-mvc-v-2-0.onrender.com

# Factus
FACTUS_API_KEY = [tu_api_key]
FACTUS_API_SECRET = [tu_api_secret]

# PayU
PAYU_MERCHANT_ID = [tu_merchant_id]
PAYU_ACCOUNT_ID = [tu_account_id]
PAYU_API_KEY = [tu_payu_api_key]
```

### 9.2 Agregar Variables en Render

**Dashboard → Web Service → Settings → Environment:**

1. Click en "Add Environment Variable"
2. Ingresa clave y valor
3. Click en "Save"
4. Render reiniciará automáticamente

---

## 10. Monitoreo y Logs

### 10.1 Acceder a Logs en Tiempo Real

**Dashboard → Web/API Service → Logs:**

```
Ejemplo de logs esperados:

2025-12-05T10:30:45Z Building Docker image...
2025-12-05T10:30:50Z Installing dependencies...
2025-12-05T10:31:00Z Starting Apache server...
2025-12-05T10:31:02Z Apache is running
2025-12-05T10:31:05Z GET /api/health 200 5ms
```

### 10.2 Configurar Alertas

En settings del servicio:
- Habilitar notificaciones por correo
- Alertas de deploy fallido
- Alertas de error en logs

### 10.3 Monitoreo de Uptime

Render proporciona:
- Histórico de deployments
- Métricas de CPU y memoria
- Estado de servicios
- Tiempos de respuesta

---

## 11. Troubleshooting

### Problema: "Build Failed" en Docker

**Solución:**

```bash
# Verificar Dockerfile
cat Dockerfile

# Ejecutar Docker localmente (si tienes Docker instalado)
docker build -t innovatech-web .

# Ver logs de construcción
docker build -t innovatech-web . --progress=plain
```

### Problema: "Service failed to start"

**Verificar logs:**
- Ir a Logs → Buscar "Error"
- Errores comunes:
  - Base de datos no conecta → Verificar credenciales Clever Cloud
  - Puerto incorrecto → Debe usar $PORT
  - Variables de entorno faltantes → Revisar config

### Problema: "Connection refused" a Clever Cloud

```bash
# Verificar credenciales
mysql -h tu_host.databases.clever-cloud.com \
  -u uhxxxxxxxxxx -p

# Si falla, revisar en Clever Cloud:
1. Host correcto
2. Puerto 3306 abierto
3. Usuario y contraseña
4. Base de datos existe

# Crear BD si no existe:
mysql> CREATE DATABASE innovatech_prod;
```

### Problema: "CORS errors"

**En API (Node.js):**

```javascript
// app.js o server.js
const cors = require('cors');

app.use(cors({
  origin: [
    'https://innovatech-mvc-v-2-0.onrender.com',
    'https://innovatech.com',
    'http://localhost:3000'
  ],
  methods: ['GET', 'POST', 'PUT', 'DELETE'],
  credentials: true
}));
```

### Problema: "Out of memory"

**Soluciones:**
- Aumentar plan de Render (paid)
- Optimizar consultas a BD
- Implementar caché
- Reducir tamaño de respuestas API

---

## 12. Checklist Final

### Pre-Despliegue ✓

- [ ] Verificar estructura de ambos repositorios
- [ ] Dockerfile creado para proyecto web
- [ ] .dockerignore creado para proyecto web
- [ ] .env.production con variables básicas
- [ ] Clever Cloud MySQL creado
- [ ] Base de datos `innovatech_prod` creada
- [ ] Compromisos (commits) en GitHub
- [ ] Cuenta Render activa

### Despliegue ✓

- [ ] Web Service (Docker) creado y deployed
- [ ] API Service (Node.js) creado y deployed
- [ ] Variables de entorno configuradas
- [ ] Certificados SSL activos
- [ ] Dominios personalizados configurados (opcional)

### Post-Despliegue ✓

- [ ] Web accesible en https://innovatech-mvc-v-2-0.onrender.com
- [ ] API accesible en https://innovatech-api.onrender.com
- [ ] Pruebas de endpoints exitosas
- [ ] Logs sin errores críticos
- [ ] Clever Cloud BD conecta correctamente
- [ ] CORS configurado correctamente

### Monitoreo ✓

- [ ] Alertas configuradas en Render
- [ ] Backups automáticos en Clever Cloud
- [ ] Logs monitoreados
- [ ] Plan de escalabilidad definido
- [ ] Documentación completada

---

## Recursos Adicionales

### Enlaces Útiles

- **Render Documentation:** https://render.com/docs
- **Clever Cloud Documentation:** https://www.clever-cloud.com/doc/
- **CodeIgniter 4 Deployment:** https://codeigniter.com/user_guide/installation/deployment.html
- **Docker Reference:** https://docs.docker.com/reference/
- **Node.js Deployment:** https://nodejs.org/en/docs/guides/

### Contacto y Soporte

| Componente | Soporte |
|-----------|---------| 
| Render | https://render.com/support |
| Clever Cloud | https://www.clever-cloud.com/support/ |
| CodeIgniter | https://github.com/codeigniter4/CodeIgniter4/issues |
| Node.js | https://nodejs.org/en/docs/ |

---

**Documento Completado:** Diciembre 05, 2025  
**Versión:** 1.1  
**Última Revisión:** Diciembre 05, 2025

