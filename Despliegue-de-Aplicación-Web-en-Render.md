**Versión:** 1.0  
**Fecha:** Diciembre 05, 2025  
**Plataforma:** Render.com  
**Repositorio:** https://github.com/kirito1033/Innovatech---MVC-V.2.0

---

## Tabla de Contenido

1. [Introducción](#introducción)
2. [Requisitos Previos](#requisitos-previos)
3. [Preparación del Repositorio Web](#preparación-del-repositorio-web)
4. [Creación del Web Service en Render](#creación-del-web-service-en-render)
5. [Configuración de Variables de Entorno](#configuración-de-variables-de-entorno)
6. [Despliegue de la Aplicación](#despliegue-de-la-aplicación)
7. [Configuración Post-Despliegue](#configuración-post-despliegue)
8. [Monitoreo y Logs](#monitoreo-y-logs)
9. [Optimización y Performance](#optimización-y-performance)
10. [Troubleshooting](#troubleshooting)
11. [Checklist de Despliegue](#checklist-de-despliegue)

---

## 1. Introducción

Este documento proporciona una guía paso a paso para desplegar la aplicación web CodeIgniter 4 del proyecto Innovatech Dynamics en la plataforma **Render.com**.

### Características de la Aplicación Web

- **Framework:** CodeIgniter 4 (MVC)
- **Runtime:** PHP 8.1+
- **Servidor Web:** Apache/Nginx (en Render)
- **Base de Datos:** MySQL 8.0+ (externa)
- **Funcionalidades:**
  - Gestión de usuarios y roles
  - Gestión de productos e inventario
  - Gestión de pedidos y ventas
  - Facturación electrónica (API Factus)
  - Procesamiento de pagos (API PayU)
  - Reportes y análisis

### Ventajas del Despliegue en Render

- HTTPS/SSL automático y renovación de certificados  
- Despliegue automático desde GitHub (CI/CD)  
- Escalabilidad automática bajo demanda  
- Monitoreo en tiempo real y alertas  
- Respaldos automáticos  
- Plan gratuito disponible para desarrollo  

---

## 2. Requisitos Previos

### Herramientas y Accesos Necesarios

1. **Cuenta GitHub:**
   - Acceso al repositorio: https://github.com/kirito1033/Innovatech---MVC-V.2.0
   - Permisos para hacer push/pull

2. **Cuenta Render.com:**
   - Registro en: https://render.com
   - Acceso a dashboard: https://dashboard.render.com
   - Verificación de correo electrónico completada

3. **Base de Datos MySQL:**
   - Host, usuario, contraseña y base de datos
   - Acceso remoto habilitado (puerto 3306)
   - Recomendado: AWS RDS, Clever Cloud o DigitalOcean

4. **Conocimientos Básicos:**
   - Git y GitHub
   - CodeIgniter 4
   - Variables de entorno
   - HTTP/HTTPS y SSL

### Verificación Previa

```bash
# Clonar el repositorio localmente
git clone https://github.com/kirito1033/Innovatech---MVC-V.2.0.git
cd Innovatech---MVC-V.2.0

# Verificar estructura
ls -la
# Debe mostrar: app/, public/, composer.json, .env.example

# Verificar PHP localmente
php --version
# PHP 8.1 o superior

# Verificar Composer
composer --version
# Composer 2.x
```

---

## 3. Preparación del Repositorio Web

### 3.1 Estructura del Proyecto

```
Innovatech---MVC-V.2.0/
├── app/                    # Código de aplicación
│   ├── Config/             # Configuraciones
│   ├── Controllers/        # Controladores MVC
│   ├── Models/             # Modelos de datos
│   ├── Views/              # Vistas HTML
│   └── Filters/            # Filtros de seguridad
├── public/                 # Archivos públicos
│   ├── index.php           # Punto de entrada
│   ├── css/                # Estilos
│   ├── js/                 # JavaScript
│   └── images/             # Imágenes
├── writable/               # Directorio escribible
│   ├── cache/              # Caché
│   ├── logs/               # Logs
│   └── uploads/            # Archivos subidos
├── vendor/                 # Dependencias Composer
├── .env.example            # Plantilla de variables
├── .env                    # Variables de entorno (NO commitear)
├── composer.json           # Dependencias PHP
├── Procfile                # Configuración para Render
└── .gitignore              # Archivos a ignorar en Git
```

### 3.2 Archivo composer.json

Verificar que contiene (ejemplo):

```json
{
    "name": "codeigniter4/appstarter",
    "description": "CodeIgniter4 starter app",
    "license": "MIT",
    "type": "project",
    "homepage": "https://codeigniter.com",
    "support": {
        "forum": "https://forum.codeigniter.com/",
        "source": "https://github.com/codeigniter4/CodeIgniter4",
        "slack": "https://codeigniterchat.slack.com"
    },
    "require": {
        "php": "^8.1",
        "codeigniter4/framework": "^4.0",
        "dompdf/dompdf": "^3.1",
        "firebase/php-jwt": "^6.11"
    },
    "require-dev": {
        "fakerphp/faker": "^1.9",
        "mikey179/vfsstream": "^1.6",
        "phpunit/phpunit": "^10.5.16"
    },
    "autoload": {
        "psr-4": {
            "App\\": "app/",
            "Config\\": "app/Config/"
        },
        "exclude-from-classmap": [
            "**/Database/Migrations/**"
        ]
    },
    "autoload-dev": {
        "psr-4": {
            "Tests\\Support\\": "tests/_support"
        }
    },
    "config": {
        "optimize-autoloader": true,
        "preferred-install": "dist",
        "sort-packages": true
    },
    "scripts": {
        "test": "phpunit"
    }
}
```

### 3.3 Archivo .env

Debe contener (crear si no existe):

```env
# Ambiente
CI_ENVIRONMENT = production

# URLs
app.baseURL = 'https://innovatech-web.onrender.com/'
app.indexPage = ''
app.forceGlobalSecureRequests = true
app.CSRFProtection = true
app.CSRFTokenRandomize = true

# Base de Datos
database.default.hostname = tu_host_mysql.rds.amazonaws.com
database.default.database = innovatech_prod
database.default.username = innovatech_user
database.default.password = tu_contraseña
database.default.DBDriver = MySQLi
database.default.DBPrefix =
database.default.port = 3306

# Logging
log.threshold = 3
log.path = /tmp/logs
log.file_permissions = 0644

# Seguridad
app.sessionDriver = 'FileHandler'
app.sessionCookieName = 'innovatech_session'
app.sessionExpiration = 7200

# Cache
cache.handler = 'dummy'
```

### 3.4 Crear Archivo Procfile

En la raíz del proyecto, crear archivo `Procfile` (sin extensión):

```procfile
web: composer install && php -S 0.0.0.0:$PORT -t public
```

O más óptimo, usar heroku/php buildpack:

```procfile
web: vendor/bin/heroku-php-apache2 public/
```

Render detectará automáticamente que es PHP y ejecutará correctamente.

### 3.5 Archivo .gitignore

Asegurar que incluya:

```gitignore
.env
.env.*.php
writable/logs/*
writable/cache/*
!writable/.gitkeep

# IDE
.vscode/
.idea/
*.swp

# Dependencias
vendor/
node_modules/

# OS
.DS_Store
Thumbs.db

# Build
dist/
build/
```

### 3.6 Crear Directorio writable

```bash
# Crear directorios necesarios
mkdir -p writable/cache
mkdir -p writable/logs
mkdir -p writable/uploads

# Agregar .gitkeep para que Git los rastreee
touch writable/.gitkeep
touch writable/cache/.gitkeep
touch writable/logs/.gitkeep

# Dar permisos (localmente)
chmod -R 755 writable/
```

### 3.7 Realizar Commit y Push

```bash
# Agregar todos los cambios
git add .

# Crear commit
git commit -m "Configurar despliegue para Render"

# Hacer push al repositorio
git push origin main
# (o master, según tu rama principal)
```

---

## 4. Creación del Web Service en Render

### 4.1 Acceder al Dashboard de Render

1. Navegar a: https://dashboard.render.com
2. Iniciar sesión con GitHub
3. Autorizar Render para acceder a tus repositorios

### 4.2 Crear Nuevo Web Service

**Paso 1:** Dashboard → Click en "New +"
```
Dashboard
  ├── New +
  ├── Select "Web Service"
```

**Paso 2:** Conectar Repositorio GitHub

```
Seleccionar Repositorio:
  Repository: kirito1033/Innovatech---MVC-V.2.0
  Branch: main (o master, según tu rama)
```

Si no ves el repositorio:
- Click en "Connect account" y autorizar GitHub nuevamente
- O verificar que tienes permisos en el repositorio

**Paso 3:** Configurar Web Service

```
Nombre del Servicio:
  innovatech-web

Entorno:
  (Render debería detectar PHP automáticamente)

Build Command:
  composer install

Start Command:
  php -S 0.0.0.0:$PORT -t public

Plan:
  Free (o Starter según necesidades)

Región:
  Ohio (usa1) - Recomendado para Latinoamérica
  O más cercana a tus usuarios
```

**Paso 4:** Review e Iniciar Despliegue

- Revisar todas las configuraciones
- Click en "Deploy Web Service"
- Render iniciará el proceso

---

## 5. Configuración de Variables de Entorno

### 5.1 Agregar Variables en Render

Mientras se despliega (o después), agregar variables:

**Dashboard → innovatech-web → Settings → Environment**

Agregar las siguientes variables:

### Variables Críticas

```env
# Ambiente
CI_ENVIRONMENT = production

# URLs - CRÍTICO
app.baseURL = https://innovatech-web.onrender.com/
app.CSRFProtection = true
app.forceGlobalSecureRequests = true

# Base de Datos - CRÍTICO
database.default.hostname = innovatech-db.xxxxx.rds.amazonaws.com
database.default.database = innovatech_prod
database.default.username = innovatech_user
database.default.password = [tu_contraseña_muy_segura]
database.default.port = 3306
```

### Variables de Logging y Cache

```env
log.threshold = 3
log.path = /tmp/logs

cache.handler = dummy
```

### Variables de Sesión y Seguridad

```env
app.sessionDriver = FileHandler
app.sessionCookieName = innovatech_session
app.sessionExpiration = 7200
app.CSRFTokenRandomize = true
```

### Variables Opcionales (Integraciones)

```env
# API Factus (Facturación)
FACTUS_API_KEY = [tu_clave]
FACTUS_API_SECRET = [tu_secret]

# API PayU (Pagos)
PAYU_MERCHANT_ID = [tu_merchant_id]
PAYU_ACCOUNT_ID = [tu_account_id]
PAYU_API_KEY = [tu_api_key]

# Correo
MAIL_FROM = noreply@innovatech.com
MAIL_HOST = smtp.gmail.com
MAIL_USERNAME = tu_correo@gmail.com
MAIL_PASSWORD = [tu_contraseña_aplicación]
MAIL_PORT = 587
```

### 5.2 Cómo Agregar Variables

1. **Dashboard → innovatech-web → Settings**
2. Scroll hasta "Environment"
3. Click en "Add Environment Variable"
4. Ingresa:
   ```
   Key: CI_ENVIRONMENT
   Value: production
   ```
5. Click en "Save"
6. Render reiniciará automáticamente

**Para variables sensibles:**
- Usar valores seguros (contraseñas de 16+ caracteres)
- No cometer en Git
- Copiar desde gestor de contraseñas

---

## 6. Despliegue de la Aplicación

### 6.1 Monitorear el Despliegue

Durante el despliegue, Render mostrará:

1. **Build Phase:**
   ```
   Cloning repository...
   Installing dependencies...
   Running composer install
   ```

2. **Deployment Phase:**
   ```
   Starting server...
   Server is live at https://innovatech-mvc-v-2-0.onrender.com
   ```

### 6.2 Ver Logs en Tiempo Real

**Dashboard → innovatech-web → Logs**

Logs esperados:

```
2025-12-05 10:30:45 Starting PHP built-in server
2025-12-05 10:30:46 Server listening on 0.0.0.0:10000
2025-12-05 10:30:47 [200] GET /
2025-12-05 10:30:48 [200] GET /login
```

### 6.3 Errores Comunes en Build

| Error | Solución |
|-------|----------|
| `composer.json not found` | Verificar que está en raíz del repo |
| `Class not found` | Ejecutar `composer install` localmente |
| `FATAL ERROR` en logs | Ver sección Troubleshooting |
| `Connection timeout` | Verificar credenciales de BD |

### 6.4 Verificar Despliegue Exitoso

```bash
# Prueba 1: Conectar a la URL
curl -I https://innovatech-mvc-v-2-0.onrender.com

# Respuesta esperada:
# HTTP/1.1 200 OK
# Content-Type: text/html; charset=UTF-8

# Prueba 2: Ver página de inicio
curl https://innovatech-mvc-v-2-0.onrender.com

# Debería mostrar HTML de la página de login o inicio

# Prueba 3: Verificar SSL
openssl s_client -connect innovatech-web.onrender.com:443

# Debería mostrar certificado válido de Let's Encrypt
```

---

## 7. Configuración Post-Despliegue

### 7.1 Ejecutar Migraciones de BD

Si la BD está vacía, necesitas crear las tablas:

**Opción 1: Desde Local (Recomendado)**

```bash
# En tu máquina local con acceso a BD remota
# Editar .env con credenciales de BD producción

# Ejecutar migraciones
php spark migrate

# Verificar
mysql -h innovatech-db.xxxxx.rds.amazonaws.com \
  -u innovatech_user -p innovatech_prod

mysql> SHOW TABLES;
# Debería mostrar todas las tablas creadas
```

**Opción 2: Desde Render SSH (Avanzado)**

```bash
# No disponible en plan Free
# Requiere plan Starter o superior
```

### 7.2 Insertar Datos Iniciales

```bash
# Crear usuario administrador
php spark make:seeder UserSeeder

# En archivo app/Database/Seeds/UserSeeder.php
# Agregar usuario admin

# Ejecutar seeder
php spark db:seed UserSeeder
```

### 7.3 Verificar Conectividad a BD

En la app, acceder a cualquier página que use BD:

```
Dashboard → innovatech-web → Logs
Buscar línea: "Successfully connected to database"
```

Si falla:
- Verificar variables de entorno (especialmente contraseña)
- Verificar que BD existe
- Verificar que firewall de BD permite conexión desde Render

---

## 8. Monitoreo y Logs

### 8.1 Acceder a Logs

**Dashboard → innovatech-web → Logs**

```
Tipos de logs:
- Build logs: Compilación y preparación
- Deploy logs: Inicio de servicio
- Runtime logs: Ejecución en tiempo real
```

### 8.2 Configurar Alertas

**Settings → Notifications:**

```
✓ Email me when deploy fails
✓ Email me on new insights
```

### 8.3 Monitorear Métricas

**Dashboard → innovatech-web → Metrics:**

```
Muestra:
- CPU Usage
- Memory Usage
- Response Time
- Uptime
```

---

## 9. Optimización y Performance

### 9.1 Caché y Compresión

En `.env`:

```env
# Habilitar caché en producción
cache.handler = redis
# (requiere servicio Redis adicional)

# O usar archivo
cache.handler = file
```

### 9.2 Configurar GZIP Compression

En `app/Config/App.php`:

```php
public $compressOutput = true;
```

### 9.3 Optimizar Imágenes

```php
// En modelos, usar lazy loading
// Limitar resultados de consultas
```

### 9.4 Implementar CDN (Opcional)

Para archivos estáticos (CSS, JS, imágenes):
- Usar Render's CDN
- O integrar Cloudflare CDN

---

## 10. Troubleshooting

### Problema: "502 Bad Gateway"

**Causas comunes:**

1. **Aplicación no inicia:**
   ```
   Revisar logs → Build phase
   Verificar composer.json
   ```

2. **Conexión a BD falla:**
   ```
   Revisar variables de entorno
   Verificar credenciales
   Conectar manualmente a BD
   ```

3. **Memoria insuficiente:**
   ```
   Aumentar plan de Render (upgrade)
   O optimizar consultas
   ```

### Problema: "404 Not Found en rutas"

**Solución:**

En `app/Config/App.php`:

```php
public $indexPage = '';
public $baseURL = 'https://innovatech-mvc-v-2-0.onrender.com/';
```

Verificar que `.htaccess` existe (si usa Apache):

```apache
<IfModule mod_rewrite.c>
    RewriteEngine On
    RewriteBase /
    RewriteCond %{REQUEST_FILENAME} !-f
    RewriteCond %{REQUEST_FILENAME} !-d
    RewriteRule ^(.*)$ public/index.php/$1 [L]
</IfModule>
```

### Problema: "Session not working"

**Causa:** Permisos en directorio `writable/`

**Solución:**

```bash
# Crear directorio en Render
mkdir -p writable/cache
mkdir -p writable/logs

# En app/Config/App.php
public $sessionDriver = 'FileHandler';
public $sessionSavePath = WRITEPATH . 'sessions';
```

### Problema: "CORS errors"

Si integras con API Node.js, en API agregar:

```javascript
app.use(cors({
  origin: 'https://innovatech-mvc-v-2-0.onrender.com',
  credentials: true
}));
```

---

## 11. Checklist de Despliegue

### Pre-Despliegue ✓

- [ ] Repositorio en GitHub actualizado
- [ ] Archivo .env.example completado
- [ ] Archivo Procfile creado
- [ ] Archivo composer.json válido
- [ ] Carpeta writable/ existe
- [ ] Base de datos creada y accesible
- [ ] Todas las migraciones listos

### Despliegue ✓

- [ ] Cuenta Render activa
- [ ] Repositorio conectado a Render
- [ ] Web Service creado
- [ ] Build completado exitosamente
- [ ] Aplicación en vivo (https://innovatech-mvc-v-2-0.onrender.com)

### Post-Despliegue ✓

- [ ] Variables de entorno configuradas
- [ ] BD conecta correctamente
- [ ] Migraciones ejecutadas
- [ ] Usuarios de prueba creados
- [ ] Página de inicio accesible
- [ ] Login funciona
- [ ] SSL/HTTPS activo

### Monitoreo ✓

- [ ] Alertas configuradas
- [ ] Logs sin errores
- [ ] BD monitoreada
- [ ] Backups configurados
- [ ] Documentación actualizada

---

**Documento Completado:** Diciembre 05, 2025  
**Versión:** 1.0  
**Estado:** Listo para Despliegue

