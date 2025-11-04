# Innovatech Docs

Documentación completa del Sistema Innovatech Dynamics. Guía de referencia para arquitectura, planes de proyecto, testing, operaciones y métricas.

---

## Inicio	

- [Overview](Overview)

---

## Planes de Proyecto

- [Plan de Implantación](PLAN-DE-IMPLANTACIÓN)
- [Plan de Rollback](PLAN-DE-ROLLBACK)
- [Plan de Migración de Datos](PLAN-DE-MIGRACIÓN-DE-DATOS)

---

## Testing

### Informes de Pruebas

- [Informe de Pruebas Automatizadas](Informe-de-Pruebas-Automatizadas)
- [Informe de Pruebas (Extenso)](Informe-de-Pruebas-Automatizadas---)
- [Informe Detallado - Errores Detectados](Informe-de-Testing-Detallado-–-Errores-Detectados)
- [Informe Final - Innovatech v1.0](Informe-de-Testing-Innovatech-v1.0)

### Planes de Pruebas

- [Plan de Pruebas Web](PLAN-DE-PRUEBAS-WEB)
- [Plan de Pruebas Móvil](PLAN-DE-PRUEBAS-MOVIL)

### Reportes Específicos

- [Reporte Testing Plataforma](Reporte-detallado-de-testing-Plataforma)
- [Retrospectiva Sprint 1](Retrospectiva-de-Calidad-Sprint-1-Innovatech)

---

## Arquitectura

### Documentos Principales

- [Tabla de Contenidos (Completa)](Tabla-Contenidos-Simple)
- [Documento de Arquitectura (DAS)](Documento-de-Arquitectura-del-Sistema)

### Diagramas Técnicos

- [Diagrama Detallado de Contenedores Docker](Diagrama-Contenedores-Detallado)
- [Diagramas de Secuencia Mermaid (10+ flujos)](Diagramas-Secuencia-Mermaid)
- [Diagrama de Arquitectura de Integraciones](Diagrama-Arquitectura-Integraciones)

### Integraciones Externas

- [Integración Factus SAS - Documentación Técnica](Integracion-Factus-Documentacion)
- [Integración con API PayU - Documentación Técnica](Integracion-PayU-Documentacion)

### Infraestructura y Despliegue

- [Requisitos para Arquitectura de Despliegue](Requisitos-Arquitectura-Despliegue)
- [Requisitos de Hardware y Despliegue (Resumen)](Requisitos-Hardware-Despliegue-Resumen)

---

## Métricas y Calidad

- [Dashboard de Métricas](Dashboard-de-Métricas-de-Calidad)
- [Matriz de Riesgos](MATRIZ-DE-RIESGOS)

---

## Operaciones

### Comandos y Scripts

- [Comandos de Backup Pre-Migración](A-Comandos-de-Backup-Pre-Migración)
- [Scripts ETL Completos](B-Scripts-ETL-Completos-PHP-PDO)

### Validación

- [Matrices de Validación](C-Matrices-de-Validación)
- [Certificaciones y Aprobaciones](D-Certificaciones-y-Aprobaciones)

---

## Especificaciones Técnicas

### Stack Tecnológico

- **Frontend Web:** CodeIgniter 4 (PHP 8.0+)
- **Frontend Móvil:** Flutter (Dart)
- **Backend:** Node.js 18 LTS (Express)
- **Base de Datos:** MySQL 8.0+
- **Contenedores:** Docker 24.0+, Docker Compose 2.20+
- **Infraestructura:** Ubuntu Server 22.04 LTS

### Integraciones

- **Facturación:** Factus SAS (DIAN Colombia)
- **Pagos:** PayU (Latam)
- **Caché:** Redis 7 (Opcional)

---

## Guía Rápida

### Para Desarrolladores

1. [Comienza aquí: Overview](Overview)
2. [Lee la Arquitectura](Documento-de-Arquitectura-del-Sistema)
3. [Revisa los Diagramas](Diagramas-Secuencia-Mermaid)
4. [Entiende las Integraciones](Integracion-Factus-Documentacion)

### Para DevOps

1. [Requisitos Hardware](Requisitos-Hardware-Despliegue-Resumen)
2. [Plan de Implantación](PLAN-DE-IMPLANTACIÓN)
3. [Scripts y Comandos](A-Comandos-de-Backup-Pre-Migración)
4. [Plan de Rollback](PLAN-DE-ROLLBACK)

### Para QA/Testing

1. [Plan de Pruebas Web](PLAN-DE-PRUEBAS-WEB)
2. [Plan de Pruebas Móvil](PLAN-DE-PRUEBAS-MOVIL)
3. [Informes de Pruebas](Informe-de-Pruebas-Automatizadas)
4. [Matriz de Riesgos](MATRIZ-DE-RIESGOS)

### Para Stakeholders

1. [Overview del Proyecto](Overview)
2. [Plan de Implantación](PLAN-DE-IMPLANTACIÓN)
3. [Dashboard de Métricas](Dashboard-de-Métricas-de-Calidad)
4. [Informe Final](Informe-de-Testing-Innovatech-v1.0)

---

## Convenciones de Documentación

| Elemento | Convención | Ejemplo |
|----------|-----------|---------|
| Archivos Markdown | Nombre-descriptivo.md | Tabla-Contenidos-Simple.md |
| Enlaces internos | [Texto](NombreDelArchivo) | [Overview](Overview) |
| Anchlas en secciones | [Texto](#sección-kebab-case) | [Ver sección](#1-introducción) |
| Directorios | camelCase sin espacios | /diagrama-contenedores/ |

---

## Historial de Versiones

| Versión | Fecha | Descripción |
|---------|-------|-------------|
| 1.0 | Noviembre 2025 | Versión inicial con arquitectura, integraciones y planes |
| 0.9 | Octubre 2025 | Documentación en desarrollo |

---

## Contribuyentes

- **Equipo de Arquitectura:** Diseño y especificación técnica
- **Equipo de Desarrollo:** Implementación y códigos
- **Equipo de QA:** Planes de pruebas y reportes
- **Equipo DevOps:** Infraestructura y operaciones

---

## Soporte y Contacto

- **Documentación Técnica:** Wiki del Proyecto
- **Reporte de Errores:** GitHub Issues
- **Preguntas:** Discusiones del Proyecto
- **Email:** equipo@innovatech.com

---

**Última actualización:** Noviembre 4, 2025

**Versión:** 1.0

**Mantenido por:** Equipo de Arquitectura - Innovatech Dynamics


