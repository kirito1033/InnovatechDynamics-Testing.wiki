## Plataforma E-Commerce Innovatech Dynamics

---

## Historial de Versiones

| Versión | Fecha | Autor | Descripción del Cambio |
|---------|-------|-------|------------------------|
| 1.0 | 05/11/2025 | Equipo de Desarrollo | Creación del documento |
| 1.1 | 05/11/2025 | Equipo de Desarrollo | Actualización arquitectura: MVC y API desde Git, BD externa |
| 1.2 | 16/11/2025 | Equipo de Desarrollo | Modificación: Despliegue desde Git en lugar de Docker |

---

## Tabla de Contenidos

1. [Introducción](#introducción)
2. [Propósito y Alcance](#propósito-y-alcance)
3. [Cronograma Detallado por Fases](#cronograma-detallado-por-fases)
4. [Entregables por Fase](#entregables-por-fase)
5. [Infraestructura y Despliegue](#infraestructura-y-despliegue)
6. [Seguridad en Despliegue](#seguridad-en-despliegue)
7. [Plan de Mitigación de Riesgos](#plan-de-mitigación-de-riesgos)
8. [Recursos y Responsables](#recursos-y-responsables)
9. [Criterios de Éxito](#criterios-de-éxito)
10. [Comunicación y Reportes](#comunicación-y-reportes)
11. [Plan de Rollback](#plan-de-rollback)
12. [Checklist de Go-Live](#checklist-de-go-live)

---

## Introducción

El presente documento define las fases, tareas, responsables y plazos necesarios para la exitosa puesta en marcha del sistema de información E-Commerce Innovatech. El proyecto consiste en la implementación de una plataforma web y móvil integrada con backend RESTful, con migracion de base de datos hacia el servidoe de clever-cloud,  puesta en producción.

### Información del Proyecto

- **Proyecto:** Sistema E-Commerce Innovatech Dynamics
- **Objetivo Principal:** Implantar plataforma web e-commerce integrada con arquitectura MVC (CodeIgniter 4), API Backend (Node.js), aplicación móvil (Flutter), integración con Factus (facturación electrónica) y PayU (pasarela de pagos)
- **Arquitectura de Despliegue:** Aplicaciones desplegadas desde Git sobre Debian 12, base de datos MySQL en servidor externo
- **Fecha de Inicio Estimada:** 16/11/2025
- **Fecha de Puesta en Vivo (Go-Live) Objetivo:** 28/01/2026
- **Duración Total:** 12 semanas

---

## Propósito y Alcance

### Propósito

Definir el plan de implantación que garantice la transición ordenada y controlada del sistema Innovatech desde ambiente de desarrollo a producción, minimizando riesgos operativos e impactando positivamente en la continuidad del negocio.

### Alcance

**Incluye:**
- Configuración de servidor Debian 12 con stack LAMP y Node.js
- Despliegue de aplicación web (CodeIgniter 4) clonada desde repositorio Git
- Despliegue de API Backend (Node.js) clonada desde repositorio Git
- Configuración de MySQL externo y conectividad
- Migración de base de datos MySQL con validación completa
- Integración con servicios externos (Factus y PayU)
- Configuración de infraestructura (firewall, reverse proxy, SSL/TLS)
- Capacitación de usuarios finales
- Pruebas de aceptación de usuario (UAT)

**Excluye:**
- Desarrollo de funcionalidades adicionales durante la fase de despliegue
- Migración de datos históricos no críticos
- Configuración de redundancia/alta disponibilidad (fase posterior)

---

## Resumen de Hitos del Proyecto

| Hito Clave | Fecha Objetivo | Semana | Estado |
|-----------|----------------|--------|--------|
| Aprobación de Alcance y Configuración Inicial | 12/11/2025 | 1-2 | Pendiente |
| Instalación Completa de Entorno LAMP/Node.js sobre Debian | 26/11/2025 | 3-4 | Pendiente |
| Finalización de Integración con APIs Externas | 10/12/2025 | 5-6 | Pendiente |
| Carga y Validación de Datos Maestros (80% muestra) | 24/12/2025 | 7-8 | Pendiente |
| Aprobación de Pruebas UAT (Usuarios Finales) | 07/01/2026 | 9-10 | Pendiente |
| Período de Estabilización en Producción | 21/01/2026 | 11 | Pendiente |
| **PUESTA EN VIVO (GO-LIVE)** | **28/01/2026** | **12** | **Pendiente** |

---

## Cronograma Detallado por Fases

### FASE I: PLANIFICACIÓN, APROVISIONAMIENTO E INFRAESTRUCTURA (Semanas 1 - 4)

Configuración de la infraestructura técnica completa sobre Debian con LAMP, Node.js y validación de requerimientos.

#### I.1 Aprovisionamiento de Servidor y Configuración Inicial

| ID | Tarea | Responsable | Inicio | Fin | Duración | Dependencia |
|----|-------|------------|--------|-----|----------|------------|
| 1.1 | Definición final de arquitectura con todas partes interesadas | Arquitecto de Software | S1-D1 | S1-D2 | 1 día | Ninguna |
| 1.2 | Provisión de servidor Debian 12 para aplicaciones (físico o VPS cloud) | DevOps/IT | S1-D2 | S1-D3 | 1 día | 1.1 |
| 1.3 | Provisión de servidor dedicado para MySQL externo | DevOps/IT | S1-D2 | S1-D3 | 1 día | 1.1 |
| 1.4 | Adquisición y configuración de dominio DNS | IT | S1-D3 | S1-D4 | 1 día | Ninguna |
| 1.5 | Configuración de red privada entre servidor de aplicaciones y servidor MySQL | DevOps/IT | S1-D4 | S2-D1 | 2 días | 1.2, 1.3 |
| 1.6 | Solicitud y configuración de certificados SSL/TLS (Let's Encrypt) | DevOps/IT | S2-D1 | S2-D2 | 1 día | 1.4 |

**Entregables Fase I.1:**
- ✓ Servidores aprovisionados y accesibles
- ✓ Red privada configurada entre servidor de aplicaciones y MySQL
- ✓ Dominios y subdominios configurados
- ✓ Certificados SSL/TLS emitidos
- ✓ Documento de configuración de infraestructura

#### I.2 Instalación de Debian y Stack Tecnológico

| ID | Tarea | Responsable | Inicio | Fin | Duración | Dependencia |
|----|-------|------------|--------|-----|----------|------------|
| 1.7 | Instalación de Debian 12 (Bookworm) en servidor de aplicaciones | DevOps/IT | S2-D2 | S2-D3 | 1 día | 1.2 |
| 1.8 | Actualización de paquetes del sistema (apt update && upgrade) | DevOps/IT | S2-D3 | S2-D3 | 0.5 días | 1.7 |
| 1.9 | Instalación de Apache2, PHP 8.0+ y módulos necesarios | DevOps/IT | S2-D3 | S2-D4 | 1 día | 1.8 |
| 1.10 | Instalación de Node.js 18+ y npm | DevOps/IT | S2-D4 | S2-D5 | 0.5 días | 1.9 |
| 1.10b | Instalación de Git y configuración de credenciales | DevOps/IT | S2-D5 | S2-D5 | 0.5 días | 1.10 |
| 1.11 | Instalación de MySQL 8.0+ en servidor dedicado externo | DBA Senior | S2-D3 | S2-D5 | 2 días | 1.3 |
| 1.12 | Creación de base de datos innovatech_db y usuarios con permisos mínimos | DBA Senior | S2-D5 | S3-D1 | 1 día | 1.11 |
| 1.13 | Configuración de bind-address en MySQL para permitir conexiones externas | DBA Senior | S3-D1 | S3-D1 | 0.5 días | 1.12 |
| 1.14 | Prueba de conectividad desde servidor de aplicaciones hacia MySQL externo | DevOps/IT | S3-D1 | S3-D2 | 1 día | 1.5, 1.13 |

**Entregables Fase I.2:**
- ✓ Debian 12 instalado y actualizado
- ✓ Apache2, PHP 8.0+ y módulos instalados
- ✓ Node.js 18+ y npm instalados
- ✓ Git configurado con acceso a repositorios
- ✓ MySQL externo accesible desde servidor de aplicaciones
- ✓ Base de datos innovatech_db creada
- ✓ Documento de configuración de software

#### I.3 Configuración de Seguridad y Cumplimiento Normativo

| ID | Tarea | Responsable | Inicio | Fin | Duración | Dependencia |
|----|-------|------------|--------|-----|----------|------------|
| 1.18 | Creación de política de respaldos automatizados (diarios + incrementales) | DBA Senior | S3-D5 | S4-D1 | 1 día | 1.12 |
| 1.19 | Configuración de monitoreo y alertas (Netdata o Prometheus) | DevOps/IT | S4-D1 | S4-D2 | 1 día | 1.9, 1.11 |
| 1.20 | Validación de seguridad: escaneo de puertos, vulnerabilidades | Especialista QA | S4-D2 | S4-D3 | 1 día | 1.15, 1.16 |

**Entregables Fase I.3:**
- ✓ Política de respaldos documentada e implementada
- ✓ Alertas de monitoreo activas

---

### FASE II: DESPLIEGUE DE COMPONENTES DE APLICACIÓN (Semanas 5 - 8)

Implementación de los componentes principales en contenedores Docker: aplicación web MVC y API backend.

#### II.1 Despliegue de Aplicación Web MVC (CodeIgniter 4)

| ID | Tarea | Responsable | Inicio | Fin | Duración | Dependencia |
|----|-------|------------|--------|-----|----------|------------|
| 2.1 | Creación de repositorio Git para aplicación CodeIgniter 4 | Desarrollador Backend | S5-D1 | S5-D1 | 0.5 días | Ninguna |
| 2.2 | Configuración de archivo .gitignore y estructura de branches | Desarrollador Backend | S5-D1 | S5-D2 | 1 día | 2.1 |
| 2.3 | Push de código CodeIgniter 4 a repositorio remoto | Desarrollador Backend | S5-D2 | S5-D2 | 0.5 días | 2.2 |
| 2.4 | Clonado de repositorio en servidor Debian (/var/www/innovatech-web) | DevOps/IT | S5-D2 | S5-D3 | 1 día | 1.10b, 2.3 |
| 2.5 | Instalación de dependencias con Composer | DevOps/IT | S5-D3 | S5-D3 | 0.5 días | 2.4 |
| 2.6 | Configuración de variables de entorno (.env) para producción | DevOps/IT | S5-D3 | S5-D4 | 1 día | 2.4 |
| 2.7 | Configuración de Virtual Host en Apache2 | DevOps/IT | S5-D4 | S5-D5 | 1 día | 2.6 |
| 2.8 | Configuración de permisos para directorios writable/ y uploads/ | DevOps/IT | S5-D5 | S6-D1 | 1 día | 2.7 |
| 2.9 | Validación de acceso a MySQL externo desde aplicación web | DBA Senior | S6-D1 | S6-D2 | 1 día | 1.14, 2.6 |
| 2.10 | Pruebas básicas de conectividad HTTP de la aplicación | Especialista QA | S6-D2 | S6-D3 | 1 día | 2.7 |

**Entregables Fase II.1:**
- ✓ Repositorio Git innovatech-web configurado
- ✓ Aplicación CodeIgniter 4 clonada en /var/www/innovatech-web
- ✓ Virtual Host Apache configurado
- ✓ Conexión a MySQL externa verificada
- ✓ Permisos de directorios configurados
- ✓ Aplicación accesible vía HTTP

#### II.2 Despliegue de API Backend (Node.js)

| ID | Tarea | Responsable | Inicio | Fin | Duración | Dependencia |
|----|-------|------------|--------|-----|----------|------------|
| 2.11 | Creación de repositorio Git para API Node.js/Express | Desarrollador Backend | S5-D1 | S5-D1 | 0.5 días | Ninguna |
| 2.12 | Configuración de archivo .gitignore y estructura de proyecto | Desarrollador Backend | S5-D1 | S5-D2 | 1 día | 2.11 |
| 2.13 | Push de código Node.js/Express a repositorio remoto | Desarrollador Backend | S5-D2 | S5-D2 | 0.5 días | 2.12 |
| 2.14 | Clonado de repositorio en servidor Debian (/opt/innovatech-api) | DevOps/IT | S5-D2 | S5-D3 | 1 día | 1.10b, 2.13 |
| 2.15 | Instalación de dependencias con npm install | DevOps/IT | S5-D3 | S5-D4 | 1 día | 2.14 |
| 2.16 | Configuración de variables de entorno (.env) para producción | DevOps/IT | S5-D4 | S5-D5 | 1 día | 2.14 |
| 2.17 | Configuración de PM2 para gestión de procesos Node.js | DevOps/IT | S5-D5 | S6-D1 | 1 día | 2.15 |
| 2.18 | Configuración de PM2 para inicio automático al reinicio del servidor | DevOps/IT | S6-D1 | S6-D1 | 0.5 días | 2.17 |
| 2.19 | Validación de acceso a MySQL externo desde API | DBA Senior | S6-D1 | S6-D2 | 1 día | 1.14, 2.16 |
| 2.20 | Pruebas de endpoints API con Postman/Swagger | Especialista QA | S6-D2 | S6-D3 | 1 día | 2.17 |
| 2.21 | Validación de tokens JWT y autenticación | Especialista QA | S6-D3 | S6-D4 | 1 día | 2.16 |
| 2.22 | Pruebas de integración web ↔ API | Especialista QA | S6-D4 | S7-D1 | 2 días | 2.10, 2.21 |

**Entregables Fase II.2:**
- ✓ Repositorio Git innovatech-api configurado
- ✓ API Node.js clonada en /opt/innovatech-api
- ✓ PM2 configurado y API funcionando en puerto 3000
- ✓ Autenticación JWT operativa
- ✓ Todos los endpoints documentados y probados
- ✓ Integración web-API verificada

#### II.4 Integración con Servicios Externos

| ID | Tarea | Responsable | Inicio | Fin | Duración | Dependencia |
|----|-------|------------|--------|-----|----------|------------|
| 2.26 | Solicitud de credenciales Factus (Client ID, Secret) | Consultor Funcional | S5-D1 | S5-D3 | 2 días | Ninguna |
| 2.27 | Configuración de credenciales Factus en variables de entorno | Desarrollador Backend | S5-D3 | S5-D4 | 1 día | 2.26 |
| 2.28 | Pruebas de integración con API Factus en sandbox | Especialista QA | S5-D4 | S6-D1 | 2 días | 2.27 |
| 2.29 | Generación de factura electrónica de prueba | Especialista QA | S6-D1 | S6-D2 | 1 día | 2.28 |
| 2.30 | Solicitud de credenciales PayU (Merchant ID, Account ID) | Consultor Funcional | S5-D1 | S5-D3 | 2 días | Ninguna |
| 2.31 | Configuración de credenciales PayU en variables de entorno | Desarrollador Backend | S5-D3 | S5-D4 | 1 día | 2.30 |
| 2.32 | Pruebas de integración con PayU en sandbox | Especialista QA | S5-D4 | S6-D1 | 2 días | 2.31 |
| 2.33 | Procesamiento de transacción de prueba (de extremo a extremo) | Especialista QA | S6-D1 | S6-D2 | 1 día | 2.32 |
| 2.34 | Validación de webhooks y confirmación de pagos | Especialista QA | S6-D2 | S6-D3 | 1 día | 2.33 |

**Entregables Fase II.4:**
- ✓ Factus integrado y generando facturas en sandbox
- ✓ PayU integrado y procesando pagos en sandbox
- ✓ Webhooks funcionando correctamente
- ✓ Documentación de integración completa

#### II.5 Despliegue de Aplicación Móvil Flutter

| ID | Tarea | Responsable | Inicio | Fin | Duración | Dependencia |
|----|-------|------------|--------|-----|----------|------------|
| 2.35 | Compilación de APK de Flutter con firma de producción | Desarrollador Frontend | S7-D1 | S7-D2 | 1 día | Ninguna |
| 2.36 | Publicación en megafire (beta internal testing) | Desarrollador Frontend | S7-D2 | S7-D4 | 2 días | 2.35 |
| 2.37 | Pruebas de instalación en dispositivos Android reales | Especialista QA | S7-D4 | S7-D5 | 1 día | 2.36 |
| 2.38 | Validación de conectividad con API backend | Especialista QA | S7-D5 | S8-D1 | 2 días | 2.22 |
| 2.39 | Pruebas de flujo completo (login → búsqueda → compra → PQRS) | Especialista QA | S8-D1 | S8-D2 | 1 día | 2.38 |

**Entregables Fase II.5:**
- ✓ APK publicado en Google Play Store
- ✓ Aplicación instalable desde tienda oficial
- ✓ Flujos de usuario principales validados
- ✓ Documentación de uso para usuarios finales

---

### FASE III: MIGRACIÓN DE DATOS Y VALIDACIÓN (Semanas 9 - 10)

Carga de datos maestros y validación de integridad.

#### III.1 Preparación de Datos

| ID | Tarea | Responsable | Inicio | Fin | Duración | Dependencia |
|----|-------|------------|--------|-----|----------|------------|
| 3.2 | Limpieza y validación de datos fuente | Usuarios Clave | S9-D1 | S9-D2 | 1 día | 3.1 |
| 3.3 | Ejecución de carga de datos maestros prueba (80% muestra) | DBA Senior | S9-D4 | S9-D5 | 1 día | 3.3 |
| 3.4 | Validación de integridad de datos cargados | Especialista QA | S9-D5 | S10-D1 | 2 días | 3.4 |

**Entregables Fase III.1:**
- ✓ Mapeo documentado
- ✓ Datos maestros cargados en 80%
- ✓ Reporte de validación de integridad

#### III.2 Migración Completa de Datos

| ID | Tarea | Responsable | Inicio | Fin | Duración | Dependencia |
|----|-------|------------|--------|-----|----------|------------|
| 3.6 | Backup completo del sistema antes de migración | DBA Senior | S10-D1 | S10-D2 | 1 día | Ninguna |
| 3.7 | Carga 100% de datos maestros + datos históricos | DBA Senior | S10-D2 | S10-D3 | 1 día | 3.5 |
| 3.8 | Validación cruzada de todos los datos migrados | Especialista QA | S10-D3 | S10-D4 | 1 día | 3.7 |
| 3.9 | Reconciliación de transacciones | DBA Senior | S10-D4 | S10-D5 | 1 día | 3.8 |

**Entregables Fase III.2:**
- ✓ 100% de datos migrados
- ✓ Validación cruzada completada
- ✓ Reconciliación exitosa
- ✓ Plan de rollback actualizado

---

### FASE IV: PRUEBAS DE ACEPTACIÓN DE USUARIO (UAT) (Semanas 10 - 11)

Validación funcional por usuarios finales antes de go-live.

#### IV.1 Pruebas Funcionales Integrales

| ID | Tarea | Responsable | Inicio | Fin | Duración | Dependencia |
|----|-------|------------|--------|-----|----------|------------|
| 4.1 | Desarrollo de casos de prueba UAT completos | Especialista QA | S8-D1 | S9-D1 | 5 días | 1.1 |
| 4.2 | Ejecución de pruebas de flujo administrativo completo | Usuarios Clave | S10-D5 | S11-D2 | 2 días | 3.9 |
| 4.3 | Ejecución de pruebas de compra cliente (web + móvil) | Usuarios Clave | S11-D2 | S11-D3 | 1 día | 3.9 |
| 4.4 | Pruebas de facturación electrónica (integración Factus) | Usuarios Clave | S11-D3 | S11-D4 | 1 día | 3.9 |
| 4.5 | Pruebas de pagos (integración PayU) | Usuarios Clave | S11-D4 | S11-D5 | 1 día | 3.9 |
| 4.6 | Pruebas de PQRS (creación, seguimiento, resolución) | Usuarios Clave | S11-D5 | S12-D1 | 2 días | 3.9 |
| 4.7 | Documentación de incidencias y defectos encontrados | Especialista QA | S10-D5 | S12-D1 | 5 días | 4.2-4.6 |

**Entregables Fase IV.1:**
- ✓ Casos de prueba ejecutados 100%
- ✓ Reporte de defectos (críticos, altos, medios, bajos)
- ✓ Evidencia de pruebas exitosas (screenshots, logs)
- ✓ Matriz de trazabilidad de requerimientos

#### IV.2 Sesiones de Capacitación

| ID | Tarea | Responsable | Inicio | Fin | Duración | Dependencia |
|----|-------|------------|--------|-----|----------|------------|
| 4.8 | Desarrollo de material de capacitación (manuales, videos) | Capacitador | S9-D1 | S10-D2 | 5 días | 1.1 |
| 4.9 | Sesión de capacitación Administradores (módulo gestión general) | Capacitador | S11-D1 | S11-D2 | 1 día | 4.8 |
| 4.10 | Sesión de capacitación Auxiliares Administrativos (inventario + pedidos) | Capacitador | S11-D2 | S11-D3 | 1 día | 4.8 |
| 4.11 | Sesión de capacitación Clientes (web + móvil) | Capacitador | S11-D3 | S11-D4 | 1 día | 4.8 |
| 4.12 | Sesión de capacitación Transportistas (seguimiento de entregas) | Capacitador | S11-D4 | S11-D5 | 1 día | 4.8 |

**Entregables Fase IV.2:**
- ✓ Manuales de usuario por módulo (PDF + online)
- ✓ Videos tutoriales grabados
- ✓ Certificados de capacitación
- ✓ Base de conocimiento (FAQ)

#### IV.3 Aprobación y Firma de UAT

| ID | Tarea | Responsable | Inicio | Fin | Duración | Dependencia |
|----|-------|------------|--------|-----|----------|------------|
| 4.13 | Corrección de defectos críticos identificados | Desarrollador Backend | S11-D5 | S12-D1 | 2 días | 4.7 |
| 4.14 | Re-testing de defectos corregidos | Especialista QA | S12-D1 | S12-D2 | 1 día | 4.13 |
| 4.15 | Sesión de cierre UAT con usuarios finales | Gerente de Proyecto | S12-D2 | S12-D2 | 0.5 días | 4.14 |
| 4.16 | **Firma de Acta de Aprobación UAT** | **Usuarios Finales** | **S12-D2** | **S12-D3** | **0.5 días** | **4.15** |

**Entregables Fase IV.3:**
- ✓ Todos los defectos críticos corregidos y validados
- ✓ Acta de Aprobación UAT firmada
- ✓ Autorización para Go-Live

---

### FASE V: PREPARACIÓN Y GO-LIVE (Semanas 12)

Actividades finales previas al lanzamiento en producción.

#### V.1 Preparación Final para Producción

| ID | Tarea | Responsable | Inicio | Fin | Duración | Dependencia |
|----|-------|------------|--------|-----|----------|------------|
| 5.1 | Switch a credenciales de producción (Factus, PayU) | Consultor Funcional | S12-D3 | S12-D4 | 1 día | 4.16 |
| 5.2 | Actualización de configuraciones finales de producción en .env | DevOps/IT | S12-D4 | S12-D5 | 1 día | 5.1 |
| 5.3 | Rebuild y redeploy de versiones en Git con configuración producción | DevOps/IT | S12-D5 | S12-D5 | 0.5 días | 5.2 |
| 5.4 | Ejecución de checklist de pre-go-live | Gerente de Proyecto | S12-D5 | S12-D6 | 1 día | 4.16 |
| 5.5 | Respaldo final de base de datos legacy antes de cutover | DBA Senior | S12-D6 | S12-D6 | 0.5 días | Ninguna |
| 5.6 | Comunicación final a usuarios sobre go-live | Gerente de Proyecto | S12-D5 | S12-D6 | 1 día | 4.16 |

**Entregables Fase V.1:**
- ✓ Credenciales de producción configuradas
- ✓ Contenedores Docker actualizados a producción
- ✓ Checklist de go-live completado al 100%
- ✓ Comunicación enviada a todos los usuarios
- ✓ Backup de contingencia realizado

#### V.2 Go-Live y Puesta en Marcha

| ID | Tarea | Responsable | Inicio | Fin | Duración | Dependencia |
|----|-------|------------|--------|-----|----------|------------|
| 5.7 | Inicio de contenedores Docker en producción (docker-compose up -d) | DevOps/IT | S12-D7 (3:00 AM) | S12-D7 (3:15 AM) | 0.25 horas | 5.7 |
| 5.8 | Cambio de apuntamiento DNS a servidor Debian producción | DevOps/IT | S12-D7 (3:15 AM) | S12-D7 (3:30 AM) | 0.25 horas | 5.8 |
| 5.9 | Verificación de que sistema Innovatech está en vivo | IT | S12-D7 (3:30 AM) | S12-D7 (6:00 AM) | 2.5 horas | 5.9 |
| 5.10 | Activación de soporte post-go-live (turno completo) | Proveedor/IT | S12-D7 (6:00 AM) | S12-D9 (6:00 PM) | 48 horas | 5.10 |

**Entregables Fase V.2:**
- ✓ Contenedores Docker corriendo en producción
- ✓ Sistema en vivo y accesible a usuarios finales
- ✓ DNS apuntando a producción
- ✓ Transición completada exitosamente
- ✓ Soporte post-go-live activo

#### V.3 Período de Estabilización (Semanas 12-13)

| ID | Tarea | Responsable | Inicio | Fin | Duración | Dependencia |
|----|-------|------------|--------|-----|----------|------------|
| 5.12 | Monitoreo activo de contenedores (uptime, uso CPU/memoria) | DevOps/IT | S12-D7 | S13-D5 | 5 días | 5.10 |
| 5.13 | Soporte especializado para incidencias reportadas por usuarios | Proveedor/IT | S12-D7 | S13-D5 | 5 días | 5.10 |
| 5.14 | Recolección y análisis de feedback de usuarios | Gerente de Proyecto | S12-D7 | S13-D5 | 5 días | 5.10 |
| 5.15 | Reporte final de incidencias post-go-live | DBA Senior | S13-D5 | S13-D6 | 1 día | 5.13 |

**Entregables Fase V.3:**
- ✓ Sistema operando sin errores críticos
- ✓ Reporte de incidencias post-go-live
- ✓ Documento de lecciones aprendidas
- ✓ Autorización para cierre del proyecto

---

## Entregables por Fase

### FASE I
- [ ] Especificación de arquitectura aprobada
- [ ] Servidor Debian 12 configurado
- [ ] MySQL externo configurado y accesible
- [ ] Monitoreo activo

### FASE II
- [ ] Repositorio Git innovatech-web clonado y configurado
- [ ] Repositorio Git innovatech-api clonado y configurado
- [ ] Apache Virtual Host configurado
- [ ] Integración Factus validada
- [ ] Integración PayU validada
- [ ] Aplicación móvil Flutter en mediafire
- [ ] Documentación técnica de despliegue

### FASE III
- [ ] 100% de datos migrados
- [ ] Validación de integridad completada
- [ ] Reconciliación exitosa
- [ ] Plan de rollback actualizado

### FASE IV
- [ ] Casos de prueba ejecutados 100%
- [ ] Acta de Aprobación UAT firmada
- [ ] Manuales de usuario
- [ ] Usuarios capacitados

### FASE V
- [ ] Contenedores Docker en producción operativos
- [ ] Período de estabilización completado
- [ ] Reporte de lecciones aprendidas
- [ ] Proyecto cerrado oficialmente

---

## Infraestructura y Despliegue


### Especificaciones Técnicas del Servidor Debian

**Sistema Operativo:**
- Debian 12 (Bookworm)
- Kernel: 6.1+
- Arquitectura: x86_64

**Recursos Mínimos:**
- CPU: 4 cores
- RAM: 8 GB
- Disco: 100 GB SSD
- Red: 100 Mbps

**Software Instalado:**
- Apache2: 2.4+
- PHP: 8.0+
- Node.js: 18+
- npm: 9+
- Git: 2.30+
- Composer: 2+

---
**1. Seguridad a Nivel de Sistema Operativo (Debian):**
- Deshabilitar login root por SSH
- Usar claves SSH RSA de 4096 bits
- Cambiar puerto SSH a no-estándar (ej: 2222)
- Configurar AppArmor para contenedores Docker
- Mantener sistema actualizado (unattended-upgrades)

**2. Seguridad de Aplicaciones:**
- Ejecutar Apache y Node.js con usuarios no-root
- Mantener dependencias actualizadas (Composer, npm)
- Escanear vulnerabilidades en dependencias
- Configurar límites de recursos con systemd
- Usar variables de entorno para credenciales sensibles
- Restringir permisos de archivos (.env solo lectura para propietario)

**3. Seguridad de Aplicación:**

**CodeIgniter 4:**
- CSRF Protection habilitado
- XSS Filtering activo
- Prepared Statements para queries SQL
- Passwords hasheados con bcrypt (10+ rounds)
- Validación exhaustiva de inputs

**Node.js API:**
- CORS configurado solo para dominios autorizados
- JWT con expiración corta (24h) y refresh tokens

**4. Logs y Auditoría:**
- Centralización de logs (syslog o ELK stack)
- Logs de autenticación de usuarios
- Logs de transacciones financieras
- Auditoría de cambios en base de datos
- Retención de logs: 90 días mínimo
- Alertas automáticas para eventos críticos

---

## Plan de Mitigación de Riesgos

### Riesgos Identificados

| Riesgo | Impacto | Probabilidad | Severidad | Plan Mitigación |
|--------|---------|--------------|-----------|-----------------|
| **Aplicación web o API no inicia correctamente** | Alto | Media | **CRÍTICO** | Validar configuración antes de despliegue, logs detallados, rollback a commit anterior en Git |
| **Pérdida de conexión con MySQL externo** | Crítico | Baja | **CRÍTICO** | Configurar conexión redundante, health checks, reintentos automáticos, alertas inmediatas |
| **Fallos de Migración de Datos** | Alto | Media | **CRÍTICO** | Pre-validar scripts ETL, ejecutar migración de prueba, mantener legacy activo 30 días post-go-live |
| **Integración con Factus falla en producción** | Alto | Baja | **CRÍTICO** | Testing exhaustivo en sandbox, contacto directo con equipo Factus, plan fallback manual |
| **Integración con PayU rechaza transacciones** | Alto | Baja | **CRÍTICO** | Testing con sandbox, validación de credenciales, plan de reintentos automáticos |
| **Nginx reverse proxy no enruta correctamente** | Alto | Baja | **CRÍTICO** | Validar configuración con nginx -t, pruebas de carga, configuración de respaldo |
| **Defectos críticos no detectados en UAT** | Alto | Baja | **CRÍTICO** | Casos de prueba exhaustivos, pruebas de stress, validación cruzada |
| **Caída de infraestructura durante go-live** | Crítico | Muy Baja | **CRÍTICO** | Respaldos diarios, plan de rollback validado, servidor standby |
| **Baja performance de aplicaciones** | Medio | Media | **ALTO** | Pruebas de carga en UAT, optimización de Apache/Node.js, monitoreo continuo con PM2 |
| **Certificado SSL/TLS expira** | Medio | Baja | **MEDIO** | Renovación automática con certbot, alertas 30 días antes de expiración |
| **Disk full en servidor Debian** | Alto | Media | **ALTO** | Monitoreo de espacio en disco, rotación de logs, limpieza de logs antiguos de PM2 y Apache |
| **Resistencia de usuarios al cambio** | Medio | Alta | **MEDIO** | Comunicación continua, capacitación exhaustiva, super-usuarios designados |

### Procedimiento de Escala

<img width="800" height="1000" alt="Untitled diagram-2025-11-05-173530" src="https://github.com/user-attachments/assets/edc1fbfc-6f96-4939-85cf-966b3bf0966a" />

---

## Recursos y Responsables

### Equipo Requerido

| Rol | Nombre | Responsabilidad | Dedicación | Reporta a |
|-----|--------|-----------------|-----------|-----------|
| **Gerente de Proyecto** |  | Coordinación general, seguimiento, reportes | 100% | Dirección General |
| **Arquitecto de Software** |  | Decisiones técnicas, validaciones arquitectónicas | 80% | Gerente Proyecto |
| **DBA Senior** |  | Configuración MySQL externo, migración datos, backups | 100% | Gerente Proyecto |
| **Desarrollador Backend** | | Desarrollo Dockerfiles, despliegue CodeIgniter y Node.js | 100% | Arquitecto Software |
| **Desarrollador Frontend** | | Despliegue aplicación móvil Flutter | 100% | Arquitecto Software |
| **DevOps/IT** |  | Configuración Debian, Docker, Nginx, firewall, SSL | 100% | Gerente Proyecto |
| **Especialista QA** |  | Pruebas funcionales, UAT, validaciones | 100% | Gerente Proyecto |
| **Capacitador** |  | Manuales, sesiones de capacitación | 50% | Gerente Proyecto |
| **Consultor Funcional** |  | Requerimientos, integraciones, validaciones negocio | 100% | Gerente Proyecto |
| **Usuarios Clave (Clientes Internos)** | | Validación de funcionalidades, UAT | 30% | Departamento |

**Total de Recursos:** 10-11 personas

**Costo Estimado:** $60,000 - $90,000 USD (12 semanas, duración optimizada)

---

## Criterios de Éxito

El proyecto se considerará **exitoso** cuando:

### Técnicos
- ✓ Aplicaciones web y API operando sin **errores críticos** durante 7 días consecutivos
- ✓ **100% de datos maestros migrados y validados**
- ✓ Uptime del sistema ≥ **99.5%** en primera semana
- ✓ Tiempo promedio de respuesta API **< 200ms**
- ✓ Integraciones Factus y PayU **funcionando 100%**
- ✓ Carga de página web **< 3 segundos**
- ✓ Aplicación móvil instalable desde Google Play Store
- ✓ Nginx reverse proxy enrutando correctamente a Apache y Node.js
- ✓ Conexión estable con MySQL externo desde ambas aplicaciones

### Funcionales
- ✓ **100% de módulos principales operativos:**
  - Gestión de usuarios, roles y permisos
  - Gestión de inventarios
  - Gestión de pedidos
  - Facturación electrónica
  - Procesamiento de pagos
  - Sistema de PQRS

### De Negocio
- ✓ **Acta de Aprobación UAT** firmada por usuarios finales
- ✓ Usuarios capacitados y certificados (100%)
- ✓ **Cero pérdida de datos** durante migración
- ✓ Transición completada en **ventana de mantenimiento < 6 horas**
- ✓ Usuarios reportan **satisfacción ≥ 80%** en encuesta post-go-live

### Documentación
- ✓ Documentación técnica completa (Virtual Hosts Apache, PM2, Nginx, Git workflows)
- ✓ Manuales de usuario por módulo
- ✓ Plan de rollback documentado
- ✓ Runbooks de operación (cómo reiniciar contenedores, troubleshooting)
- ✓ Lecciones aprendidas documentadas

---

## Comunicación y Reportes

### Canales de Comunicación

| Stakeholder | Canal | Frecuencia | Responsable |
|-------------|-------|-----------|------------|
| Comité Directivo | Reunión ejecutiva | Semanal (lunes 9AM) | Gerente Proyecto |
| Equipo Proyecto | Standup | Diaria (10AM) | Gerente Proyecto |
| Equipo Desarrollo | Reunión técnica | 2 veces/semana | Arquitecto |
| Usuarios Finales | Comunicado oficial | Semanal | Gerente Proyecto |
| Proveedor/Factus | Email + llamada | Según necesidad | Consultor Funcional |
| Proveedor/PayU | Email + portal soporte | Según necesidad | Consultor Funcional |

### Reportes

| Tipo de Reporte | Frecuencia | Audiencia | Contenido |
|-----------------|-----------|----------|----------|
| **Avance Semanal** | Semanal | Equipo Proyecto | Tareas completadas, bloqueantes, próximas acciones |
| **Ejecutivo** | Quincenal | Comité Directivo | KPIs, hitos, riesgos, decisiones requeridas |
| **Técnico** | Semanal | Líderes Técnicos | Avance por componente, defectos, rendimiento contenedores |
| **Incidencias** | Diario (post-go-live) | IT/Soporte | Incidentes reportados, severidad, resolución |
| **Cierre del Proyecto** | Al finalizar | Dirección General | Lecciones aprendidas, recomendaciones futuras |

---

## Plan de Rollback

https://github.com/kirito1033/InnovatechDynamics-Testing/wiki/PLAN-DE-ROLLBACK
---

## Checklist de Go-Live

### 7 Días Antes

- [ ] Cronograma de go-live comunicado a todos los stakeholders
- [ ] Backup completo del sistema legacy realizado
- [ ] Plan de rollback validado con todo el equipo
- [ ] Código final en rama main/master de Git validado
- [ ] Credenciales de producción (Factus, PayU) validadas
- [ ] Monitoreo y alertas configurados
- [ ] Canales de comunicación de crisis establecidos
- [ ] Equipo de soporte capacitado para post-go-live

### 3 Días Antes

- [ ] Acta de Aprobación UAT firmada
- [ ] Todos los defectos críticos corregidos y validados
- [ ] Documentación técnica actualizada (Dockerfiles, docker-compose)
- [ ] Usuarios finales notificados de fecha/hora de go-live
- [ ] Respaldo de datos legacy completado
- [ ] Infraestructura Debian + Docker validada

### 1 Día Antes

- [ ] Sincronización final de datos (delta 24 horas)
- [ ] Confirmación de equipo de soporte disponible
- [ ] Validación de certificados SSL/TLS (no expirados)
- [ ] Prueba de restauración de backup realizada
- [ ] Ventana de mantenimiento confirmada (horario bajo-demanda)

### Día del Go-Live (3 Horas Antes)

- [ ] Cierre de operaciones en sistema
- [ ] Último backup completo realizado (MySQL + archivos)
- [ ] Equipo de monitoreo en alerta (red team)
- [ ] Usuarios notificados: "Sistema entrará en mantenimiento en X minutos"
- [ ] Todos los servicios en standby listos
- [ ] Versiones en Git descargadas en servidor Debian

- [ ] [T+01:00] Validación de conectividad con MySQL externo
- [ ] [T+01:30] DNS actualizado a servidor Debian producción
- [ ] [T+02:30] Validación de Factus generando facturas
- [ ] [T+03:00] Validación de PayU procesando transacciones
- [ ] [T+03:30] Confirmación de que sistema está 100% operativo
- [ ] [T+04:00] Apertura general a usuarios

### Post Go-Live (Primeras 24 Horas)

- [ ] Monitoreo continuo de Apache y Node.js (CPU, memoria, logs)
- [ ] Soporte de 24/7 en modo alerta
- [ ] Recolección de feedback de usuarios
- [ ] Documentación de incidencias encontradas
- [ ] Comunicado de estado cada 4 horas a Comité Directivo
- [ ] Validación de que no hay pérdida de datos

### Post Go-Live (Primeros 7 Días)

- [ ] Operación estable del sistema
- [ ] Servicios Apache
- [ ] Menos de 5 defectos no críticos reportados
- [ ] Usuarios operan sin mayor fricción
- [ ] Métricas de rendimiento dentro de especificaciones
- [ ] Autorización para "estabilización completada"

---
## Autorización

| Rol | Nombre | Firma | Fecha |
|-----|--------|-------|-------|
| Gerente de Proyecto | | | |
| Arquitecto de Software | | | |
| DBA Senior | | | |
| DevOps/IT | | | |
| Comité Directivo | | | |
| Dirección General | | | |

---

## Anexos

### A. Matriz RACI

https://docs.google.com/spreadsheets/d/18q1IOOdmkU9QYL3kHKjoGsC1wlqUFi4KyY6dD8zvmGw/edit?usp=sharing

### B. Diagrama de Gantt

https://docs.google.com/spreadsheets/d/18q1IOOdmkU9QYL3kHKjoGsC1wlqUFi4KyY6dD8zvmGw/edit?usp=sharing

### C. Configuración de Repositorios Git

**Versión 1.1 | Noviembre 2025**

*Documento Confidencial - Uso Interno Innovatech Dynamics*
