**Versión:** 1.0  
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
7. [Configuración de Base de Datos](#configuración-de-base-de-datos)
8. [Configuración de Dominios](#configuración-de-dominios)
9. [Variables de Entorno](#variables-de-entorno)
10. [Monitoreo y Logs](#monitoreo-y-logs)
11. [Troubleshooting](#troubleshooting)
12. [Checklist Final](#checklist-final)

---

## 1. Introducción

Este documento proporciona una guía completa para desplegar simultáneamente la aplicación web CodeIgniter 4 y la API Node.js del proyecto Innovatech Dynamics en la plataforma **Render.com**.

### Componentes a Desplegar

| Componente | Repositorio | Runtime | URL |
|-----------|------------|---------|-----|
| **Web** | kirito1033/Innovatech---MVC-V.2.0 | PHP 8.1+ | https://innovatech-web.onrender.com |
| **API** | Valery1029/Innovatech-API-NodeJS | Node.js 18 | https://innovatech-api.onrender.com |
| **Base de Datos** | Clever Cloud / AWS RDS | MySQL 8.0+ | [Configurar externamente] |

### Ventajas de Render

✅ Despliegue automático desde GitHub  
✅ SSL/TLS incluido (HTTPS automático)  
✅ Escalabilidad horizontal  
✅ Monitoreo y logs en tiempo real  
✅ Variables de entorno seguras  
✅ Plan gratuito disponible (con limitaciones)  

---

## 2. Requisitos Previos

### Antes de Comenzar, Asegúrate de Tener:

1. **Cuenta GitHub** con acceso a los repositorios:
   - https://github.com/kirito1033/Innovatech---MVC-V.2.0
   - https://github.com/Valery1029/Innovatech-API-NodeJS

2. **Cuenta Render.com** (gratuita)
   - Acceso a: https://render.com
   - Dashboard: https://dashboard.render.com

3. **Base de datos alojada externamente:**
   - AWS RDS (recomendado)
   - Clever Cloud (incluye BD)
   - DigitalOcean Managed Database
   - Google Cloud SQL

4. **Conocimientos básicos de:**
   - Git y GitHub
   - Variables de entorno
   - API RESTful
   - CodeIgniter 4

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

### 3.1 Preparación del Repositorio Web (CodeIgniter 4)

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

#### Crear archivo .htaccess (si usa Apache)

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

#### Crear archivo Procfile (para Render)

```
# Procfile (en la raíz del proyecto web)
web: composer install && vendor/bin/spark serve --host 0.0.0.0 --port $PORT
```

O más recomendado, usar Apache/Nginx:

```
# Para PHP con Apache en Render
web: php -S 0.0.0.0:$PORT -t public
```

### 3.2 Preparación del Repositorio API (Node.js)

#### Verificar archivo package.json

```bash
cd Innovatech-API-NodeJS
cat package.json
```

Debe contener (ejemplo):

```json
{
  "name": "innovatech-api",
  "version": "1.0.0",
  "description": "API RESTful para Innovatech Dynamics",
  "main": "src/server.js",
  "scripts": {
    "start": "node src/server.js",
    "dev": "nodemon src/server.js",
    "build": "echo 'Build complete'"
  },
  "dependencies": {
    "express": "^4.18.2",
    "mysql2": "^3.6.5",
    "jsonwebtoken": "^9.1.2",
    "bcryptjs": "^2.4.3",
    "cors": "^2.8.5",
    "dotenv": "^16.3.1",
    "axios": "^1.6.2"
  },
  "engines": {
    "node": "18.x"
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

# Base de Datos (se configurará en Render)
DB_HOST=tu_host_base_de_datos.rds.amazonaws.com
DB_PORT=3306
DB_NAME=innovatech_prod
DB_USER=root
DB_PASSWORD=tu_contraseña_bd

# JWT
JWT_SECRET=tu_clave_jwt_muy_segura_y_larga_aqui

# URLs
API_URL=https://innovatech-api.onrender.com
WEB_URL=https://innovatech-web.onrender.com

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
git commit -m "Configuración para despliegue en Render"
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
├── innovatech-web (Web Service)
│   ├── Status: Deployed
│   ├── URL: https://innovatech-web.onrender.com
│   └── Variables de Entorno: [Configuradas]
│
├── innovatech-api (Web Service)
│   ├── Status: Deployed
│   ├── URL: https://innovatech-api.onrender.com
│   └── Variables de Entorno: [Configuradas]
│
└── innovatech-db (PostgreSQL) - Opcional
    ├── Status: Active
    └── Conexión: [Detalles privados]
```

---

## 5. Despliegue de Aplicación Web

### 5.1 Crear Nuevo Web Service

**Paso 1: Ir a Dashboard**
- Dashboard → Click en "New +"
- Seleccionar "Web Service"

**Paso 2: Conectar Repositorio**
- Seleccionar: `kirito1033/Innovatech---MVC-V.2.0`
- Branch: `main` (o la rama de producción)

**Paso 3: Configurar Web Service**

```
Nombre del Servicio: innovatech-web
Entorno: PHP
Build Command: composer install
Start Command: php -S 0.0.0.0:$PORT -t public
Plan: Free (o Starter según necesidad)
Región: Ohio (o más cercana a tus usuarios)
```

**Paso 4: Agregar Variables de Entorno**

```
CI_ENVIRONMENT = production
app.baseURL = https://innovatech-web.onrender.com/
app.CSRFProtection = true
app.forceGlobalSecureRequests = true

# Base de Datos (Producción)
database.default.hostname = tu_host_mysql.rds.amazonaws.com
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
- Esperar a que complete (5-10 minutos)
- Render mostrará URL asignada

### 5.2 Monitorear Despliegue

```
Sección "Logs" en dashboard:
- Watch logs in real-time
- Buscar errores o advertencias
- Esperar mensaje: "Service is live at https://innovatech-web.onrender.com"
```

**Errores Comunes en Despliegue:**

| Error | Solución |
|-------|----------|
| `composer.json not found` | Verificar estructura del repositorio |
| `Fatal error: Class not found` | Ejecutar `composer install` |
| `Cannot write to log file` | Crear carpeta `writable` con permisos |
| `Database connection failed` | Verificar credenciales de BD en variables |

### 5.3 Prueba de Accesibilidad

```bash
# Verificar que la app está activa
curl -I https://innovatech-web.onrender.com

# Response esperado:
# HTTP/1.1 200 OK
# Content-Type: text/html; charset=UTF-8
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
Build Command: npm ci && npm run build (o solo npm ci)
Start Command: npm start
Plan: Free (o Starter)
Región: Ohio (misma que web)
```

**Paso 4: Agregar Variables de Entorno**

```
NODE_ENV = production
PORT = 3000
LOG_LEVEL = info

# Base de Datos
DB_HOST = tu_host_mysql.rds.amazonaws.com
DB_PORT = 3306
DB_NAME = innovatech_prod
DB_USER = innovatech_user
DB_PASSWORD = [tu_contraseña_segura]

# JWT
JWT_SECRET = [clave_aleatoria_de_32_caracteres_minimo]

# URLs
API_URL = https://innovatech-api.onrender.com
WEB_URL = https://innovatech-web.onrender.com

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

## 7. Configuración de Base de Datos

### 7.1 Opción A: AWS RDS MySQL (Recomendado)

**Crear RDS MySQL:**

1. Acceder a AWS Console: https://console.aws.amazon.com
2. RDS → Databases → Create database
3. Configurar:

```
Database Engine: MySQL 8.0
DB instance identifier: innovatech-db
Master username: innovatech_user
Master password: [Contraseña muy segura con 20+ caracteres]
DB instance class: db.t3.micro (Free tier eligible)
Storage: 20 GB (free tier)
Multi-AZ: No (para desarrollo)
VPC: default
Public accessibility: Yes (para acceso remoto)
Security Group: Permitir puerto 3306 desde Render
```

**Obtener credenciales:**

```
Endpoint: innovatech-db.xxxxx.rds.amazonaws.com:3306
Username: innovatech_user
Password: [tu_contraseña]
Database: innovatech_prod
```

### 7.2 Opción B: Clever Cloud (Incluye BD)

**Crear Clever Cloud MySQL:**

1. Acceder a: https://console.clever-cloud.com
2. Crear aplicación MySQL
3. Obtener URL de conexión:

```
mysql://innovatech_user:password@host:port/innovatech_prod
```

### 7.3 Configurar BD en Aplicaciones

**Desde Dashboard Render:**

1. **Web Service (innovatech-web):**
   - Settings → Environment Variables
   - Agregar credenciales de BD

2. **API Service (innovatech-api):**
   - Settings → Environment Variables
   - Agregar credenciales de BD

### 7.4 Crear Tablas en BD

**Opción 1: Desde herramienta local (MySQL Workbench)**

```bash
# Conectarse a BD remota
mysql -h innovatech-db.xxxxx.rds.amazonaws.com \
  -u innovatech_user -p
  
# Ingresa contraseña y ejecuta:
mysql> source schema.sql;
```

**Opción 2: Mediante script en aplicación**

CodeIgniter 4 incluye sistema de migraciones:

```bash
# En archivo .env añadir
CI_ENVIRONMENT = production

# Ejecutar migraciones (localmente primero)
php spark migrate
```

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
Domain: innovatech.com
(o subdominios: web.innovatech.com, api.innovatech.com)
```

**Paso 3: Configurar DNS**

Render generará registros CNAME. En tu proveedor de DNS:

```
Registros CNAME necesarios:

Para Web (innovatech.com):
  Nombre: (root)
  Tipo: ALIAS/ANAME
  Valor: innovatech-web.onrender.com

Para API (api.innovatech.com):
  Nombre: api
  Tipo: CNAME
  Valor: innovatech-api.onrender.com

Para ambos (www):
  Nombre: www
  Tipo: CNAME
  Valor: innovatech-web.onrender.com
```

**Paso 4: Verificar**

```bash
# Después de 5-10 minutos de propagación DNS:
nslookup innovatech.com
# Debería resolver a Render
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
app.baseURL = https://innovatech-web.onrender.com/
app.CSRFProtection = true
app.forceGlobalSecureRequests = true

# Base de Datos
database.default.hostname = innovatech-db.xxxxx.rds.amazonaws.com
database.default.port = 3306
database.default.database = innovatech_prod
database.default.username = innovatech_user
database.default.password = [contraseña_muy_segura]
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

# Base de Datos
DB_HOST = innovatech-db.xxxxx.rds.amazonaws.com
DB_PORT = 3306
DB_NAME = innovatech_prod
DB_USER = innovatech_user
DB_PASSWORD = [contraseña_muy_segura]

# JWT
JWT_SECRET = [clave_aleatoria_min_32_caracteres]
JWT_EXPIRATION = 24h

# URLs
API_URL = https://innovatech-api.onrender.com
WEB_URL = https://innovatech-web.onrender.com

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

**Para variables sensibles:**
- Usar "Scope: Project" para compartir entre servicios
- O ingresar manualmente en cada servicio

---

## 10. Monitoreo y Logs

### 10.1 Acceder a Logs en Tiempo Real

**Dashboard → Web/API Service → Logs:**

```
Ejemplo de logs esperados:

2025-12-05T10:30:45Z Server listening on port 3000
2025-12-05T10:30:46Z Connected to database
2025-12-05T10:30:47Z GET /api/products 200 45ms
2025-12-05T10:31:02Z POST /api/auth/login 200 120ms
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

### Problema: "Build Failed"

**Solución:**

```bash
# Verificar que package.json o composer.json existe
ls -la package.json composer.json

# Ejecutar localmente
npm install  # Para Node.js
composer install  # Para PHP

# Verificar dependencias
npm list --depth=0
composer show
```

### Problema: "Service failed to start"

**Verificar logs:**
- Ir a Logs → Buscar "Error"
- Errores comunes:
  - Base de datos no conecta → Verificar DB_HOST, credenciales
  - Puerto incorrecto → Debe usar $PORT
  - Variables de entorno faltantes → Revisar config

### Problema: "Connection refused" a BD

```bash
# Verificar credenciales
mysql -h $DB_HOST -u $DB_USER -p$DB_PASSWORD

# Si falla, revisar:
1. Host correcto
2. Puerto 3306 abierto
3. Usuario y contraseña
4. Base de datos existe

# Crear BD si no existe:
mysql> CREATE DATABASE innovatech_prod;
mysql> GRANT ALL ON innovatech_prod.* TO 'innovatech_user'@'%';
```

### Problema: "CORS errors"

**En API (Node.js):**

```javascript
// app.js o server.js
const cors = require('cors');

app.use(cors({
  origin: [
    'https://innovatech-web.onrender.com',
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
- [ ] Agregar Procfile a cada proyecto
- [ ] Crear .env.production con todas variables
- [ ] Base de datos creada y accesible
- [ ] Compromisos (commits) en GitHub
- [ ] Cuenta Render activa

### Despliegue ✓

- [ ] Web Service creado y deployed
- [ ] API Service creado y deployed
- [ ] Variables de entorno configuradas
- [ ] Certificados SSL activos
- [ ] Dominios personalizados configurados (opcional)

### Post-Despliegue ✓

- [ ] Web accesible en https://innovatech-web.onrender.com
- [ ] API accesible en https://innovatech-api.onrender.com
- [ ] Pruebas de endpoints exitosas
- [ ] Logs sin errores críticos
- [ ] Base de datos conecta correctamente
- [ ] CORS configurado correctamente

### Monitoreo ✓

- [ ] Alertas configuradas
- [ ] Logs monitoreados
- [ ] Backups de BD programados
- [ ] Plan de escalabilidad definido
- [ ] Documentación completada

---

## Recursos Adicionales

### Enlaces Útiles

- **Render Documentation:** https://render.com/docs
- **CodeIgniter 4 Deployment:** https://codeigniter.com/user_guide/installation/deployment.html
- **Node.js Deployment:** https://nodejs.org/en/docs/guides/nodejs-docker-webapp/
- **MySQL Best Practices:** https://dev.mysql.com/doc/refman/8.0/en/optimization.html

### Contacto y Soporte

| Componente | Soporte |
|-----------|---------|
| Render | https://render.com/support |
| CodeIgniter | https://github.com/codeigniter4/CodeIgniter4/issues |
| Node.js | https://nodejs.org/en/docs/ |

---

**Documento Completado:** Diciembre 05, 2025  
**Versión:** 1.0  
**Última Revisión:** Diciembre 05, 2025

