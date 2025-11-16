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

El presente documento define las fases, tareas, responsables y plazos necesarios para la exitosa puesta en marcha del sistema de información E-Commerce Innovatech. El proyecto consiste en la implementación de una plataforma web y móvil integrada con backend RESTful, migración de datos desde sistemas legacy, capacitación de usuarios y puesta en producción.

### Información del Proyecto

- **Proyecto:** Sistema E-Commerce Innovatech Dynamics
- **Objetivo Principal:** Implantar plataforma web e-commerce integrada con arquitectura MVC (CodeIgniter 4), API Backend (Node.js), aplicación móvil (Flutter), integración con Factus (facturación electrónica) y PayU (pasarela de pagos)
- **Arquitectura de Despliegue:** Aplicaciones desplegadas desde Git sobre Debian 12, base de datos MySQL en servidor externo
- **Fecha de Inicio Estimada:** 05/11/2025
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
| 1.15 | Configuración de firewall UFW en servidor Debian (reglas entrada/salida) | DevOps/IT | S3-D2 | S3-D3 | 1 día | 1.9, 1.11 |
| 1.16 | Instalación y configuración de Fail2Ban para protección contra ataques | DevOps/IT | S3-D3 | S3-D4 | 1 día | 1.15 |
| 1.17 | Configuración de AppArmor y hardening del sistema | DevOps/IT | S3-D4 | S3-D5 | 1 día | 1.7 |
| 1.18 | Creación de política de respaldos automatizados (diarios + incrementales) | DBA Senior | S3-D5 | S4-D1 | 1 día | 1.12 |
| 1.19 | Configuración de monitoreo y alertas (Netdata o Prometheus) | DevOps/IT | S4-D1 | S4-D2 | 1 día | 1.9, 1.11 |
| 1.20 | Validación de seguridad: escaneo de puertos, vulnerabilidades | Especialista QA | S4-D2 | S4-D3 | 1 día | 1.15, 1.16 |
| 1.21 | Instalación de Nginx como reverse proxy para aplicaciones | DevOps/IT | S4-D3 | S4-D4 | 1 día | 1.9 |
| 1.22 | Configuración de Nginx con SSL/TLS | DevOps/IT | S4-D4 | S4-D5 | 1 día | 1.6, 1.21 |

**Entregables Fase I.3:**
- ✓ Firewall UFW configurado con reglas restrictivas
- ✓ Protección contra ataques automatizada (Fail2Ban)
- ✓ Política de respaldos documentada e implementada
- ✓ Alertas de monitoreo activas
- ✓ Nginx configurado como reverse proxy con HTTPS
- ✓ Reporte de validación de seguridad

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

#### II.3 Configuración de Nginx Reverse Proxy

| ID | Tarea | Responsable | Inicio | Fin | Duración | Dependencia |
|----|-------|------------|--------|-----|----------|------------|
| 2.23 | Configuración de Virtual Host Nginx para aplicación web | DevOps/IT | S7-D1 | S7-D2 | 1 día | 2.7, 1.22 |
| 2.24 | Configuración de reverse proxy Nginx para API Node.js | DevOps/IT | S7-D2 | S7-D3 | 1 día | 2.17, 1.22 |
| 2.25 | Configuración de SSL/TLS en Nginx para ambos subdominios | DevOps/IT | S7-D3 | S7-D4 | 1 día | 2.23, 2.24 |
| 2.26 | Validación de enrutamiento HTTP/HTTPS a través de Nginx | Especialista QA | S7-D4 | S7-D5 | 1 día | 2.25 |
| 2.27 | Pruebas de disponibilidad desde internet público | Especialista QA | S7-D5 | S8-D1 | 2 días | 2.26 |

**Entregables Fase II.3:**
- ✓ Virtual Hosts Nginx configurados
- ✓ Reverse proxy para API configurado
- ✓ Nginx enrutando tráfico HTTPS correctamente
- ✓ Sistema accesible desde internet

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
| 2.36 | Publicación en Google Play Store (beta internal testing) | Desarrollador Frontend | S7-D2 | S7-D4 | 2 días | 2.35 |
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
| 3.1 | Definición de mapeo de datos (sistema legacy → Innovatech) | Consultor Funcional | S8-D3 | S8-D5 | 2 días | Ninguna |
| 3.2 | Limpieza y validación de datos fuente | Usuarios Clave | S9-D1 | S9-D2 | 1 día | 3.1 |
| 3.3 | Creación de scripts ETL (Extract, Transform, Load) | Desarrollador Backend | S9-D2 | S9-D4 | 2 días | 3.1 |
| 3.4 | Ejecución de carga de datos maestros prueba (80% muestra) | DBA Senior | S9-D4 | S9-D5 | 1 día | 3.3 |
| 3.5 | Validación de integridad de datos cargados | Especialista QA | S9-D5 | S10-D1 | 2 días | 3.4 |

**Entregables Fase III.1:**
- ✓ Mapeo documentado
- ✓ Scripts ETL validados
- ✓ Datos maestros cargados en 80%
- ✓ Reporte de validación de integridad

#### III.2 Migración Completa de Datos

| ID | Tarea | Responsable | Inicio | Fin | Duración | Dependencia |
|----|-------|------------|--------|-----|----------|------------|
| 3.6 | Backup completo del sistema legacy antes de migración | DBA Senior | S10-D1 | S10-D2 | 1 día | Ninguna |
| 3.7 | Carga 100% de datos maestros + datos históricos | DBA Senior | S10-D2 | S10-D3 | 1 día | 3.5 |
| 3.8 | Validación cruzada de todos los datos migrados | Especialista QA | S10-D3 | S10-D4 | 1 día | 3.7 |
| 3.9 | Reconciliación de transacciones vs. sistema legacy | DBA Senior | S10-D4 | S10-D5 | 1 día | 3.8 |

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
| 5.7 | Desconexión controlada de sistema legacy | IT | S12-D7 (madrugada) | S12-D7 (3:00 AM) | 0.5 horas | 5.5 |
| 5.8 | Inicio de contenedores Docker en producción (docker-compose up -d) | DevOps/IT | S12-D7 (3:00 AM) | S12-D7 (3:15 AM) | 0.25 horas | 5.7 |
| 5.9 | Cambio de apuntamiento DNS a servidor Debian producción | DevOps/IT | S12-D7 (3:15 AM) | S12-D7 (3:30 AM) | 0.25 horas | 5.8 |
| 5.10 | Verificación de que sistema Innovatech está en vivo | IT | S12-D7 (3:30 AM) | S12-D7 (6:00 AM) | 2.5 horas | 5.9 |
| 5.11 | Activación de soporte post-go-live (turno completo) | Proveedor/IT | S12-D7 (6:00 AM) | S12-D9 (6:00 PM) | 48 horas | 5.10 |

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
- [ ] Docker Engine + Docker Compose instalados
- [ ] MySQL externo configurado y accesible
- [ ] Firewall UFW y seguridad configurados
- [ ] Nginx reverse proxy con SSL/TLS
- [ ] Plan de respaldos implementado
- [ ] Monitoreo activo

### FASE II
- [ ] Repositorio Git innovatech-web clonado y configurado
- [ ] Repositorio Git innovatech-api clonado y configurado
- [ ] Apache Virtual Host configurado
- [ ] PM2 gestionando API Node.js
- [ ] Nginx reverse proxy configurado
- [ ] Integración Factus validada
- [ ] Integración PayU validada
- [ ] Aplicación móvil Flutter en Google Play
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

### Topología de Red

<img width="1000" height="800" alt="Untitled diagram-2025-11-05-172116" src="https://github.com/user-attachments/assets/9ac34a4e-11a8-458c-93e5-904a583c8281" />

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
- PM2: 5+ (gestor de procesos Node.js)
- Git: 2.30+
- Composer: 2+
- Nginx: 1.22+ (reverse proxy)
- UFW Firewall
- Fail2Ban
- Netdata (monitoreo)

---

## Configuración de Aplicaciones

### Estructura de Directorios

```bash
/var/www/innovatech-web/          # Aplicación CodeIgniter 4
├── app/
├── public/
├── writable/
│   ├── uploads/
│   ├── logs/
│   └── session/
├── .env
└── composer.json

/opt/innovatech-api/              # API Node.js
├── src/
├── logs/
├── uploads/
├── .env
├── package.json
└── ecosystem.config.js           # Configuración PM2
```

### Variables de Entorno - Aplicación Web (.env)

```bash
# /var/www/innovatech-web/.env

# Environment
CI_ENVIRONMENT = production

# Base de Datos MySQL Externa
database.default.hostname = 192.168.1.50
database.default.database = innovatech_db
database.default.username = innovatech_user
database.default.password = SuperSecurePassword123!
database.default.DBDriver = MySQLi

# App Config
app.baseURL = https://innovatech.com
app.sessionDriver = files
app.sessionSavePath = writable/session

# API Backend
api.baseURL = https://api.innovatech.com
```

### Variables de Entorno - API Node.js (.env)

```bash
# /opt/innovatech-api/.env

# Environment
NODE_ENV=production
PORT=3000

# Base de Datos MySQL Externa
DB_HOST=192.168.1.50
DB_PORT=3306
DB_NAME=innovatech_db
DB_USER=innovatech_user
DB_PASSWORD=SuperSecurePassword123!

# JWT Authentication
JWT_SECRET=your-256-bit-secret-key-here
JWT_EXPIRATION=24h

# Factus (Facturación Electrónica)
API_FACTUS_URL=https://api.factus.com.co
API_FACTUS_CLIENT_ID=your-factus-client-id
API_FACTUS_SECRET=your-factus-secret-key

# PayU (Pasarela de Pagos)
API_PAYU_URL=https://api.payulatam.com
API_PAYU_MERCHANT_ID=your-payu-merchant-id
API_PAYU_ACCOUNT_ID=your-payu-account-id
API_PAYU_API_KEY=your-payu-api-key
```

### Configuración PM2 - API Node.js (ecosystem.config.js)

```javascript
// /opt/innovatech-api/ecosystem.config.js

module.exports = {
  apps: [{
    name: 'innovatech-api',
    script: './src/server.js',
    instances: 2,
    exec_mode: 'cluster',
    watch: false,
    max_memory_restart: '500M',
    env: {
      NODE_ENV: 'production',
      PORT: 3000
    },
    error_file: './logs/pm2-error.log',
    out_file: './logs/pm2-out.log',
    log_date_format: 'YYYY-MM-DD HH:mm:ss Z',
    merge_logs: true,
    autorestart: true,
    max_restarts: 10,
    min_uptime: '10s'
  }]
};
```

### Comandos de Despliegue

```bash
# === APLICACIÓN WEB (CodeIgniter 4) ===

# 1. Clonar repositorio
cd /var/www
sudo git clone https://github.com/innovatech/web.git innovatech-web
cd innovatech-web

# 2. Instalar dependencias
sudo composer install --no-dev --optimize-autoloader

# 3. Configurar permisos
sudo chown -R www-data:www-data writable/
sudo chmod -R 775 writable/

# 4. Copiar y configurar variables de entorno
sudo cp env.example .env
sudo nano .env

# 5. Configurar Virtual Host Apache (ver sección siguiente)

# === API NODE.JS ===

# 1. Clonar repositorio
cd /opt
sudo git clone https://github.com/innovatech/api.git innovatech-api
cd innovatech-api

# 2. Instalar dependencias
sudo npm ci --only=production

# 3. Copiar y configurar variables de entorno
sudo cp .env.example .env
sudo nano .env

# 4. Instalar PM2 globalmente
sudo npm install -g pm2

# 5. Iniciar API con PM2
pm2 start ecosystem.config.js
pm2 save
pm2 startup systemd

# 6. Verificar estado
pm2 status
pm2 logs innovatech-api
```

### Apache Virtual Host - Aplicación Web

```apache
# /etc/apache2/sites-available/innovatech-web.conf

<VirtualHost *:80>
    ServerName innovatech.local
    ServerAdmin admin@innovatech.com
    DocumentRoot /var/www/innovatech-web/public

    <Directory /var/www/innovatech-web/public>
        Options -Indexes +FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>

    <Directory /var/www/innovatech-web/writable>
        Require all denied
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/innovatech-web-error.log
    CustomLog ${APACHE_LOG_DIR}/innovatech-web-access.log combined
</VirtualHost>
```

```bash
# Activar sitio y módulos necesarios
sudo a2enmod rewrite
sudo a2ensite innovatech-web.conf
sudo systemctl reload apache2
```

**Nota:** Apache está configurado para escuchar en el puerto 8080 localmente, 
mientras que Nginx actúa como reverse proxy en los puertos 80/443 expuestos públicamente.

Para configurar Apache en puerto 8080, editar:
```bash
# /etc/apache2/ports.conf
Listen 8080

# /etc/apache2/sites-available/innovatech-web.conf
<VirtualHost *:8080>
```


---

## Nginx - Configuración Reverse Proxy```

---

## Nginx - Configuración Reverse Proxy

### Archivo /etc/nginx/sites-available/innovatech

```nginx
# Backend para aplicación web Apache
upstream innovatech_web {
    server 127.0.0.1:8080;
}

# Backend para API Node.js (PM2)
upstream innovatech_api {
    server 127.0.0.1:3000;
}

# Redirección HTTP → HTTPS
server {
    listen 80;
    server_name innovatech.com www.innovatech.com;
    return 301 https://$server_name$request_uri;
}

# Servidor Principal HTTPS (Aplicación Web)
server {
    listen 443 ssl http2;
    server_name innovatech.com www.innovatech.com;

    # Certificados SSL/TLS
    ssl_certificate /etc/letsencrypt/live/innovatech.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/innovatech.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;
    ssl_prefer_server_ciphers on;

    # Headers de Seguridad
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;

    # Logs
    access_log /var/log/nginx/innovatech-web-access.log;
    error_log /var/log/nginx/innovatech-web-error.log;

    # Proxy a aplicación web CodeIgniter 4 (Apache:8080)
    location / {
        proxy_pass http://innovatech_web;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_redirect off;
    }

    # Archivos estáticos
    location ~* \.(jpg|jpeg|png|gif|ico|css|js|svg|woff|woff2)$ {
        proxy_pass http://innovatech_web;
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
}

# Servidor API HTTPS
server {
    listen 443 ssl http2;
    server_name api.innovatech.com;

    # Certificados SSL/TLS
    ssl_certificate /etc/letsencrypt/live/api.innovatech.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.innovatech.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;

    # Headers de Seguridad
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    add_header X-Content-Type-Options "nosniff" always;

    # Logs
    access_log /var/log/nginx/innovatech-api-access.log;
    error_log /var/log/nginx/innovatech-api-error.log;

    # Proxy a API Node.js (PM2:3000)
    location / {
        proxy_pass http://innovatech_api;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }

    # Rate limiting para API
    limit_req_zone $binary_remote_addr zone=api_limit:10m rate=100r/m;
    limit_req zone=api_limit burst=20 nodelay;
}
```

---

## Seguridad en Despliegue

### Configuración de Firewall UFW en Debian

```bash
# Política por defecto
sudo ufw default deny incoming
sudo ufw default allow outgoing

# Permitir SSH (solo desde IPs administrativas)
sudo ufw allow from 203.0.113.0/24 to any port 22 comment 'SSH Admin Access'

# Permitir HTTP/HTTPS
sudo ufw allow 80/tcp comment 'HTTP'
sudo ufw allow 443/tcp comment 'HTTPS'

# Denegar acceso directo a puertos Docker desde internet
sudo ufw deny 8080/tcp comment 'Block direct access to web container'
sudo ufw deny 3000/tcp comment 'Block direct access to API container'

# Permitir conexión MySQL desde servidor Debian a servidor MySQL externo
# (Esto se configura en el servidor MySQL, no en Debian)

# Activar firewall
sudo ufw enable
sudo ufw status numbered
```

### Hardening de Seguridad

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

**3. Seguridad de MySQL Externo:**
- Configurar bind-address solo para IP del servidor Debian
- Usar usuarios con privilegios mínimos (GRANT específicos)
- Encriptar conexiones MySQL con SSL/TLS
- Cambiar puerto por defecto (3306 → otro)
- Configurar fail2ban para intentos fallidos de login

**4. Seguridad de Aplicación:**

**CodeIgniter 4:**
- CSRF Protection habilitado
- XSS Filtering activo
- Prepared Statements para queries SQL
- Passwords hasheados con bcrypt (10+ rounds)
- Validación exhaustiva de inputs

**Node.js API:**
- Helmet.js para headers seguros
- express-validator para validación de entradas
- Rate limiting (express-rate-limit)
- CORS configurado solo para dominios autorizados
- JWT con expiración corta (24h) y refresh tokens

**5. Logs y Auditoría:**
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
| **Gerente de Proyecto** | [Nombre] | Coordinación general, seguimiento, reportes | 100% | Dirección General |
| **Arquitecto de Software** | [Nombre] | Decisiones técnicas, validaciones arquitectónicas | 80% | Gerente Proyecto |
| **DBA Senior** | [Nombre] | Configuración MySQL externo, migración datos, backups | 100% | Gerente Proyecto |
| **Desarrollador Backend** | [Nombre] | Desarrollo Dockerfiles, despliegue CodeIgniter y Node.js | 100% | Arquitecto Software |
| **Desarrollador Frontend** | [Nombre] | Despliegue aplicación móvil Flutter | 100% | Arquitecto Software |
| **DevOps/IT** | [Nombre] | Configuración Debian, Docker, Nginx, firewall, SSL | 100% | Gerente Proyecto |
| **Especialista QA** | [Nombre] | Pruebas funcionales, UAT, validaciones | 100% | Gerente Proyecto |
| **Capacitador** | [Nombre] | Manuales, sesiones de capacitación | 50% | Gerente Proyecto |
| **Consultor Funcional** | [Nombre] | Requerimientos, integraciones, validaciones negocio | 100% | Gerente Proyecto |
| **Usuarios Clave (Clientes Internos)** | [Nombres x 5] | Validación de funcionalidades, UAT | 30% | Departamento |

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

### Escenarios que Activan Rollback

| Escenario | Probabilidad | Acción |
|-----------|-------------|--------|
| **Aplicaciones no inician o fallan constantemente** | Media | Rollback a commit anterior en Git, análisis de logs |
| **Pérdida de conexión con MySQL externo irrecuperable** | Muy Baja | Rollback a sistema legacy, recuperación de MySQL |
| **Pérdida masiva de datos durante migración** | Muy Baja | Rollback INMEDIATO a backup pre-go-live |
| **Integración Factus totalmente no funcional en producción** | Baja | Rollback a sistema legacy, análisis, reprogramar |
| **Integración PayU rechaza 100% de transacciones** | Baja | Rollback a sistema legacy, análisis, reprogramar |
| **Nginx reverse proxy caído > 4 horas** | Muy Baja | Rollback a configuración anterior |
| **Base de datos MySQL corrompida** | Muy Baja | Rollback a último backup validado |

### Procedimiento de Rollback (Paso a Paso)

**Fase 1: Decisión (0-30 minutos)**

1. Gerente de Proyecto evalúa severidad del problema
2. Convoca sesión de emergencia: Gerente Proyecto, Arquitecto, DBA, DevOps
3. Analiza: ¿Es recuperable el problema sin rollback?
4. Si respuesta es NO → Aprueba rollback
5. Notifica a todos los stakeholders

**Fase 2: Preparación (30-60 minutos)**

1. DBA valida integridad del último backup preproducción
2. DevOps prepara procedimiento de restauración
3. IT notifica a usuarios: "Sistema entrando en mantenimiento"
4. Se abre canal de comunicación de crisis

**Fase 3: Ejecución (60-120 minutos)**

1. Backup del estado fallido (para análisis posterior)
2. Detener servicios:
   ```bash
   # Detener API
   pm2 stop innovatech-api

   # Detener Apache
   sudo systemctl stop apache2
   ```
3. Restauración de backup MySQL preproducción (1-2 horas)
4. Rollback a commit anterior en repositorios Git:
   ```bash
   # Web
   cd /var/www/innovatech-web
   git checkout <commit-anterior>
   composer install --no-dev

   # API
   cd /opt/innovatech-api
   git checkout <commit-anterior>
   npm ci --only=production
   ```
5. Reiniciar servicios:
   ```bash
   sudo systemctl start apache2
   pm2 restart innovatech-api
   ```
6. Validación de integridad de datos restaurados
7. Cambio de DNS apuntando a sistema legacy (si aplica)
8. Verificación de que sistema legacy está operativo

**Fase 4: Validación (120-180 minutos)**

1. Usuarios seleccionados acceden y validan operación
2. Spot checks en módulos críticos
3. Verificación de logs de auditoría

**Fase 5: Comunicación (180+ minutos)**

1. Notificación oficial a usuarios: "Sistema restaurado"
2. Comunicado a Comité Directivo con causa raíz
3. Sesión de análisis de lo ocurrido (post-mortem)
4. Rescheduling de nuevo intento de go-live

### Criterios de Restauración (Post-Rollback)

Antes de reintentar go-live después de rollback:

- [ ] Causa raíz identificada y documentada
- [ ] Corrección validada en ambiente de staging
- [ ] Código corregido, commiteado y pusheado a Git
- [ ] Caso de prueba agregado a batería de UAT
- [ ] Revisión de seguridad completada
- [ ] Aprobación del Comité de Change Management
- [ ] Backup validado previo a nuevo go-live
- [ ] Equipo descansado (mínimo 24 horas post-rollback)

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
- [ ] Validación de que sistema legacy seguirá en standby
- [ ] Confirmación de equipo de soporte disponible
- [ ] Validación de certificados SSL/TLS (no expirados)
- [ ] Prueba de restauración de backup realizada
- [ ] docker-compose.yml de producción revisado
- [ ] Ventana de mantenimiento confirmada (horario bajo-demanda)

### Día del Go-Live (3 Horas Antes)

- [ ] Cierre de operaciones en sistema legacy
- [ ] Último backup completo realizado (MySQL + archivos)
- [ ] Equipo de monitoreo en alerta (red team)
- [ ] Usuarios notificados: "Sistema entrará en mantenimiento en X minutos"
- [ ] Todos los servicios en standby listos
- [ ] Versiones en Git descargadas en servidor Debian

### Durante Go-Live

- [ ] [T-00:00] Suspensión de acceso a sistema legacy
- [ ] [T+00:15] Pull de última versión desde Git:
  ```bash
  cd /var/www/innovatech-web && git pull origin main
  cd /opt/innovatech-api && git pull origin main
  ```
- [ ] [T+00:30] Inicio de servicios:
  ```bash
  sudo systemctl start apache2
  pm2 start innovatech-api
  ```
- [ ] [T+00:45] Verificación de que servicios están corriendo:
  ```bash
  systemctl status apache2
  pm2 status
  ```
- [ ] [T+01:00] Validación de conectividad con MySQL externo
- [ ] [T+01:30] DNS actualizado a servidor Debian producción
- [ ] [T+02:00] Validación de Nginx reverse proxy funcionando
- [ ] [T+02:30] Validación de Factus generando facturas
- [ ] [T+03:00] Validación de PayU procesando transacciones
- [ ] [T+03:30] Confirmación de que sistema está 100% operativo
- [ ] [T+04:00] Apertura general a usuarios

### Post Go-Live (Primeras 24 Horas)

- [ ] Monitoreo continuo de Apache y Node.js/PM2 (CPU, memoria, logs)
- [ ] Soporte de 24/7 en modo alerta
- [ ] Recolección de feedback de usuarios
- [ ] Documentación de incidencias encontradas
- [ ] Comunicado de estado cada 4 horas a Comité Directivo
- [ ] Validación de que no hay pérdida de datos
- [ ] Verificación de logs de aplicación y Nginx

### Post Go-Live (Primeros 7 Días)

- [ ] Operación estable del sistema
- [ ] Servicios Apache y PM2 sin reinicios inesperados
- [ ] Menos de 5 defectos no críticos reportados
- [ ] Usuarios operan sin mayor fricción
- [ ] Métricas de rendimiento dentro de especificaciones
- [ ] Autorización para "estabilización completada"

---

## Comandos de Soporte y Troubleshooting

### Comandos de Gestión de Servicios

```bash
# === APACHE (Aplicación Web) ===

# Ver estado
sudo systemctl status apache2

# Iniciar/Detener/Reiniciar
sudo systemctl start apache2
sudo systemctl stop apache2
sudo systemctl restart apache2
sudo systemctl reload apache2

# Ver logs
sudo tail -f /var/log/apache2/innovatech-web-error.log
sudo tail -f /var/log/apache2/innovatech-web-access.log

# Verificar configuración
sudo apache2ctl configtest

# === PM2 (API Node.js) ===

# Ver estado de procesos
pm2 status
pm2 list

# Ver logs en tiempo real
pm2 logs innovatech-api
pm2 logs innovatech-api --lines 100

# Reiniciar API
pm2 restart innovatech-api

# Detener/Iniciar API
pm2 stop innovatech-api
pm2 start innovatech-api

# Ver uso de recursos
pm2 monit

# Recargar sin downtime
pm2 reload innovatech-api

# Ver información detallada
pm2 describe innovatech-api

# Limpiar logs antiguos
pm2 flush

# === GIT ===

# Ver estado del repositorio
cd /var/www/innovatech-web
git status
git log --oneline -10

cd /opt/innovatech-api
git status
git log --oneline -10

# Actualizar desde repositorio remoto
git pull origin main

# Rollback a commit anterior
git checkout <commit-hash>

# Ver diferencias
git diff

# === COMPOSER (PHP) ===

# Actualizar dependencias
cd /var/www/innovatech-web
composer update
composer install --no-dev --optimize-autoloader

# === NPM (Node.js) ===

# Actualizar dependencias
cd /opt/innovatech-api
npm update
npm ci --only=production
```

### Comandos de Monitoreo

```bash
# Ver espacio en disco
df -h

# Ver uso de memoria
free -h

# Ver procesos
top
htop

# Ver logs de Nginx
tail -f /var/log/nginx/innovatech-web-access.log
tail -f /var/log/nginx/innovatech-api-access.log

# Ver estado de firewall
sudo ufw status numbered

# Ver conexiones activas
netstat -tulpn
ss -tulpn
```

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

**Estructura de Ramas**

```bash
# Aplicación Web (CodeIgniter 4)
main/master         → Producción
staging             → Ambiente de pruebas
develop             → Desarrollo activo
feature/*           → Nuevas funcionalidades

# API Backend (Node.js)
main/master         → Producción
staging             → Ambiente de pruebas
develop             → Desarrollo activo
feature/*           → Nuevas funcionalidades
```

**Workflow de Despliegue con Git**

```bash
# === DESPLIEGUE INICIAL ===

# 1. Clonar repositorios en servidor
cd /var/www
sudo git clone -b main https://github.com/innovatech/web.git innovatech-web

cd /opt
sudo git clone -b main https://github.com/innovatech/api.git innovatech-api

# 2. Configurar Git para pull automático sin merge commits
cd /var/www/innovatech-web
git config pull.rebase true

cd /opt/innovatech-api
git config pull.rebase true

# === ACTUALIZACIONES POSTERIORES ===

# Aplicación Web
cd /var/www/innovatech-web
sudo git pull origin main
sudo composer install --no-dev --optimize-autoloader
sudo chown -R www-data:www-data writable/
sudo systemctl reload apache2

# API Node.js
cd /opt/innovatech-api
sudo git pull origin main
sudo npm ci --only=production
pm2 reload innovatech-api

# === ROLLBACK ===

# Ver historial de commits
git log --oneline -20

# Volver a commit específico
git checkout <commit-hash>

# Volver a último commit en main
git checkout main
git pull
```

**Archivo .gitignore Recomendado**

```gitignore
# CodeIgniter 4 (.gitignore para /var/www/innovatech-web)
/vendor/
/writable/logs/*
/writable/cache/*
/writable/session/*
/writable/uploads/*
.env
.env.production
*.log

# Node.js (.gitignore para /opt/innovatech-api)
node_modules/
/logs/*
/uploads/*
.env
.env.production
npm-debug.log
*.log
```

### D. Contactos de Emergencia

- **Gerente de Proyecto:** [Teléfono/Email]
- **Arquitecto de Software:** [Teléfono/Email]
- **DBA Senior:** [Teléfono/Email]
- **DevOps/IT:** [Teléfono/Email]
- **Soporte Factus:** +57 [Número]
- **Soporte PayU:** +57 [Número]
- **Proveedor Cloud (si aplica):** [Número]

---

**Versión 1.1 | Noviembre 2025**

*Documento Confidencial - Uso Interno Innovatech Dynamics*
