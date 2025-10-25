PLAN DE PRUEBAS

## Proyecto: Innovatech Dynamics
**Versión del Software a Probar:** 1.0  
**Entorno de Prueba:** Servidor Hostinger (QA)  
**Fecha de Inicio:** 23/10/2025  
**Fecha Fin (Aprobación UAT):** 25/10/2025

---

## 1. Alcance y Tipos de Pruebas

### Objetivos de la Prueba
- Validar funcionalidades frente a requerimientos establecidos.
- Garantizar integridad de datos y comunicación entre módulos.
- Detectar errores previos a producción.
- Verificar experiencia de usuario y rendimiento.

### Tipos de Pruebas Incluidas
| Tipo de Prueba                 | Descripción                                | Responsable         | Estado de Inclusión   |
| ------------------------------ | ------------------------------------------ | ------------------- | --------------------- |
| Unitarias                      | Validación de código por componente/módulo | Desarrolladores     | Sí, completadas       |
| Funcionales                    | Validación operaciones CRUD y flujos       | QA                  | Sí                   |
| Integración                    | Validación entre frontend, backend y BD    | IT/QA Tester        | Sí                   |
| Rendimiento/Carga              | Respuesta servidor en picos de usuarios    | QA/IT               | No                   |
| UAT (Aceptación de Usuario)    | Validación por usuario final               | Usuarios Clave      | No                   |
| Seguridad                      | Validación accesos, roles, autenticación   | QA                  | Sí                   |

---

## 2. Estrategia y Criterios de Prueba

**Suspensión:** Si el 20% de pruebas críticas fallan, la fase se detiene.  
**Inicio:** Entorno QA estable, datos cargados y configuraciones listas.  
**Finalización:** 95% de casos aprobados y ningún defecto Alta abierto.

### Severidad de Defectos
| Severidad | Descripción                                    | Acción Requerida                       |
| --------- | ---------------------------------------------- | -------------------------------------- |
| Alta      | Impide funciones críticas, sin solución temporal | Resolución inmediata (24h máximo)      |
| Media     | Funciona con fallos, solución alterna requerida  | Antes de la firma UAT                  |
| Baja      | Error visual/formatos/documental                 | Hasta la primera actualización (Patch) |

---

## 3. Matriz de Trazabilidad de Casos

Registro formal de la ejecución de pruebas, incluyendo estado aprobado/no aprobado y defectos reportados. (Ver detalle completo en el siguiente enlace)

[Pruebas de sofware - Hojas de cálculo de Google](https://docs.google.com/spreadsheets/d/1dix3__aJ0P9GfUeQQltv-KM4-3Al2-NxKeHDmZHbgZY/edit?pli=1&gid=0#gid=0)

---

## 4. Registro de Defectos

| ID Defecto   | Fecha Reporte | Descripción                                      | Módulo     | Severidad | Responsable        | Fecha Estimada | Estado      |
| ------------ | ------------- | ------------------------------------------------ | ---------- | --------- | ----------------- | -------------- | ----------- |
| D-LOG-001    | 28/09/2025    | No llega correo recuperación                      | Login      | Alta      | Valery Cobos      | 08/11/2025     | En proceso  |
| D-LOG-002    | 28/09/2025    | Redirige login sin comprobación                   | Login      | Alta      | Valery Cobos      | 08/11/2025     | En proceso  |
| D-REG-001    | 28/09/2025    | Mensaje incorrecto por correo duplicado           | Registro   | Alta      | Valery Cobos      | 08/11/2025     | En proceso  |
| D-PRO-001    | 28/09/2025    | Se crea producto con campos vacíos                | Productos  | Media     | Valery Cobos      | 08/11/2025     | En proceso  |
| D-PRO-002    | 28/09/2025    | No se actualiza stock desde 'pedido proveedor'    | Productos  | Alta      | Valery Cobos      | 08/11/2025     | En proceso  |
| D-PRO-003    | 28/09/2025    | Permite stock negativo                           | Productos  | Alta      | Valery Cobos      | 08/11/2025     | En proceso  |
| D-PRO-004    | 28/09/2025    | No muestra error por nombre largo                 | Productos  | Alta      | Valery Cobos      | 08/11/2025     | En proceso  |
| D-PRO-005    | 28/09/2025    | No muestra error por imagen inválida              | Productos  | Alta      | Valery Cobos      | 08/11/2025     | En proceso  |
| D-REG-002    | 03/01/2025    | No valida contraseña débil                        | Registro   | Alta      | Valery Cobos      | 08/11/2025     | Completado  |

---

## 5. Conclusión Final del Plan de Pruebas

**Estado actual:**
- Total de casos ejecutados: **32**
- Casos aprobados: **23**
- Casos no aprobados: **9**
- Porcentaje de aprobación: **71.88%**

**No se cumple el criterio para liberación a producción:**
- Se requiere **95%** de aprobación y **0** defectos de severidad Alta abiertos.
- Actualmente hay **8 defectos de severidad Alta** y solo **1** Alta solucionado (D-REG-002).

**Principales módulos afectados:** Login, Registro y Productos.

**Prioridades para corrección:**
- Dar resolución inmediata a los defectos de **severidad Alta**, especialmente en funcionalidades críticas como autenticación, registro y gestión de productos.
- Corregir los defectos que impiden el cumplimiento de los mensajes de error clave y validaciones de formatos.
- Evaluar la mejora de controles para evitar inconsistencias en los flujos de registro, recuperación y gestión de productos.

**Recomendación:**
> *No es recomendable migrar la versión actual a producción hasta corregir la totalidad de los defectos críticos (Alta)*. El sistema requiere una nueva ejecución de pruebas una vez corregidas para validar cumplimiento de criterios y asegurar su estabilidad y calidad en ambiente productivo.

**Consulta de Resultados Detallados**
Para consultar el detalle y evidencias de todos los casos ejecutados y defectos registrados, acceda a la hoja oficial:

[Pruebas de sofware - Hojas de cálculo de Google](https://docs.google.com/spreadsheets/d/1dix3__aJ0P9GfUeQQltv-KM4-3Al2-NxKeHDmZHbgZY/edit?pli=1&gid=0#gid=0)

---

_El presente plan es parte de la documentación formal de QA para el Proyecto Innovatech Dynamics. Sus registros y observaciones corresponden a la ejecución en entorno QA previo a despliegue de producción._
