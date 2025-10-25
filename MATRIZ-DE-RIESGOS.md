 MATRIZ DE RIESGOS

**Propósito:** Identificar, evaluar, priorizar y establecer planes de mitigación para los riesgos inherentes al proyecto de implantación del nuevo software.  
**Proyecto:** Innovatech Technology  
**Fecha de Elaboración:** 23/10/2025  
**Responsable de la Matriz:** Angela Salgado, gerente  
**Umbral de Riesgo Aceptable:** Todo riesgo con "Nivel de Riesgo" Alto debe tener un plan de respuesta inmediato.

---

## 1. Escala de Evaluación de Riesgos

Para garantizar la uniformidad en la evaluación, utilizaremos las siguientes escalas:

### A. Escala de Probabilidad (P)

| Nivel | Descripción | Valor |
|-------|-------------|-------|
| Baja  | Es muy improbable que ocurra (Menos del 10%). | 1 |
| Media | Podría ocurrir, pero no es lo más esperado (10% - 50%). | 2 |
| Alta  | Es muy probable que ocurra (Más del 50%). | 3 |

### B. Escala de Impacto (I)

| Nivel | Descripción de la Consecuencia | Valor |
|-------|-------------------------------|-------|
| Bajo  | Afecta mínimamente el cronograma o el presupuesto. No afecta la funcionalidad central. | 1 |
| Medio | Retraso significativo (Semanas) o sobrecoste moderado. Afecta funcionalidad no crítica. | 2 |
| Alto  | Detiene el proyecto o exige cambios fundamentales en el alcance. Pérdida crítica de datos o funcionalidad. | 3 |

### C. Nivel de Riesgo (NR)

**NR = P × I**

| Resultado | Nivel de Riesgo | Acción Requerida |
|-----------|-----------------|------------------|
| 1 - 2 | Bajo | Monitorear y gestionar de forma rutinaria. |
| 3 - 4 | Medio | Asignar un responsable y definir un plan de mitigación. |
| 6 - 9 | Alto | Asignar recursos inmediatos, monitoreo semanal y definir un plan de contingencia. |

---


![image](https://github.com/user-attachments/assets/66853667-a848-4d13-a5a2-509aaae13815)
--
## 2. Matriz Detallada de Riesgos del Proyecto

| ID   | Riesgo Identificado | Causa/Fuente Potencial | P | I | NR (P x I) | Estrategia de Respuesta | Plan de Mitigación/Acción | Responsable | Estado |
|------|------------------------|-----------------------------|---|---|-------------|----------------------------|-----------------------------|----------------------|---------|
| R01  | Retraso de la migración de datos. | Falta de limpieza de datos históricos o incompatibilidad de formatos. | 3 | 3 | 9 (Alto) | Mitigar | Realizar al menos dos simulaciones completas de migración antes del Go-Live. | Líder de IT | Abierto |
| R02  | Resistencia organización al cambio | Miedo a perder control, desconocimiento del nuevo sistema | 2 | 2 | 4 (Medio) | Mitigar | Capacitar a usuarios clave con ejemplos reales y soporte inicial 24/7. | RR.HH./GP | Abierto |
| R03  | Falla de la integración con el sistema financiero (ERP). | Cambios no documentados en la API del sistema financiero. | 2 | 3 | 6 (Alto) | Mitigar | Realizar pruebas de carga y estrés en el entorno de pruebas. | Desarrollador | Abierto |
| R04  | Falta de disponibilidad de usuarios clave para capacitación. | Alta carga de trabajo en el cierre de mes o temporada alta. | 3 | 1 | 3 (Medio) | Aceptar | Capacitaciones flexibles y calendarizadas fuera de picos | Capacitación | Abierto |
| R05  | Fallo del proveedor en la entrega de módulos a tiempo. | Problemas internos de personal del proveedor o sobrecarga de proyectos. | 1 | 3 | 3 (Medio) | Transferir | Incluir cláusulas de penalización por retrasos en el contrato de servicio. | Gerencia | Abierto |
| R06  | Hardware insuficiente para el nuevo sistema | Subestimación técnica en la planeación | 3 | 2 | 6 (Alto) | Mitigar | Auditoría de infraestructura y dimensionamiento | IT | Abierto |
| R07  | Errores recurrentes/problemas en soporte técnico post-implantación | Falta de documentación clara y capacitación insuficiente | 3 | 2 | 6 (Alto) | Mitigar | Manuales claros, capacitaciones recurrentes | IT/Soporte | Abierto |
| R08  | Vulnerabilidades de seguridad y protección de datos | Deficiencia en validaciones, ausencia de pruebas de vulnerabilidad | 2 | 3 | 6 (Alto) | Mitigar | Pruebas de pentesting y fortalecimiento de controles | Seguridad/IT | Abierto |
| R09  | Falta de adopción por usuarios finales | Baja motivación, percepción negativa, falta de involucramiento | 2 | 2 | 4 (Medio) | Mitigar | Comunicación interna, feedback, talleres prácticos | RRHH/GP, Líderes | Abierto |
| R10  | Pérdida/mal uso de datos durante operación inicial | Errores humanos, falta de controles, capacitación insuficiente | 2 | 3 | 6 (Alto) | Mitigar | Revisiones por doble control, proceso de backup | IT/Usuarios | Abierto |
| R11  | Sobre-carga de servidores en hora pico | Subestimación del volumen de usuarios/operaciones | 2 | 2 | 4 (Alto) | Mitigar | Escalabilidad horizontal y simulaciones de carga | IT | Abierto |
| R12  | Cambios regulatorios o legales que impacten funcionalidad | Actualización de normativas, nuevas exigencias legales | 1 | 2 | 2 (Bajo) | Monitorear | Revisión periódica de compliance y adaptaciones | Legal/Compliance | Abierto |
| R13  | Incumplimiento en requisitos clave de usuario/UAT | Falta de definición clara o cambios durante el proyecto | 2 | 2 | 4 (Medio) | Mitigar | Priorización, validaciones parciales y requerimientos | Product Owner | Abierto |
| R14  | Fuga de perfiles críticos | Rotación de personal o renuncias imprevistas | 2 | 2 | 4 (Medio) | Mitigar | Plan de sucesión y documentación robusta | Gerencia/RRHH | Abierto |
| R15  | Errores de comunicación inter-áreas durante el proyecto | Falta de reuniones, mensajes confusos, cambios informales | 2 | 2 | 4 (Medio) | Mitigar | Comité semanal de seguimiento y herramientas colaborativas | Gerente proyecto | Abierto |
| R16  | Retraso en la entrega del desarrollo front-end | Subestimación del tiempo requerido para diseño responsivo y pruebas UX. | 3 | 3 | 9 (Alto) | Mitigar | Planificar entregas parciales semanales y revisión de avances con QA. | Líder de desarrollo | Abierto |
| R17  | Fallos en la integración con pasarela de pago | Cambios en las API o documentación incompleta del proveedor. | 3 | 3 | 9 (Alto) | Mitigar | Realizar pruebas de integración tempranas en entorno sandbox y validar con PayU. | Desarrollador Backend | Abierto |
| R18  | Pérdida o filtración de datos de usuarios | Fallas en la configuración de seguridad o ausencia de cifrado. | 2 | 3 | 6 (Alto) | Mitigar | Implementar HTTPS, cifrado AES y auditorías de seguridad. | Equipo de Seguridad | Abierto |
| R19  | Inestabilidad del servidor en producción | Carga alta o configuración inadecuada del hosting. | 2 | 3 | 6 (Alto) | Mitigar | Realizar pruebas de carga, implementar escalabilidad automática y backups. | Infraestructura | Abierto |
| R20  | Errores en la facturación electrónica DIAN | Fallas en la integración con API o validaciones incorrectas de datos fiscales. | 2 | 3 | 6 (Alto) | Mitigar | Probar en ambiente de certificación DIAN antes del Go-Live. | Contabilidad / TI | Abierto |

---

## 3. Registro de Incidencias/Planes de Contingencia

Esta sección se utiliza para registrar los riesgos que se materializaron o para detallar la respuesta a los riesgos de Alto nivel.

| ID Riesgo | Incidencia Materializada (Fecha) | Plan de Contingencia (Acción detallada) | Costo/Impacto Real | Fecha de Resolución |
|-----------|----------------------|----------------------------------------------------------------------|-----------------------------|-------------------|
| R01 | 10/09/2025 | Durante la primera migración de datos se detectaron errores en los formatos de carga y duplicados en registros históricos. Se ejecutó una limpieza automatizada y se repitió la migración completa con control de calidad adicional. | Retraso de 2 días en la línea base del proyecto. | 13/09/2025 |
| R03 | 22/09/2025 | La API del sistema financiero cambió los endpoints sin previo aviso, causando fallos en la integración. Se actualizó la documentación, se ajustó el código y se implementó una capa de compatibilidad temporal. | Reproceso técnico de 2 días, sin impacto económico directo. | 24/09/2025 |
| R06 | 15/10/2025 | Durante las pruebas de implementación se evidenció que el hardware del servidor no soportaba la carga esperada del nuevo sistema. Se realizó una auditoría de infraestructura, se dimensionaron los recursos necesarios (CPU, memoria, almacenamiento) y se gestionó la ampliación del servidor con el proveedor de hosting. | Incremento de costos en infraestructura del 12% y retraso de 1 día en la instalación del entorno productivo. | 16/10/2025 |
| R07 | 20/10/2025 | Después del despliegue inicial se presentaron errores recurrentes en la atención de incidencias por parte del equipo de soporte, debido a la falta de documentación estandarizada. Se elaboraron manuales técnicos y operativos detallados, se realizó una capacitación adicional al personal de soporte, y se implementó un sistema de seguimiento de tickets con niveles de prioridad para mejorar la atención. | Aumento temporal de la carga de trabajo del equipo técnico y extensión de soporte 24/7 durante una semana (sin impacto financiero significativo). | 25/10/2025 |
| R08 | 05/10/2025 | En pruebas de seguridad se detectó una vulnerabilidad XSS en el módulo de autenticación. Se aplicaron parches, validaciones de entrada y se fortalecieron las políticas de seguridad. | Costo bajo (1 jornada de desarrollo y validación). | 07/10/2025 |
| R09 | 10/10/2025 | Se evidenció baja participación en los talleres de adopción del sistema. Se reforzó la comunicación interna, se incluyeron incentivos y se organizaron sesiones de seguimiento individual. | Impacto en la curva de aprendizaje, mitigado con capacitaciones adicionales. | 18/10/2025 |
| R10 | 18/10/2025 | Durante la primera semana de operación se identificó pérdida de algunos registros de transacciones debido a errores humanos al cargar datos manualmente. Se aplicó el proceso de backup programado, se restauraron los datos afectados y se implementó un doble control de validación antes de cualquier carga manual. Además, se reforzó la capacitación a los usuarios sobre buenas prácticas de manejo de información. | Recuperación parcial de datos y retraso menor en el procesamiento diario (sin pérdida económica significativa). | 19/10/2025 |
| R11 | 21/10/2025 | Durante pruebas de rendimiento en producción se detectó sobrecarga del servidor al alcanzar el pico de usuarios concurrentes. Se procedió a habilitar escalabilidad horizontal, optimizar consultas a la base de datos y configurar un balanceador de carga. | Incremento del 6% en costos de infraestructura cloud. | 22/10/2025 |
| R16 | 01/10/2025 | El equipo de desarrollo front-end presentó retrasos por ajustes de UX y compatibilidad móvil. Se redistribuyeron tareas y se amplió el equipo temporalmente. | Incremento del 5% en costos de personal. | 08/10/2025 |
| R17 | 12/10/2025 | Fallos en pruebas con la pasarela PayU por cambios en los tokens de autenticación. Se gestionó soporte con el proveedor y se aplicó reconfiguración de ambiente sandbox. | Sin impacto económico, retraso de 2 días. | 14/10/2025 |
| R18 | —-- | No se ha materializado. Se mantiene monitoreo continuo y auditorías de seguridad mensuales. | —--- | —-- |
| R19 | 15/10/2025 | Se presentó inestabilidad del servidor durante pruebas de carga. Se aumentó la capacidad de CPU y memoria, y se configuró autoescalado. | Costo adicional del 8% en infraestructura cloud. | 16/10/2025 |
| R20 | 17/10/2025 | Error de validación en el envío de facturas electrónicas a la DIAN. Se corrigió el mapeo de campos XML y se repitió el envío. | Sin impacto financiero, pero generó retraso de 1 día. | 18/10/2025 |


## Conclusiones

Como conclusión general, se puede destacar que la elaboración y seguimiento de la matriz de riesgos ha permitido identificar, clasificar y priorizar los principales desafíos que enfrentará el proyecto de implantación del nuevo software en Innovatech Technology. El análisis sistemático facilita la toma de decisiones proactiva y la asignación de recursos, garantizando que los riesgos críticos cuenten con planes inmediatos de contingencia y mitigación. Todo esto contribuye a incrementar la probabilidad de éxito del proyecto, optimizando el uso de recursos y asegurando la continuidad operativa ante posibles incidencias futuras.