**Fecha:** 25 de noviembre de 2025  
**Versión:** 1.0  


## 1. Introducción
El presente documento detalla la estrategia y el plan de ejecución para la automatización de pruebas del sistema E-Commerce (InnovaTech). Este plan se ha diseñado basándose en el análisis de las trazas de ejecución previas (CSV) y los requisitos de pruebas funcionales y de carga ya identificados.

## 2. Objetivos
*   Garantizar la estabilidad y funcionalidad de los módulos críticos: Autenticación, Navegación de Productos, Gestión de Usuario y PQRS.
*   Validar el comportamiento del sistema bajo condiciones de estrés y carga alta (10,000 peticiones).
*   Establecer una regresión automatizada para futuras integraciones (CI/CD).

## 3. Alcance

### 3.1. Módulos In-Scope
Basado en el análisis de uso y requisitos, los siguientes módulos están dentro del alcance:

1.  **Autenticación y Seguridad**
    *   Login (Inicio de sesión)
    *   Logout (Cierre de sesión)
    *   Gestión de sesiones (Timeout, Bloqueos)
2.  **Navegación y Catálogo (Home)**
    *   Listado de productos
    *   Visualización de detalle de producto
    *   Filtrado y búsqueda
    *   Sección de Ofertas
3.  **Gestión de Usuario**
    *   Perfil de usuario
    *   Mis Compras (Historial)
4.  **Atención al Cliente**
    *   PQRS (Peticiones, Quejas, Reclamos y Sugerencias)

### 3.2. Tipos de Pruebas
*   **Pruebas Funcionales Automatizadas (E2E):** Validación de flujos de negocio en la interfaz de usuario.
*   **Pruebas de Rendimiento (Performance):** Validación de tiempos de respuesta y concurrencia.
*   **Pruebas de API (Opcional):** Validación directa de endpoints (`/login`, `/pqrs`, etc.) identificados en los logs.

## 4. Herramientas y Tecnologías Sugeridas

| Tipo de Prueba | Herramienta Recomendada | Justificación |
| :--- | :--- | :--- |
| **Automatización Web (E2E)** | **Cypress** o **Selenium WebDriver** | Manejo robusto del DOM y fácil integración con reportes. |
| **Pruebas de Carga** | **JMeter** o **k6** | Capacidad para simular los hilos de ejecución observados en el CSV (Thread Groups) y alcanzar las 10,000 peticiones requeridas. |
| **Lenguaje de Scripting** | **JavaScript / Python** | Alta compatibilidad con las herramientas sugeridas. |
| **CI/CD** | **GitHub Actions / Jenkins** | Para ejecución desatendida tras cada despliegue. |
| **Gestión de Datos** | **Archivos CSV/JSON** | Reutilización del formato actual `prueba_login.csv` para *Data Driven Testing*. |

## 5. Estrategia de Pruebas

### 5.1. Automatización Funcional (Data-Driven)
Se utilizarán archivos CSV para inyectar datos de prueba en los scripts de automatización, cubriendo escenarios positivos y negativos.

#### Escenarios de Login (Prioridad Alta)
*   **TC-AUTH-01:** Login exitoso (Usuario y contraseña correctos).
*   **TC-AUTH-02:** Login fallido (Usuario y contraseña incorrectos).
*   **TC-AUTH-03:** Validación de campos obligatorios (Usuario vacío).
*   **TC-AUTH-04:** Validación de campos obligatorios (Contraseña vacía).
*   **TC-AUTH-05:** Verificación de seguridad (Usuario inactivo o bloqueado).

#### Escenarios de Navegación y Usuario
*   **TC-HOME-01:** Carga correcta del Home y visualización de banners.
*   **TC-PROD-01:** Listar productos y verificar paginación (si aplica).
*   **TC-PROD-02:** Ver detalle de producto (precio, descripción, imágenes).
*   **TC-PROD-03:** Filtrado de productos por categorías/precio.
*   **TC-USER-01:** Acceso a "Mi Perfil" y validación de datos personales.
*   **TC-USER-02:** Visualización del historial en "Mis Compras".
*   **TC-PQRS-01:** Envío y listado de PQRS.

### 5.2. Pruebas de Rendimiento y Carga
Se configurarán "Thread Groups" (Grupos de Hilos) similares a los detectados en el análisis del CSV (`Thread Group 1-1`) para simular concurrencia.

*   **Escenario de Carga - Login:**
    *   **Meta:** 10,000 peticiones concurrentes/secuenciales.
    *   **Métrica de éxito:** Tasa de error < 1%, Tiempo de respuesta < 2s (Promedio).
*   **Escenario de Carga - Visualización Home:**
    *   **Meta:** 10,000 peticiones de visualización.
    *   **Validación:** Renderizado correcto de elementos estáticos y dinámicos bajo estrés.
*   **Escenario de Estrés - Transaccional:**
    *   Navegación fluida entre `Login -> Home -> Ver Producto -> Mis Compras` bajo carga moderada.

## 6. Matriz de Cobertura de Pruebas (Resumen)

| ID | Módulo | Descripción | Tipo | Fuente de Datos |
|:---|:---|:---|:---|:---|
| **001** | Login | Autenticación Happy Path | E2E / Funcional | `data_users_valid.csv` |
| **002** | Login | Autenticación Fallida (Credenciales, Vacíos, Bloqueos) | E2E / Funcional | `data_users_invalid.csv` |
| **003** | Login | Stress Test (10k peticiones) | Performance | `JMeter Config` |
| **004** | Home | Visualización Home (10k peticiones) | Performance | N/A |
| **005** | Productos | Carga y Listado de Productos | E2E | N/A |
| **006** | Productos | Detalle de Producto | E2E | N/A |
| **007** | Productos | Filtros de Búsqueda | E2E | `data_search_terms.csv` |
| **008** | Perfil | Visualización de Perfil y Mis Compras | E2E | `data_users_valid.csv` |
| **009** | PQRS | Gestión de Peticiones/Quejas | E2E | `data_pqrs.csv` |

## 7. Entregables
1.  Repositorio de código con scripts de prueba (E2E).
2.  Scripts de JMeter (`.jmx`) para pruebas de carga.
3.  Reporte de ejecución automatizada (HTML/Dashboard).
4.  Wiki actualizada con guías de ejecución.
