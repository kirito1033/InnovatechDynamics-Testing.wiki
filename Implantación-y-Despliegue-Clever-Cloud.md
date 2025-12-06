**Versión:** 1.0  
**Fecha:** Diciembre 05, 2025  
**Plataforma:** Clever Cloud  
**Clasificación:** Documentación Técnica

---

## Tabla de Contenido

1. [Introducción](#introducción)
2. [Requisitos Previos](#requisitos-previos)
3. [Acceso a Clever Cloud](#acceso-a-clever-cloud)
4. [Configuración Inicial de MySQL](#configuración-inicial-de-mysql)
5. [Obtener Credenciales de Conexión](#obtener-credenciales-de-conexión)
6. [Crear Base de Datos](#crear-base-de-datos)
7. [Crear Tablas y Estructura](#crear-tablas-y-estructura)
8. [Verificación de Conectividad](#verificación-de-conectividad)
9. [Configurar Backups Automáticos](#configurar-backups-automáticos)
10. [Monitoreo y Mantenimiento](#monitoreo-y-mantenimiento)
11. [Integración con Render](#integración-con-render)
12. [Troubleshooting](#troubleshooting)
13. [Checklist de Despliegue](#checklist-de-despliegue)

---

## 1. Introducción

Este documento proporciona una guía detallada para configurar, desplegar y mantener la base de datos MySQL del proyecto Innovatech Dynamics en la plataforma **Clever Cloud**.

### Componentes de Datos

| Componente | Proveedor | Versión | Ubicación |
|-----------|-----------|---------|-----------|
| **Base de Datos** | Clever Cloud | MySQL 8.0+ | https://console.clever-cloud.com/users/me/addons/addon_a5150a26-4d58-468e-ad81-f24b0f7fe21c |
| **Aplicación Web** | Render | Docker (PHP 8.1) | https://innovatech-mvc-v-2-0.onrender.com |
| **API Backend** | Render | Node.js 18 | https://innovatech-api.onrender.com |

### Ventajas de Clever Cloud para Base de Datos

✅ Base de datos gestionada y mantenida automáticamente  
✅ Backups automáticos incluidos  
✅ Monitoreo y métricas de performance  
✅ Escalabilidad sin downtime  
✅ Acceso remoto desde múltiples aplicaciones  
✅ Console intuitiva para administración  
✅ Plan gratuito disponible para desarrollo  

---

## 2. Requisitos Previos

### Antes de Comenzar, Asegúrate de Tener:

1. **Cuenta activa en Clever Cloud**
   - Acceso a: https://console.clever-cloud.com
   - Dashboard personal autorizado
   - Addon MySQL ya creado (referencia: `addon_a5150a26-4d58-468e-ad81-f24b0f7fe21c`)

2. **Herramientas locales instaladas:**
   - MySQL Client 8.0+ (para comandos mysql)
   - MySQL Workbench (opcional pero recomendado)
   - DBeaver o similar (opcional para gestión visual)
   - Terminal/Command Prompt accesible

3. **Información necesaria:**
   - Credenciales de acceso a Clever Cloud
   - Puerto 3306 disponible en tu máquina local
   - Conexión a internet estable

4. **Documentación relacionada:**
   - Guía Web + API en Render
   - Requisitos de estructura de tablas
   - Migraciones CodeIgniter 4

### Verificación de Herramientas

```bash
# Verificar que MySQL Client está instalado
mysql --version
# Output esperado: mysql Ver 8.x.x

# Verificar conexión a internet
ping console.clever-cloud.com
# Output esperado: responses received
```

---

## 3. Acceso a Clever Cloud

### 3.1 Acceder a la Console de Clever Cloud

**Método 1: Acceso Directo al Addon**

1. Navegar a: https://console.clever-cloud.com/users/me/addons/addon_a5150a26-4d58-468e-ad81-f24b0f7fe21c
2. Iniciar sesión con credenciales de Clever Cloud
3. Se abrirá directamente el panel de control del addon MySQL

**Método 2: Acceso desde Dashboard Principal**

1. Ir a: https://console.clever-cloud.com/dashboard
2. En la sección "Addons" buscar "innovatech-mysql"
3. Click en el nombre del addon para acceder

### 3.2 Interfaz Principal de Clever Cloud

**Secciones disponibles en el addon:**

```
Addon Dashboard
├── Overview (Información general)
├── Information (Detalles de conexión)
├── Advanced (Configuración avanzada)
├── Monitoring (Métricas y performance)
├── Backups (Gestión de respaldos)
├── Logs (Registros de actividad)
└── Settings (Configuración general)
```

### 3.3 Información General del Addon

En la sección **Overview** podrás ver:

- **Estado:** Active/Inactive
- **Plan:** Starter/Developer/Business
- **Versión MySQL:** 8.0.x
- **Espacio utilizado:** GB/Total disponible
- **Última conexión:** Timestamp
- **Health Status:** Estado de salud del servicio

---

## 4. Configuración Inicial de MySQL

### 4.1 Obtener Información de Conexión

**Paso 1: Acceder a Information**

En el dashboard del addon, click en sección **"Information"** o **"Connection"**

Verás información similar a:

```
Hostname (Host): innovatech-mysql-xxxx.databases.clever-cloud.com
Port: 3306
Database: innovatech_prod_xxxx
Username: ufxxxxxxxxxxxxxxxx
Password: [mostrado solo si lo solicitas]
```

**Paso 2: Copiar Credenciales**

```
IMPORTANTE: Guarda estas credenciales en lugar seguro (gestor de contraseñas)
```

Anota cada componente:

```
Host: innovatech-mysql-xxxx.databases.clever-cloud.com
Puerto: 3306
Usuario: ufxxxxxxxxxxxxxxxx
Contraseña: [tu_contraseña_generada]
Base de datos original: innovatech_prod_xxxx
```

### 4.2 Características de la Instancia MySQL

**Versión:** MySQL 8.0.x (compatible con):
- CodeIgniter 4
- Node.js mysql2 driver
- PHP PDO MySQL

**Configuración por defecto:**
- Character Set: utf8mb4
- Collation: utf8mb4_unicode_ci
- Máx conexiones simultáneas: según plan
- Máx tamaño BD: según plan (Starter: 1GB)

---

## 5. Obtener Credenciales de Conexión

### 5.1 Connection String Completo

En la sección "Information" encontrarás la cadena de conexión lista:

**Formato MySQL/MariaDB:**

```
mysql://ufxxxxxxxxxxxxxxxx:password@innovatech-mysql-xxxx.databases.clever-cloud.com:3306/innovatech_prod_xxxx
```

**Desglosado:**

| Componente | Valor | Descripción |
|-----------|-------|-------------|
| **Protocol** | mysql:// | Protocolo de conexión |
| **Usuario** | ufxxxxxxxxxxxxxxxx | Username generado por Clever Cloud |
| **Contraseña** | password | Contraseña segura de acceso |
| **Host** | innovatech-mysql-xxxx.databases.clever-cloud.com | Servidor MySQL remoto |
| **Puerto** | 3306 | Puerto estándar MySQL |
| **Base de datos** | innovatech_prod_xxxx | BD por defecto |

### 5.2 Guardar Credenciales de Forma Segura

**Archivo .env.local (NO subir a GitHub):**

```env
# Clever Cloud MySQL Credentials
DB_HOST=innovatech-mysql-xxxx.databases.clever-cloud.com
DB_PORT=3306
DB_NAME=innovatech_prod_xxxx
DB_USER=ufxxxxxxxxxxxxxxxx
DB_PASSWORD=your_secure_password_here

# Connection URL (para referencia)
DB_URL=mysql://ufxxxxxxxxxxxxxxxx:password@innovatech-mysql-xxxx.databases.clever-cloud.com:3306/innovatech_prod_xxxx
```

**Gestor de Contraseñas Recomendado:**
- Bitwarden (gratuito y open-source)
- 1Password
- LastPass
- KeePass (offline)

---

## 6. Crear Base de Datos

### 6.1 Entender la Estructura de BD en Clever Cloud

Clever Cloud proporciona:
- **Una base de datos por defecto** con nombre similar a: `innovatech_prod_xxxx`
- Puedes crear **bases de datos adicionales** según el plan
- Todas comparten **el mismo usuario root**

### 6.2 Opción 1: Usar BD Por Defecto (Recomendado para desarrollo)

La base de datos por defecto ya está creada. Simplemente:

1. Ir a sección "Information" en el addon
2. Usar el nombre de BD que se muestra (ej: `innovatech_prod_xxxx`)
3. Usar en tus configuraciones de Render y local

### 6.3 Opción 2: Crear Nueva Base de Datos (Para múltiples entornos)

Si quieres crear una BD adicional específica para producción:

**Método A: Desde MySQL Workbench**

```bash
# 1. Conectarse a Clever Cloud
mysql -h innovatech-mysql-xxxx.databases.clever-cloud.com \
  -u ufxxxxxxxxxxxxxxxx -p

# Ingresa la contraseña cuando se pida

# 2. Crear base de datos
mysql> CREATE DATABASE innovatech_prod 
       CHARACTER SET utf8mb4 
       COLLATE utf8mb4_unicode_ci;

# 3. Verificar creación
mysql> SHOW DATABASES;

# Output esperado:
# +--------------------+
# | Database           |
# +--------------------+
# | information_schema |
# | mysql              |
# | performance_schema |
# | innovatech_prod    |
# +--------------------+

# 4. Salir
mysql> EXIT;
```

**Método B: Desde línea de comandos (comando único)**

```bash
mysql -h innovatech-mysql-xxxx.databases.clever-cloud.com \
  -u ufxxxxxxxxxxxxxxxx -p \
  -e "CREATE DATABASE innovatech_prod CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
```

**Método C: Desde herramienta visual (MySQL Workbench)**

1. Abrir MySQL Workbench
2. Crear nueva conexión:
   - **Connection Name:** Clever Cloud Innovatech
   - **Hostname:** innovatech-mysql-xxxx.databases.clever-cloud.com
   - **Port:** 3306
   - **Username:** ufxxxxxxxxxxxxxxxx
   - **Password:** [tu_contraseña]
3. Click "Test Connection"
4. Si es exitosa, click "OK"
5. En el esquema, click derecho → "Create Schema"
6. Nombre: `innovatech_prod`
7. Charset: utf8mb4
8. Collation: utf8mb4_unicode_ci
9. Click "Apply"

### 6.4 Verificar BD Creada

```bash
mysql -h innovatech-mysql-xxxx.databases.clever-cloud.com \
  -u ufxxxxxxxxxxxxxxxx -p \
  -e "USE innovatech_prod; SHOW TABLES;"

# Output esperado (inicialmente vacío):
# Empty set
```

---

## 7. Crear Tablas y Estructura

### 7.1 Preparar Script SQL

Antes de crear las tablas, necesitas un archivo SQL con la estructura.

**Crear archivo `schema.sql` localmente:**

```sql
-- schema.sql - Estructura de Base de Datos Innovatech
-- Proyecto: Innovatech Dynamics
-- Fecha: Diciembre 2025
-- MySQL Version: 8.0+

-- Tabla de Usuarios
CREATE TABLE IF NOT EXISTS users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  first_name VARCHAR(100),
  last_name VARCHAR(100),
  role ENUM('admin', 'user', 'moderator') DEFAULT 'user',
  is_active BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  INDEX idx_email (email),
  INDEX idx_role (role)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- Tabla de Productos
CREATE TABLE IF NOT EXISTS products (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  description TEXT,
  price DECIMAL(10, 2) NOT NULL,
  stock INT DEFAULT 0,
  sku VARCHAR(100) UNIQUE,
  category_id INT,
  is_active BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  INDEX idx_category (category_id),
  INDEX idx_sku (sku)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- Tabla de Categorías
CREATE TABLE IF NOT EXISTS categories (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(255) NOT NULL UNIQUE,
  description TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- Tabla de Pedidos
CREATE TABLE IF NOT EXISTS orders (
  id INT AUTO_INCREMENT PRIMARY KEY,
  user_id INT NOT NULL,
  order_number VARCHAR(50) UNIQUE NOT NULL,
  status ENUM('pending', 'processing', 'shipped', 'delivered', 'cancelled') DEFAULT 'pending',
  total_amount DECIMAL(12, 2) NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id),
  INDEX idx_user (user_id),
  INDEX idx_status (status),
  INDEX idx_created (created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- Tabla de Items de Pedidos
CREATE TABLE IF NOT EXISTS order_items (
  id INT AUTO_INCREMENT PRIMARY KEY,
  order_id INT NOT NULL,
  product_id INT NOT NULL,
  quantity INT NOT NULL,
  unit_price DECIMAL(10, 2) NOT NULL,
  total_price DECIMAL(12, 2) NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (order_id) REFERENCES orders(id),
  FOREIGN KEY (product_id) REFERENCES products(id),
  INDEX idx_order (order_id),
  INDEX idx_product (product_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- Tabla de Pagos
CREATE TABLE IF NOT EXISTS payments (
  id INT AUTO_INCREMENT PRIMARY KEY,
  order_id INT NOT NULL UNIQUE,
  reference_id VARCHAR(100),
  amount DECIMAL(12, 2) NOT NULL,
  method ENUM('credit_card', 'debit_card', 'bank_transfer', 'cash') NOT NULL,
  status ENUM('pending', 'approved', 'declined', 'refunded') DEFAULT 'pending',
  response_data JSON,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  FOREIGN KEY (order_id) REFERENCES orders(id),
  INDEX idx_status (status),
  INDEX idx_reference (reference_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- Tabla de Auditoría (logs de cambios)
CREATE TABLE IF NOT EXISTS audit_logs (
  id INT AUTO_INCREMENT PRIMARY KEY,
  user_id INT,
  entity_type VARCHAR(100) NOT NULL,
  entity_id INT NOT NULL,
  action ENUM('create', 'update', 'delete') NOT NULL,
  changes JSON,
  ip_address VARCHAR(45),
  user_agent TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id),
  INDEX idx_entity (entity_type, entity_id),
  INDEX idx_created (created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

### 7.2 Opción A: Ejecutar Script SQL desde Terminal

**Paso 1: Guardar schema.sql localmente**

Crear archivo en tu proyecto: `database/schema.sql`

**Paso 2: Ejecutar script**

```bash
# Desde terminal local
mysql -h innovatech-mysql-xxxx.databases.clever-cloud.com \
  -u ufxxxxxxxxxxxxxxxx -p \
  innovatech_prod < path/to/schema.sql

# Cuando pida contraseña, ingrésala
```

**Paso 3: Verificar creación**

```bash
mysql -h innovatech-mysql-xxxx.databases.clever-cloud.com \
  -u ufxxxxxxxxxxxxxxxx -p \
  -e "USE innovatech_prod; SHOW TABLES;"

# Output esperado:
# +------------------------+
# | Tables_in_innovatech_prod |
# +------------------------+
# | users                  |
# | products               |
# | categories             |
# | orders                 |
# | order_items            |
# | payments               |
# | audit_logs             |
# +------------------------+
```

### 7.3 Opción B: Usar Migraciones CodeIgniter 4

**En el proyecto Web (CodeIgniter 4):**

```bash
# 1. Ir al directorio del proyecto
cd Innovatech---MVC-V.2.0

# 2. Actualizar .env con credenciales Clever Cloud
# Editar archivo .env:
database.default.hostname = innovatech-mysql-xxxx.databases.clever-cloud.com
database.default.database = innovatech_prod
database.default.username = ufxxxxxxxxxxxxxxxx
database.default.password = [tu_contraseña]

# 3. Ejecutar migraciones
php spark migrate

# Output esperado:
# Running migrations...
# Migrations completed successfully
```

### 7.4 Opción C: MySQL Workbench (Visual)

1. Conectar a Clever Cloud (como se explicó en 6.3)
2. Expandir la conexión → innovatech_prod
3. Click derecho en "Tables" → "Create Table"
4. Copiar estructura de cada tabla del schema.sql
5. Aplicar cambios

---

## 8. Verificación de Conectividad

### 8.1 Test Básico de Conexión

**Desde terminal local:**

```bash
# Conectarse sin ejecutar comandos
mysql -h innovatech-mysql-xxxx.databases.clever-cloud.com \
  -u ufxxxxxxxxxxxxxxxx -p

# Cuando se abre el prompt mysql, ejecutar:
mysql> SELECT 1;

# Output esperado:
# +---+
# | 1 |
# +---+
# | 1 |
# +---+

# Salir
mysql> EXIT;
```

### 8.2 Verificar Credenciales Específicas

```bash
# Test con comando único (útil para scripts)
mysql -h innovatech-mysql-xxxx.databases.clever-cloud.com \
  -u ufxxxxxxxxxxxxxxxx \
  -p"tu_contraseña" \
  -e "SELECT DATABASE();"

# Output esperado:
# +------------------+
# | DATABASE()       |
# +------------------+
# | innovatech_prod  |
# +------------------+
```

### 8.3 Prueba de Lectura/Escritura

```bash
# Crear tabla de prueba
mysql -h innovatech-mysql-xxxx.databases.clever-cloud.com \
  -u ufxxxxxxxxxxxxxxxx -p innovatech_prod \
  -e "CREATE TABLE test_connection (id INT AUTO_INCREMENT PRIMARY KEY, message VARCHAR(255));"

# Insertar datos
mysql -h innovatech-mysql-xxxx.databases.clever-cloud.com \
  -u ufxxxxxxxxxxxxxxxx -p innovatech_prod \
  -e "INSERT INTO test_connection (message) VALUES ('Conexión exitosa');"

# Leer datos
mysql -h innovatech-mysql-xxxx.databases.clever-cloud.com \
  -u ufxxxxxxxxxxxxxxxx -p innovatech_prod \
  -e "SELECT * FROM test_connection;"

# Output esperado:
# +----+------------------------+
# | id | message               |
# +----+------------------------+
# | 1  | Conexión exitosa      |
# +----+------------------------+

# Limpiar tabla de prueba
mysql -h innovatech-mysql-xxxx.databases.clever-cloud.com \
  -u ufxxxxxxxxxxxxxxxx -p innovatech_prod \
  -e "DROP TABLE test_connection;"
```

### 8.4 Verificación desde Aplicaciones Render

**Para CodeIgniter 4 (Web):**

Agregar test endpoint en controller:

```php
// app/Controllers/HealthController.php
<?php namespace App\Controllers;

class HealthController extends BaseController
{
    public function database()
    {
        try {
            $db = \Config\Database::connect();
            $result = $db->query('SELECT 1')->getRow();
            
            return $this->response->setJSON([
                'status' => 'ok',
                'message' => 'Database connection successful',
                'timestamp' => date('Y-m-d H:i:s')
            ]);
        } catch (\Exception $e) {
            return $this->response->setJSON([
                'status' => 'error',
                'message' => $e->getMessage()
            ], 500);
        }
    }
}
```

**Acceder desde navegador:**
```
GET https://innovatech-mvc-v-2-0.onrender.com/health/database
```

**Para Node.js API:**

Agregar test endpoint en routes:

```javascript
// routes/health.js
router.get('/db', async (req, res) => {
  try {
    const connection = await mysql.createConnection({
      host: process.env.DB_HOST,
      user: process.env.DB_USER,
      password: process.env.DB_PASSWORD,
      database: process.env.DB_NAME
    });
    
    const [rows] = await connection.query('SELECT 1');
    await connection.end();
    
    res.json({
      status: 'ok',
      message: 'Database connection successful',
      timestamp: new Date().toISOString()
    });
  } catch (error) {
    res.status(500).json({
      status: 'error',
      message: error.message
    });
  }
});
```

**Acceder desde terminal:**
```bash
curl https://innovatech-api.onrender.com/health/db
```

---

## 9. Configurar Backups Automáticos

### 9.1 Acceder a Sección Backups

En dashboard del addon Clever Cloud:

1. Sección "Backups" o "Backup"
2. Se mostrarán los backups existentes y opciones de configuración

### 9.2 Configurar Política de Backups

**Parámetros recomendados:**

```
Frecuencia: Diaria (23:00 UTC recomendado)
Retención: 30 días (mínimo 7 días)
Tipo: Automático
Ubicación: Mismo datacenter (por defecto)
```

### 9.3 Realizar Backup Manual

**Desde Clever Cloud Console:**

1. Sección "Backups"
2. Click en "Backup Now" o "Create Backup"
3. Esperar confirmación (2-5 minutos)
4. Backup aparecerá en lista

**Desde línea de comandos (usando mysqldump):**

```bash
# Crear backup local
mysqldump -h innovatech-mysql-xxxx.databases.clever-cloud.com \
  -u ufxxxxxxxxxxxxxxxx -p \
  innovatech_prod > backup_innovatech_$(date +%Y%m%d_%H%M%S).sql

# El archivo se guardará como: backup_innovatech_20251206_150000.sql

# Verificar tamaño
ls -lh backup_innovatech_*.sql
```

### 9.4 Restaurar desde Backup

**Desde Clever Cloud Console:**

1. Sección "Backups"
2. Seleccionar backup deseado
3. Click "Restore"
4. Confirmar (operación destructiva)
5. Esperar completación

**Desde línea de comandos:**

```bash
# Restaurar desde archivo local
mysql -h innovatech-mysql-xxxx.databases.clever-cloud.com \
  -u ufxxxxxxxxxxxxxxxx -p \
  innovatech_prod < backup_innovatech_20251206_150000.sql
```

---

## 10. Monitoreo y Mantenimiento

### 10.1 Acceder a Métricas

En sección "Monitoring" verás:

- **CPU Usage:** Porcentaje de CPU utilizado
- **Memory Usage:** MB de memoria utilizada
- **Disk Usage:** GB de almacenamiento usado/total
- **Connections:** Número de conexiones simultáneas
- **Query Performance:** Gráficos de queries lentas

### 10.2 Interpre Métricas Normales

| Métrica | Valor Normal | Alerta |
|---------|-------------|--------|
| **CPU** | < 50% | > 80% |
| **Memory** | < 500 MB | > 800 MB |
| **Disk** | < 70% | > 90% |
| **Conexiones** | 5-20 | > 100 |

### 10.3 Optimización de Consultas

**Identificar queries lentas:**

```bash
# Conectarse y habilitar slow query log
mysql -h innovatech-mysql-xxxx.databases.clever-cloud.com \
  -u ufxxxxxxxxxxxxxxxx -p

mysql> SET GLOBAL slow_query_log = 'ON';
mysql> SET GLOBAL long_query_time = 2;

# Ver queries lentas
mysql> SELECT * FROM mysql.slow_log LIMIT 10;
```

**Crear índices para optimización:**

```sql
-- Agregar índices a columnas frecuentemente consultadas
ALTER TABLE users ADD INDEX idx_email (email);
ALTER TABLE orders ADD INDEX idx_user_id (user_id);
ALTER TABLE orders ADD INDEX idx_status (status);
ALTER TABLE order_items ADD INDEX idx_order_id (order_id);
```

### 10.4 Logs de Actividad

En sección "Logs":

- Ver todas las operaciones realizadas
- Conexiones exitosas/fallidas
- Cambios de configuración
- Errores y excepciones

---

## 11. Integración con Render

### 11.1 Configurar Web (CodeIgniter 4) en Render

**Dashboard Render → innovatech-web → Settings → Environment:**

Agregar variables de Clever Cloud:

```
database.default.hostname = innovatech-mysql-xxxx.databases.clever-cloud.com
database.default.port = 3306
database.default.database = innovatech_prod
database.default.username = ufxxxxxxxxxxxxxxxx
database.default.password = [tu_contraseña]
database.default.DBDriver = MySQLi
```

**Verificar conectividad:**

```bash
# Acceder a la app web
curl https://innovatech-mvc-v-2-0.onrender.com/health/database

# Respuesta esperada:
# {"status":"ok","message":"Database connection successful",...}
```

### 11.2 Configurar API (Node.js) en Render

**Dashboard Render → innovatech-api → Settings → Environment:**

Agregar variables de Clever Cloud:

```
DB_HOST = innovatech-mysql-xxxx.databases.clever-cloud.com
DB_PORT = 3306
DB_NAME = innovatech_prod
DB_USER = ufxxxxxxxxxxxxxxxx
DB_PASSWORD = [tu_contraseña]
```

**Verificar conectividad:**

```bash
# Test endpoint de salud BD
curl https://innovatech-api.onrender.com/health/db

# Respuesta esperada:
# {"status":"ok","message":"Database connection successful",...}
```

### 11.3 Verificar Logs de Conexión

**En Clever Cloud Addon:**

Sección "Logs" → Buscar menciones de:
- "Connection successful"
- "New connection from"
- Timestamp de accesos recientes

**En Render Logs:**

- Web: Dashboard → innovatech-web → Logs
- API: Dashboard → innovatech-api → Logs

Buscar líneas como:
```
Connected to database
Database: innovatech_prod
Host: innovatech-mysql-xxxx.databases.clever-cloud.com
```

---

## 12. Troubleshooting

### Problema: "Connection refused"

**Causas posibles:**

1. Host incorrecto
2. Puerto no es 3306
3. Contraseña errónea
4. Usuario no existe
5. BD inaccesible

**Solución:**

```bash
# Verificar credenciales en Clever Cloud Console
# Ir a: Addon → Information → Verificar cada campo

# Test con telnet (si está disponible)
telnet innovatech-mysql-xxxx.databases.clever-cloud.com 3306

# Si tienes conexión, verá un prompt MySQL
# Si no tiene conexión, verá "Unable to connect"

# Probar con conexión local primero
mysql -h localhost -u root -p
# (esto te ayuda a verificar que MySQL Client funciona)
```

### Problema: "Access denied for user"

**Causa:** Contraseña o usuario incorrectos

**Solución:**

```bash
# Copiar exactamente las credenciales de Clever Cloud Console
# Notar que pueden tener caracteres especiales: @, !, #, $, etc.

# Si tienen caracteres especiales, proteger con comillas:
mysql -h host -u "usuario@especial" -p "contraseña!especial" innovatech_prod
```

### Problema: "Unknown database"

**Causa:** Nombre de BD incorrecto

**Solución:**

```bash
# Listar todas las BD disponibles
mysql -h innovatech-mysql-xxxx.databases.clever-cloud.com \
  -u ufxxxxxxxxxxxxxxxx -p \
  -e "SHOW DATABASES;"

# Usar el nombre exacto que aparece en la lista
```

### Problema: "No route to host"

**Causa:** Firewall o red bloqueando conexión

**Solución:**

```bash
# Verificar que puerto 3306 está abierto
# Contactar con proveedor de internet si tienes firewall personal

# Intentar desde otro lugar (café, otro wifi) para diagnosticar

# Clever Cloud: Verificar que IP está whitelistada (si aplica)
```

### Problema: "Out of disk space"

**Causa:** BD ha alcanzado límite del plan

**Solución:**

```bash
# Ver tamaño actual
mysql -h ... -u ... -p -e "SELECT table_schema AS 'Database', 
  ROUND(SUM(data_length + index_length) / 1024 / 1024, 2) AS 'Size in MB' 
  FROM information_schema.tables GROUP BY table_schema;"

# Opciones:
# 1. Limpiar datos antiguos
# 2. Aumentar plan de Clever Cloud
# 3. Optimizar tablas
```

---

## 13. Checklist de Despliegue

### Pre-Despliegue ✓

- [ ] Cuenta Clever Cloud activa y verificada
- [ ] Addon MySQL creado y accesible
- [ ] Credenciales anotadas de forma segura
- [ ] Herramientas locales instaladas (mysql client)
- [ ] Archivo schema.sql preparado
- [ ] CodeIgniter 4 preparado con migraciones
- [ ] Node.js API configurada

### Configuración de BD ✓

- [ ] Base de datos `innovatech_prod` creada
- [ ] Todas las tablas creadas correctamente
- [ ] Índices agregados para optimización
- [ ] Permisos configurados correctamente
- [ ] Character set: utf8mb4
- [ ] Collation: utf8mb4_unicode_ci

### Verificación ✓

- [ ] Conexión desde terminal local exitosa
- [ ] Test de lectura/escritura exitoso
- [ ] Conexión desde CodeIgniter funciona
- [ ] Conexión desde Node.js API funciona
- [ ] Backups automáticos configurados
- [ ] Logs limpios sin errores

### Integración Render ✓

- [ ] Variables de entorno en innovatech-web
- [ ] Variables de entorno en innovatech-api
- [ ] Health check endpoints funcionan
- [ ] Logs de Render muestran conexión BD exitosa

### Monitoreo ✓

- [ ] Métricas de Clever Cloud monitoreadas
- [ ] Alertas configuradas (si aplica)
- [ ] Backups verificados y restaurables
- [ ] Plan de escalabilidad definido

---

## Recursos Adicionales

### Enlaces Útiles

- **Clever Cloud Documentation:** https://www.clever-cloud.com/doc/
- **Clever Cloud MySQL Guide:** https://www.clever-cloud.com/doc/addons/mysql/
- **MySQL 8.0 Reference:** https://dev.mysql.com/doc/refman/8.0/en/
- **CodeIgniter 4 Database:** https://codeigniter.com/user_guide/database/index.html
- **Node.js mysql2:** https://github.com/sidorares/node-mysql2

### Herramientas Recomendadas

| Herramienta | Tipo | Descripción |
|------------|------|-------------|
| **MySQL Workbench** | GUI | Gestión visual de BD (gratuito) |
| **DBeaver** | GUI | Cliente universal de BD (gratuito) |
| **HeidiSQL** | GUI | Cliente MySQL/MariaDB (gratuito) |
| **DataGrip** | IDE | IDE especializado (pago) |
| **mysql-cli** | CLI | Cliente línea de comandos (incluido) |

### Contacto y Soporte

| Componente | Soporte |
|-----------|---------| 
| **Clever Cloud** | https://www.clever-cloud.com/support/ |
| **MySQL** | https://dev.mysql.com/support/ |
| **CodeIgniter** | https://github.com/codeigniter4/CodeIgniter4/issues |
| **Node.js mysql2** | https://github.com/sidorares/node-mysql2/issues |

---

**Documento Completado:** Diciembre 06, 2025  
**Versión:** 1.0  
**Clasificación:** Guía Técnica de Base de Datos  
**Próxima Revisión:** Enero 2026
