# PLAN DE IMPLANTACIÓN Y DESPLIEGUE
## Plataforma E-Commerce Innovatech Dynamics

---

## Historial de Versiones

| Versión | Fecha | Autor | Descripción del Cambio |
|---------|-------|-------|------------------------|
| 1.0 | 05/11/2025 | Equipo de Desarrollo | Creación del documento |
| 1.1 | 05/11/2025 | Equipo de Desarrollo | Actualización arquitectura: MVC y API en Docker sobre Debian |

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
- **Arquitectura de Despliegue:** Contenedores Docker sobre Debian 12, base de datos MySQL externa
- **Fecha de Inicio Estimada:** 05/11/2025
- **Fecha de Puesta en Vivo (Go-Live) Objetivo:** 28/01/2026
- **Duración Total:** 12 semanas

---

## Propósito y Alcance

### Propósito

Definir el plan de implantación que garantice la transición ordenada y controlada del sistema Innovatech desde ambiente de desarrollo a producción, minimizando riesgos operativos e impactando positivamente en la continuidad del negocio.

### Alcance

**Incluye:**
- Configuración de servidor Debian 12 con Docker Engine
- Despliegue de aplicación web (CodeIgniter 4) en contenedor Docker
- Despliegue de API Backend (Node.js) en contenedor Docker
- Configuración de MySQL externo y conectividad
- Migración de base de datos MySQL con validación completa
- Despliegue de aplicación móvil (Flutter Android)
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
| Instalación Completa de Entorno Docker sobre Debian | 26/11/2025 | 3-4 | Pendiente |
| Finalización de Integración con APIs Externas | 10/12/2025 | 5-6 | Pendiente |
| Carga y Validación de Datos Maestros (80% muestra) | 24/12/2025 | 7-8 | Pendiente |
| Aprobación de Pruebas UAT (Usuarios Finales) | 07/01/2026 | 9-10 | Pendiente |
| Período de Estabilización en Producción | 21/01/2026 | 11 | Pendiente |
| **PUESTA EN VIVO (GO-LIVE)** | **28/01/2026** | **12** | **Pendiente** |

---

## Cronograma Detallado por Fases

### FASE I: PLANIFICACIÓN, APROVISIONAMIENTO E INFRAESTRUCTURA (Semanas 1 - 4)

Configuración de la infraestructura técnica completa sobre Debian con Docker y validación de requerimientos.

#### I.1 Aprovisionamiento de Servidor y Configuración Inicial

| ID | Tarea | Responsable | Inicio | Fin | Duración | Dependencia |
|----|-------|------------|--------|-----|----------|------------|
| 1.1 | Definición final de arquitectura con todas partes interesadas | Arquitecto de Software | S1-D1 | S1-D2 | 1 día | Ninguna |
| 1.2 | Provisión de servidor Debian 12 (físico o VPS cloud) | DevOps/IT | S1-D2 | S1-D3 | 1 día | 1.1 |
| 1.3 | Provisión de servidor dedicado para MySQL externo | DevOps/IT | S1-D2 | S1-D3 | 1 día | 1.1 |
| 1.4 | Adquisición y configuración de dominio DNS | IT | S1-D3 | S1-D4 | 1 día | Ninguna |
| 1.5 | Configuración de red privada entre servidor Docker y servidor MySQL | DevOps/IT | S1-D4 | S2-D1 | 2 días | 1.2, 1.3 |
| 1.6 | Solicitud y configuración de certificados SSL/TLS (Let's Encrypt) | DevOps/IT | S2-D1 | S2-D2 | 1 día | 1.4 |

**Entregables Fase I.1:**
- ✓ Servidores aprovisionados y accesibles
- ✓ Red privada configurada entre servidor Docker y MySQL
- ✓ Dominios y subdominios configurados
- ✓ Certificados SSL/TLS emitidos
- ✓ Documento de configuración de infraestructura

#### I.2 Instalación de Debian y Stack Tecnológico

| ID | Tarea | Responsable | Inicio | Fin | Duración | Dependencia |
|----|-------|------------|--------|-----|----------|------------|
| 1.7 | Instalación de Debian 12 (Bookworm) en servidor Docker | DevOps/IT | S2-D2 | S2-D3 | 1 día | 1.2 |
| 1.8 | Actualización de paquetes del sistema (apt update && upgrade) | DevOps/IT | S2-D3 | S2-D3 | 0.5 días | 1.7 |
| 1.9 | Instalación de Docker Engine en Debian | DevOps/IT | S2-D3 | S2-D4 | 1 día | 1.8 |
| 1.10 | Instalación de Docker Compose v2 | DevOps/IT | S2-D4 | S2-D4 | 0.5 días | 1.9 |
| 1.11 | Instalación de MySQL 8.0+ en servidor dedicado externo | DBA Senior | S2-D3 | S2-D5 | 2 días | 1.3 |
| 1.12 | Creación de base de datos innovatech_db y usuarios con permisos mínimos | DBA Senior | S2-D5 | S3-D1 | 1 día | 1.11 |
| 1.13 | Configuración de bind-address en MySQL para permitir conexiones externas | DBA Senior | S3-D1 | S3-D1 | 0.5 días | 1.12 |
| 1.14 | Prueba de conectividad desde servidor Docker hacia MySQL externo | DevOps/IT | S3-D1 | S3-D2 | 1 día | 1.5, 1.13 |

**Entregables Fase I.2:**
- ✓ Debian 12 instalado y actualizado
- ✓ Docker Engine + Docker Compose instalados
- ✓ MySQL externo accesible desde servidor Docker
- ✓ Base de datos innovatech_db creada
- ✓ Documento de configuración de software

#### I.3 Configuración de Seguridad y Cumplimiento Normativo

| ID | Tarea | Responsable | Inicio | Fin | Duración | Dependencia |
|----|-------|------------|--------|-----|----------|------------|
| 1.15 | Configuración de firewall UFW en servidor Debian (reglas entrada/salida) | DevOps/IT | S3-D2 | S3-D3 | 1 día | 1.9, 1.11 |
| 1.16 | Instalación y configuración de Fail2Ban para protección contra ataques | DevOps/IT | S3-D3 | S3-D4 | 1 día | 1.15 |
| 1.17 | Configuración de AppArmor en Debian | DevOps/IT | S3-D4 | S3-D5 | 1 día | 1.7 |
| 1.18 | Creación de política de respaldos automatizados (diarios + incrementales) | DBA Senior | S3-D5 | S4-D1 | 1 día | 1.12 |
| 1.19 | Configuración de monitoreo y alertas (Netdata o Prometheus) | DevOps/IT | S4-D1 | S4-D2 | 1 día | 1.9, 1.11 |
| 1.20 | Validación de seguridad: escaneo de puertos, vulnerabilidades | Especialista QA | S4-D2 | S4-D3 | 1 día | 1.15, 1.16 |
| 1.21 | Instalación de Nginx como reverse proxy para contenedores | DevOps/IT | S4-D3 | S4-D4 | 1 día | 1.9 |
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
| 2.1 | Creación de Dockerfile para aplicación CodeIgniter 4 | Desarrollador Backend | S5-D1 | S5-D2 | 1 día | Ninguna |
| 2.2 | Compilación de código CodeIgniter 4 optimizado para producción | Desarrollador Backend | S5-D2 | S5-D3 | 1 día | 2.1 |
| 2.3 | Build de imagen Docker innovatech-web:latest | Desarrollador Backend | S5-D3 | S5-D4 | 1 día | 2.2 |
| 2.4 | Push de imagen a Docker Hub o registry privado | Desarrollador Backend | S5-D4 | S5-D4 | 0.5 días | 2.3 |
| 2.5 | Configuración de variables de entorno (.env) para producción | DevOps/IT | S5-D4 | S5-D5 | 1 día | 2.3 |
| 2.6 | Despliegue de contenedor innovatech-web en servidor Debian | DevOps/IT | S5-D5 | S6-D1 | 2 días | 1.10, 2.4 |
| 2.7 | Configuración de volúmenes persistentes para uploads y logs | DevOps/IT | S6-D1 | S6-D2 | 1 día | 2.6 |
| 2.8 | Validación de acceso a MySQL externo desde contenedor web | DBA Senior | S6-D2 | S6-D3 | 1 día | 1.14, 2.6 |
| 2.9 | Pruebas básicas de conectividad HTTP del contenedor | Especialista QA | S6-D3 | S6-D4 | 1 día | 2.6 |

**Entregables Fase II.1:**
- ✓ Imagen Docker innovatech-web creada y documentada
- ✓ Contenedor desplegado y corriendo en Debian
- ✓ Conexión a MySQL externa verificada
- ✓ Volúmenes persistentes configurados
- ✓ Logs de inicialización sin errores críticos

#### II.2 Despliegue de API Backend (Node.js)

| ID | Tarea | Responsable | Inicio | Fin | Duración | Dependencia |
|----|-------|------------|--------|-----|----------|------------|
| 2.10 | Creación de Dockerfile para API Node.js/Express | Desarrollador Backend | S5-D1 | S5-D2 | 1 día | Ninguna |
| 2.11 | Compilación y optimización de código Node.js/Express | Desarrollador Backend | S5-D2 | S5-D3 | 1 día | 2.10 |
| 2.12 | Build de imagen Docker innovatech-api:latest | Desarrollador Backend | S5-D3 | S5-D4 | 1 día | 2.11 |
| 2.13 | Push de imagen a Docker Hub o registry privado | Desarrollador Backend | S5-D4 | S5-D4 | 0.5 días | 2.12 |
| 2.14 | Configuración de variables de entorno (JWT_SECRET, DB_PASS, etc.) | DevOps/IT | S5-D4 | S5-D5 | 1 día | 2.12 |
| 2.15 | Despliegue de contenedor innovatech-api en servidor Debian | DevOps/IT | S5-D5 | S6-D1 | 2 días | 1.10, 2.13 |
| 2.16 | Configuración de volúmenes persistentes para logs de API | DevOps/IT | S6-D1 | S6-D2 | 1 día | 2.15 |
| 2.17 | Validación de acceso a MySQL externo desde contenedor API | DBA Senior | S6-D2 | S6-D3 | 1 día | 1.14, 2.15 |
| 2.18 | Pruebas de endpoints API con Postman/Swagger | Especialista QA | S6-D3 | S6-D4 | 1 día | 2.15 |
| 2.19 | Validación de tokens JWT y autenticación | Especialista QA | S6-D4 | S6-D5 | 1 día | 2.14 |
| 2.20 | Pruebas de integración web ↔ API | Especialista QA | S6-D5 | S7-D1 | 2 días | 2.9, 2.19 |

**Entregables Fase II.2:**
- ✓ Imagen Docker innovatech-api creada y documentada
- ✓ Contenedor API funcionando en puerto 3000
- ✓ Autenticación JWT operativa
- ✓ Todos los endpoints documentados y probados
- ✓ Integración web-API verificada

#### II.3 Configuración de Docker Compose y Networking

| ID | Tarea | Responsable | Inicio | Fin | Duración | Dependencia |
|----|-------|------------|--------|-----|----------|------------|
| 2.21 | Creación de archivo docker-compose.yml para orquestación | DevOps/IT | S7-D1 | S7-D2 | 1 día | 2.6, 2.15 |
| 2.22 | Configuración de red interna Docker (bridge) entre contenedores | DevOps/IT | S7-D2 | S7-D3 | 1 día | 2.21 |
| 2.23 | Configuración de reverse proxy Nginx apuntando a contenedores | DevOps/IT | S7-D3 | S7-D4 | 1 día | 1.22, 2.21 |
| 2.24 | Validación de enrutamiento HTTP/HTTPS a través de Nginx | Especialista QA | S7-D4 | S7-D5 | 1 día | 2.23 |
| 2.25 | Pruebas de disponibilidad desde internet público | Especialista QA | S7-D5 | S8-D1 | 2 días | 2.24 |

**Entregables Fase II.3:**
- ✓ docker-compose.yml funcional
- ✓ Red Docker interna configurada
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
| 2.38 | Validación de conectividad con API backend | Especialista QA | S7-D5 | S8-D1 | 2 días | 2.20 |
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
| 5.3 | Rebuild y redeploy de imágenes Docker con configuración producción | DevOps/IT | S12-D5 | S12-D5 | 0.5 días | 5.2 |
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
- [ ] Imagen Docker innovatech-web desplegada
- [ ] Imagen Docker innovatech-api desplegada
- [ ] docker-compose.yml funcional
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

```
INTERNET
    │
    └──► Nginx Reverse Proxy (Puerto 80/443, SSL/TLS)
              │
              ▼
    ┌─────────────────────────────────────────────────┐
    │      SERVIDOR DEBIAN 12 (192.168.1.100)         │
    │                                                  │
    │   ┌──────────────────────────────────────────┐ │
    │   │     Docker Engine + Docker Compose       │ │
    │   │                                          │ │
    │   │  ┌────────────────────────────────────┐ │ │
    │   │  │  innovatech-web (Contenedor 1)     │ │ │
    │   │  │  - CodeIgniter 4 + PHP 8.0         │ │ │
    │   │  │  - Puerto Interno: 8080            │ │ │
    │   │  │  - Puerto Expuesto: 80             │ │ │
    │   │  │  - Nginx: proxy_pass a este puerto │ │ │
    │   │  └────────────────────────────────────┘ │ │
    │   │                                          │ │
    │   │  ┌────────────────────────────────────┐ │ │
    │   │  │  innovatech-api (Contenedor 2)     │ │ │
    │   │  │  - Node.js 18 + Express            │ │ │
    │   │  │  - Puerto Interno: 3000            │ │ │
    │   │  │  - Puerto Expuesto: 3000           │ │ │
    │   │  │  - Nginx: proxy_pass a este puerto │ │ │
    │   │  └────────────────────────────────────┘ │ │
    │   │                                          │ │
    │   │  Red Docker Bridge (172.18.0.0/16)      │ │
    │   │  - innovatech-web: 172.18.0.2          │ │
    │   │  - innovatech-api: 172.18.0.3          │ │
    │   └──────────────────────────────────────────┘ │
    └─────────────────────────────────────────────────┘
                      │
           Red Privada Corporativa (192.168.1.0/24)
                      │
                      ▼
    ┌─────────────────────────────────────────────────┐
    │   SERVIDOR MYSQL EXTERNO (192.168.1.50)         │
    │   - MySQL 8.0.35                                │
    │   - Puerto: 3306                                │
    │   - Base de datos: innovatech_db                │
    │   - Usuarios: innovatech_user (mínimos permisos)│
    │   - Respaldos Automatizados (diarios)           │
    └─────────────────────────────────────────────────┘
                      │
           (Internet - Conexiones HTTPS)
                      │
              ┌───────┴───────┐
              │               │
              ▼               ▼
        ┌──────────┐    ┌──────────┐
        │ API      │    │ API      │
        │ Factus   │    │ PayU     │
        │(Sandbox) │    │(Sandbox) │
        └──────────┘    └──────────┘
```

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
- Docker Engine: 24.0+
- Docker Compose: v2.20+
- Nginx: 1.22+
- UFW Firewall
- Fail2Ban
- Netdata (monitoreo)

---

## Docker Compose - Configuración

### Archivo docker-compose.yml

```yaml
version: '3.9'

services:
  # Aplicación Web MVC - CodeIgniter 4
  innovatech-web:
    image: innovatech/web:latest
    container_name: innovatech-web
    restart: unless-stopped
    ports:
      - "8080:80"
    volumes:
      - ./uploads:/var/www/html/writable/uploads
      - ./logs/web:/var/www/html/writable/logs
      - ./sessions:/var/www/html/writable/session
    environment:
      - DB_HOST=192.168.1.50
      - DB_PORT=3306
      - DB_NAME=innovatech_db
      - DB_USER=${DB_USER}
      - DB_PASSWORD=${DB_PASSWORD}
      - API_BASE_URL=http://innovatech-api:3000
      - CI_ENVIRONMENT=production
      - APP_BASE_URL=https://innovatech.com
    networks:
      - innovatech-network
    depends_on:
      - innovatech-api
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost/health"]
      interval: 30s
      timeout: 10s
      retries: 3

  # API Backend - Node.js + Express
  innovatech-api:
    image: innovatech/api:latest
    container_name: innovatech-api
    restart: unless-stopped
    ports:
      - "3000:3000"
    volumes:
      - ./logs/api:/usr/src/app/logs
      - ./uploads:/usr/src/app/uploads
    environment:
      - NODE_ENV=production
      - PORT=3000
      - DB_HOST=192.168.1.50
      - DB_PORT=3306
      - DB_NAME=innovatech_db
      - DB_USER=${DB_USER}
      - DB_PASSWORD=${DB_PASSWORD}
      - JWT_SECRET=${JWT_SECRET}
      - JWT_EXPIRATION=24h
      - API_FACTUS_URL=https://api.factus.com.co
      - API_FACTUS_CLIENT_ID=${FACTUS_CLIENT_ID}
      - API_FACTUS_SECRET=${FACTUS_SECRET}
      - API_PAYU_URL=https://api.payulatam.com
      - API_PAYU_MERCHANT_ID=${PAYU_MERCHANT_ID}
      - API_PAYU_ACCOUNT_ID=${PAYU_ACCOUNT_ID}
      - API_PAYU_API_KEY=${PAYU_API_KEY}
    networks:
      - innovatech-network
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3000/health"]
      interval: 30s
      timeout: 10s
      retries: 3

networks:
  innovatech-network:
    driver: bridge
    ipam:
      config:
        - subnet: 172.18.0.0/16
          gateway: 172.18.0.1
```

### Archivo .env (Ejemplo)

```bash
# Base de Datos MySQL Externa
DB_USER=innovatech_user
DB_PASSWORD=SuperSecurePassword123!

# JWT Authentication
JWT_SECRET=your-256-bit-secret-key-here

# Factus (Facturación Electrónica)
FACTUS_CLIENT_ID=your-factus-client-id
FACTUS_SECRET=your-factus-secret-key

# PayU (Pasarela de Pagos)
PAYU_MERCHANT_ID=your-payu-merchant-id
PAYU_ACCOUNT_ID=your-payu-account-id
PAYU_API_KEY=your-payu-api-key
```

### Comandos de Despliegue

```bash
# 1. Clonar repositorio o subir archivos
cd /opt/innovatech

# 2. Construir imágenes (si aplica)
docker build -t innovatech/web:latest ./web
docker build -t innovatech/api:latest ./api

# 3. Subir a registry (opcional)
docker push innovatech/web:latest
docker push innovatech/api:latest

# 4. Iniciar servicios
docker-compose up -d

# 5. Verificar estado
docker-compose ps
docker-compose logs -f

# 6. Verificar salud de contenedores
docker inspect innovatech-web | grep -i health
docker inspect innovatech-api | grep -i health
```

---

## Nginx - Configuración Reverse Proxy

### Archivo /etc/nginx/sites-available/innovatech

```nginx
upstream innovatech_web {
    server localhost:8080;
}

upstream innovatech_api {
    server localhost:3000;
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

    # Proxy a aplicación web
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

    # Proxy a API Node.js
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

**2. Seguridad de Contenedores Docker:**
- Ejecutar contenedores como usuario no-root
- Usar imágenes base oficiales y verificadas
- Escanear vulnerabilidades con Trivy o Snyk
- Limitar recursos (CPU, memoria) por contenedor
- Usar Docker secrets para credenciales sensibles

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
| **Contenedor Docker no inicia correctamente** | Alto | Media | **CRÍTICO** | Validar imágenes antes de despliegue, logs detallados, rollback a versión anterior |
| **Pérdida de conexión con MySQL externo** | Crítico | Baja | **CRÍTICO** | Configurar conexión redundante, health checks, reintentos automáticos, alertas inmediatas |
| **Fallos de Migración de Datos** | Alto | Media | **CRÍTICO** | Pre-validar scripts ETL, ejecutar migración de prueba, mantener legacy activo 30 días post-go-live |
| **Integración con Factus falla en producción** | Alto | Baja | **CRÍTICO** | Testing exhaustivo en sandbox, contacto directo con equipo Factus, plan fallback manual |
| **Integración con PayU rechaza transacciones** | Alto | Baja | **CRÍTICO** | Testing con sandbox, validación de credenciales, plan de reintentos automáticos |
| **Nginx reverse proxy no enruta correctamente** | Alto | Baja | **CRÍTICO** | Validar configuración con nginx -t, pruebas de carga, configuración de respaldo |
| **Defectos críticos no detectados en UAT** | Alto | Baja | **CRÍTICO** | Casos de prueba exhaustivos, pruebas de stress, validación cruzada |
| **Caída de infraestructura durante go-live** | Crítico | Muy Baja | **CRÍTICO** | Respaldos diarios, plan de rollback validado, servidor standby |
| **Baja performance de contenedores** | Medio | Media | **ALTO** | Pruebas de carga en UAT, optimización de recursos Docker, monitoreo continuo |
| **Certificado SSL/TLS expira** | Medio | Baja | **MEDIO** | Renovación automática con certbot, alertas 30 días antes de expiración |
| **Disk full en servidor Debian** | Alto | Media | **ALTO** | Monitoreo de espacio en disco, rotación de logs, limpieza de imágenes Docker antiguas |
| **Resistencia de usuarios al cambio** | Medio | Alta | **MEDIO** | Comunicación continua, capacitación exhaustiva, super-usuarios designados |

### Procedimiento de Escala

```
Problema Identificado
        │
        ▼
¿Impacto Crítico?
    │     │
   No     Si
    │     └─────────────────────┐
    │                           ▼
    └──► Ticket QA         Contactar Gerente Proyecto
         │                 │
         ▼                 ▼
    Asignar a            Conferencia con:
    Desarrollador        - DevOps/IT
                        - DBA
                        - Arquitecto
                        │
                        ▼
                    Decisión:
                    ├─ Continuar (fix inmediato)
                    ├─ Pausar (análisis profundo)
                    └─ Rollback (recuperación)
```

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
- ✓ Contenedores Docker operando sin **errores críticos** durante 7 días consecutivos
- ✓ **100% de datos maestros migrados y validados**
- ✓ Uptime del sistema ≥ **99.5%** en primera semana
- ✓ Tiempo promedio de respuesta API **< 200ms**
- ✓ Integraciones Factus y PayU **funcionando 100%**
- ✓ Carga de página web **< 3 segundos**
- ✓ Aplicación móvil instalable desde Google Play Store
- ✓ Nginx reverse proxy enrutando correctamente
- ✓ Conexión estable con MySQL externo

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
- ✓ Documentación técnica completa (Dockerfiles, docker-compose, Nginx)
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
| **Contenedores Docker no inician o fallan constantemente** | Media | Rollback a imágenes anteriores, análisis de logs |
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
2. Detener contenedores Docker:
   ```bash
   docker-compose down
   ```
3. Restauración de backup MySQL preproducción (1-2 horas)
4. Rollback a imágenes Docker anteriores:
   ```bash
   docker-compose -f docker-compose.rollback.yml up -d
   ```
5. Validación de integridad de datos restaurados
6. Cambio de DNS apuntando a sistema legacy (si aplica)
7. Verificación de que sistema legacy está operativo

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
- [ ] Imágenes Docker reconstruidas y probadas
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
- [ ] Imágenes Docker finales construidas y probadas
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
- [ ] Imágenes Docker descargadas en servidor Debian

### Durante Go-Live

- [ ] [T-00:00] Suspensión de acceso a sistema legacy
- [ ] [T+00:15] Inicio de contenedores Docker:
  ```bash
  docker-compose up -d
  ```
- [ ] [T+00:30] Verificación de que contenedores están corriendo:
  ```bash
  docker-compose ps
  ```
- [ ] [T+01:00] Validación de conectividad con MySQL externo
- [ ] [T+01:30] DNS actualizado a servidor Debian producción
- [ ] [T+02:00] Validación de Nginx reverse proxy funcionando
- [ ] [T+02:30] Validación de Factus generando facturas
- [ ] [T+03:00] Validación de PayU procesando transacciones
- [ ] [T+03:30] Confirmación de que sistema está 100% operativo
- [ ] [T+04:00] Apertura general a usuarios

### Post Go-Live (Primeras 24 Horas)

- [ ] Monitoreo continuo de contenedores Docker (CPU, memoria, logs)
- [ ] Soporte de 24/7 en modo alerta
- [ ] Recolección de feedback de usuarios
- [ ] Documentación de incidencias encontradas
- [ ] Comunicado de estado cada 4 horas a Comité Directivo
- [ ] Validación de que no hay pérdida de datos
- [ ] Verificación de logs de aplicación y Nginx

### Post Go-Live (Primeros 7 Días)

- [ ] Operación estable del sistema
- [ ] Contenedores sin reinicios inesperados
- [ ] Menos de 5 defectos no críticos reportados
- [ ] Usuarios operan sin mayor fricción
- [ ] Métricas de rendimiento dentro de especificaciones
- [ ] Autorización para "estabilización completada"

---

## Comandos de Soporte y Troubleshooting

### Comandos Docker Esenciales

```bash
# Ver contenedores corriendo
docker-compose ps

# Ver logs en tiempo real
docker-compose logs -f

# Ver logs de un contenedor específico
docker logs innovatech-web -f
docker logs innovatech-api -f

# Reiniciar contenedor
docker-compose restart innovatech-web
docker-compose restart innovatech-api

# Detener todos los contenedores
docker-compose down

# Iniciar todos los contenedores
docker-compose up -d

# Ver uso de recursos
docker stats

# Acceder a shell dentro del contenedor
docker exec -it innovatech-web /bin/bash
docker exec -it innovatech-api /bin/sh

# Ver redes Docker
docker network ls
docker network inspect innovatech_innovatech-network

# Limpiar imágenes antiguas
docker image prune -a

# Limpiar volúmenes no usados
docker volume prune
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

[Incluye tabla de Responsabilidades, Accountability, Consultados, Informados]

### B. Diagrama de Gantt

[Archivo externo: Gantt_InnovatechDeployment.xlsx]

### C. Dockerfiles de Referencia

**Dockerfile - Aplicación Web (CodeIgniter 4)**

```dockerfile
FROM php:8.0-apache

# Instalar extensiones PHP
RUN docker-php-ext-install mysqli pdo pdo_mysql

# Habilitar mod_rewrite
RUN a2enmod rewrite

# Copiar código de aplicación
COPY ./web /var/www/html

# Configurar permisos
RUN chown -R www-data:www-data /var/www/html/writable

# Exponer puerto
EXPOSE 80

CMD ["apache2-foreground"]
```

**Dockerfile - API Backend (Node.js)**

```dockerfile
FROM node:18-alpine

WORKDIR /usr/src/app

# Copiar package.json
COPY package*.json ./

# Instalar dependencias
RUN npm ci --only=production

# Copiar código fuente
COPY . .

# Exponer puerto
EXPOSE 3000

# Usuario no-root
USER node

CMD ["node", "server.js"]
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
