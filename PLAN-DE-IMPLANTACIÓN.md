**Propósito:** Definir las fases, tareas, responsables y plazos necesarios para la exitosa puesta en marcha del nuevo sistema de software.

**Proyecto:** Sistema E-Commerce Innovatech 
**Objetivo Principal:** Implantar plataforma web e-commerce integrada con backend PHP/MySQL, migración de datos desde sistema legacy, capacitación de usuarios y puesta en producción en 22 semanas.  
**Fecha de Inicio Estimada:** 04/11/2025  
**Fecha de Puesta en Vivo (Go-Live) Objetivo:** 15/04/2026

---

## 1. Resumen de Hitos del Proyecto

| Hito Clave | Fecha Objetivo | Estado |
|------------|---------------|--------|
| Fase 1: Aprobación de Alcance | 25/11/2025 | Pendiente |
| Fase 2: Instalación de Entorno de Prueba (QA) | 09/12/2025 | Pendiente |
| Fase 3: Carga y Pruebas de Datos Maestros | 13/01/2026 | Pendiente |
| Fase 4: Aprobación de Pruebas UAT (Usuarios) | 10/02/2026 | Pendiente |
| PUESTA EN VIVO (GO-LIVE) | 15/04/2026 | Pendiente |

---

## 2. Cronograma Detallado por Fases

El cronograma se divide en fases que garantizan una progresión lógica y controlada del proyecto.

### FASE I: INICIO Y PLANIFICACIÓN (Semanas 1 - 4)

| ID Tarea | Tarea | Responsable | Inicio (Semana) | Fin (Semana) |
|----------|-------|-------------|-----------------|--------------|
| 1.1 | Kick-Off oficial del proyecto y presentación del equipo | Gerente de Proyecto | 1 | 1 |
| 1.2 | Definición y aprobación final del alcance (scope) | Comité Directivo | 1 | 2 |
| 1.3 | Levantamiento detallado de requerimientos funcionales (Workshops) | Consultor Funcional | 2 | 4 |
| 1.4 | Revisión y documentación de las brechas (Gaps) entre sistema actual y nuevo | Equipo Funcional/IT | 3 | 4 |
| 1.5 | Configuración de los permisos y accesos de los usuarios clave al entorno de prueba | IT/Proveedor | 4 | 4 |

**Entregables Fase I:**
- Acta de inicio del proyecto
- Documento de alcance aprobado y firmado
- Matriz de requerimientos funcionales
- Análisis de brechas (GAP Analysis)
- Credenciales de acceso entorno QA

---

### FASE II: CONFIGURACIÓN Y DESARROLLO (Semanas 5 - 12)

| ID Tarea | Tarea | Responsable | Inicio (Semana) | Fin (Semana) |
|----------|-------|-------------|-----------------|--------------|
| 2.1 | Instalación y configuración del entorno de pruebas (QA) | IT | 5 | 5 |
| 2.2 | Configuración inicial de parámetros del sistema (catálogos, roles, permisos) | Consultor Funcional | 5 | 8 |
| 2.3 | Desarrollo o ajuste de integraciones con sistemas externos (APIs, pasarelas de pago) | Equipo de Desarrollo | 6 | 10 |
| 2.4 | Desarrollo de reportes personalizados y formatos de impresión (facturas, pedidos) | Equipo de Desarrollo | 9 | 12 |
| 2.5 | Preparación y limpieza de datos maestros para migración (usuarios, productos, categorías) | Usuarios Clave | 10 | 12 |

**Entregables Fase II:**
- Servidor QA funcional con aplicación web desplegada
- Catálogos maestros configurados (40 tablas)
- Integraciones API documentadas y probadas
- Reportes personalizados en formato PDF/Excel
- Datos maestros validados y limpios para migración

---

### FASE III: PRUEBAS Y CAPACITACIÓN (Semanas 13 - 18)

| ID Tarea | Tarea | Responsable | Inicio (Semana) | Fin (Semana) |
|----------|-------|-------------|-----------------|--------------|
| 3.1 | Migración de prueba de datos maestros al entorno QA (10% muestra) | IT | 13 | 13 |
| 3.2 | Pruebas Funcionales Integrales (Consultor y Usuarios Clave) | Consultor Funcional | 14 | 15 |
| 3.3 | Desarrollo del material de capacitación y manuales de usuario | Capacitación | 15 | 16 |
| 3.4 | Capacitación a usuarios finales (sesiones por módulo: ventas, inventario, PQRS) | Capacitación | 17 | 18 |
| 3.5 | Pruebas de Aceptación de Usuario (UAT) y firma de aprobación | Usuarios Finales | 18 | 18 |

**Entregables Fase III:**
- Reporte de migración parcial (validación 10%)
- Casos de prueba funcionales ejecutados y aprobados
- Manuales de usuario por módulo
- Certificados de capacitación
- Acta de aprobación UAT firmada

---

### FASE IV: PUESTA EN VIVO (GO-LIVE) Y CIERRE (Semanas 19 - 22)

| ID Tarea | Tarea | Responsable | Inicio (Semana) | Fin (Semana) |
|----------|-------|-------------|-----------------|--------------|
| 4.1 | Instalación y configuración final del entorno de Producción | IT | 19 | 19 |
| 4.2 | Migración final de datos maestros e históricos (40 tablas completas) | IT | 19 | 20 |
| 4.3 | Inicio de Operación (Go-Live) | Usuarios Finales | 20 | 20 |
| 4.4 | Soporte post-implementación (Periodo de estabilización y monitoreo) | Proveedor/IT | 20 | 22 |
| 4.5 | Cierre oficial del proyecto y lecciones aprendidas | Gerente de Proyecto | 22 | 22 |

**Entregables Fase IV:**
- Servidor de producción certificado y en operación
- Base de datos migrada con validación 100%
- Sistema en vivo y accesible a usuarios finales
- Reporte de incidencias post-go-live
- Documento de cierre y lecciones aprendidas

---

## 3. Plan de Mitigación de Riesgos

Lista de los principales riesgos identificados y la acción preventiva asociada.

| Riesgo Identificado | Impacto (Alto/Medio/Bajo) | Plan de Contingencia/Mitigación |
|---------------------|---------------------------|----------------------------------|
| Retraso en la Migración de Datos | Alto | Asignar un segundo especialista en datos y validar la estructura de la BD antes de la Fase III. Preparar scripts ETL con 2 semanas de anticipación. |
| Resistencia al Cambio de Usuarios Clave | Medio | Realizar sesiones de coaching individual y nombrar "Super Usuarios" con incentivos. Implementar programa de change management. |
| Brecha Funcional Crítica No Identificada | Alto | Incluir una revisión de 4 ojos (Consultor y Usuario) en la aprobación de la Tarea 1.3. Documentar todas las brechas con severidad. |
| Fallos de Integración con Pasarelas de Pago | Medio | Establecer un entorno de pruebas espejo para simular transacciones en vivo antes del Go-Live. Ejecutar pruebas con sandbox. |
| Problemas de Rendimiento en Producción | Alto | Realizar pruebas de carga y stress testing en QA durante semana 16. Dimensionar servidor según proyecciones de tráfico. |
| Incompatibilidad de versiones PHP/MySQL | Medio | Validar compatibilidad de versiones (PHP 8.2+, MySQL 8.0.35) en semana 5. Documentar dependencias. |
| Pérdida de Datos Durante Migración | Alto | Ejecutar backups completos pre y post migración. Mantener sistema legacy activo hasta validación 100%. Plan de rollback documentado. |
| Falta de Documentación Técnica | Bajo | Asignar recurso dedicado a documentación desde semana 1. Revisar documentación en cada fase. |

---

## 4. Recursos y Responsables

| Rol | Nombre | Responsabilidad Principal | Dedicación |
|-----|--------|---------------------------|------------|
| Gerente de Proyecto | [Nombre] | Coordinación general, seguimiento y reportes | 100% |
| Consultor Funcional | [Nombre] | Configuración, GAP analysis, pruebas | 100% |
| DBA Senior | [Nombre] | Migración de datos, backups, optimización | 80% |
| Desarrollador Backend | [Nombre] | Integraciones, APIs, reportes | 100% |
| Desarrollador Frontend | [Nombre] | Interfaz web, UX/UI | 100% |
| Especialista QA | [Nombre] | Pruebas funcionales, UAT | 100% |
| Capacitador | [Nombre] | Material y sesiones de capacitación | 50% |
| Usuarios Clave | [Nombres] | Validación, pruebas, feedback | 30% |

---

## 5. Criterios de Éxito

El proyecto se considerará exitoso cuando:

1. Sistema en producción operando sin errores críticos
2. 100% de datos maestros migrados y validados
3. Usuarios capacitados y certificados
4. Aprobación UAT firmada por usuarios clave
5. Tiempo de inactividad durante Go-Live menor a 6 horas
6. Cero pérdida de datos durante migración
7. Integración con pasarelas de pago funcionando
8. Reportes personalizados generándose correctamente
9. Satisfacción de usuarios mayor a 80%
10. Documentación técnica y manuales completos

---

## 6. Comunicación y Reportes

| Tipo de Reporte | Frecuencia | Audiencia | Responsable |
|-----------------|-----------|-----------|-------------|
| Reporte de Avance Semanal | Semanal | Equipo Proyecto | Gerente Proyecto |
| Reporte Ejecutivo | Quincenal | Comité Directivo | Gerente Proyecto |
| Actas de Reunión | Por reunión | Participantes | Gerente Proyecto |
| Reporte de Incidencias | Diario (Post Go-Live) | IT/Soporte | DBA/IT |
| Dashboard de Métricas | Tiempo real | Todos | Gerente Proyecto |

---

## Anexos

<a href="https://docs.google.com/spreadsheets/d/18q1IOOdmkU9QYL3kHKjoGsC1wlqUFi4KyY6dD8zvmGw/edit?gid=533714430#gid=533714430">A. Diagrama de Gantt

<a href="https://docs.google.com/spreadsheets/d/18q1IOOdmkU9QYL3kHKjoGsC1wlqUFi4KyY6dD8zvmGw/edit?gid=533714430#gid=533714430">B. Matriz RACI

<a href="https://docs.google.com/spreadsheets/d/18q1IOOdmkU9QYL3kHKjoGsC1wlqUFi4KyY6dD8zvmGw/edit?gid=533714430#gid=533714430">C. Checklist de Go-Live

<a href="https://github.com/kirito1033/InnovatechDynamics-Testing/wiki/D.-PLAN-DE-ROLLBACK">D. Plan de Rollback

---

**Elaborado por:** Gerente de Proyecto TI  
**Revisado por:** Comité Directivo  
**Aprobado por:** Gerencia General  
**Fecha:** 23/10/2025  
**Versión:** 1.0
