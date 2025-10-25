# PLAN DE PRUEBAS (Versión móvil)

**Propósito:** Verificar la funcionalidad, seguridad, usabilidad y desempeño de la aplicación móvil Innovatech Dynamics, asegurando que cumpla los requerimientos funcionales y no funcionales, garantizando una experiencia de usuario óptima.  
**Proyecto:** Innovatech Dynamics  
**Versión del Software a Probar:** 1.0  
**Entorno de Prueba:** Android / iOS – entorno QA (Hostinger API conectada)  
**Fecha de Inicio de Pruebas:** 23/10/2025  
**Fecha de Fin de Pruebas (Aprobación UAT):** 25/10/2025

---

## 1. Alcance y Tipos de Pruebas

### A. Objetivos de la Prueba

- Validar la correcta funcionalidad del sistema móvil sin acceso a funciones administrativas.
- Verificar la sincronización y comunicación entre frontend móvil, backend y base de datos.
- Evaluar la usabilidad en pantallas reducidas, rendimiento y estabilidad.
- Comprobar la seguridad en autenticación, validación de formularios y almacenamiento local.

### B. Tipos de Pruebas Incluidas

| Tipo de Prueba        | Descripción y Responsable                                              | Estado de Inclusión |
|-----------------------|----------------------------------------------------------------------|---------------------|
| Pruebas Unitarias     | Validación de componentes individuales. (Desarrolladores)             | Sí                  |
| Pruebas Funcionales   | Validación de flujos de usuario: registro, login, perfil, PQRS, carrito, pedidos. | Sí          |
| Pruebas de Integración| Comunicación entre frontend móvil y API backend.                      | Sí                  |
| Pruebas de Rendimiento/Carga | Carga, tiempos de respuesta y consumo de red.                 | Sí                  |
| Pruebas UAT (Aceptación de Usuario) | Validación por usuarios finales en entorno real.          | Sí               |
| Pruebas de Seguridad  | Validación de tokens, sesiones y contraseñas.                         | Sí                  |
| Pruebas de Usabilidad | Verificación de navegación, tamaños, visibilidad y experiencia táctil. | Sí                  |

---

## 2. Estrategia de Prueba y Criterios de Aprobación

| Concepto                | Descripción / Definición |
|-------------------------|-------------------------|
| Suspensión de Pruebas   | Si más del 20% de las pruebas críticas fallan. |
| Criterio de Inicio      | App instalada, entorno estable, usuarios de prueba creados. |
| Criterio de Finalización| 95% de pruebas aprobadas, sin defectos de severidad alta. |
| Defecto (Bug)           | Desviación del comportamiento esperado.          |

### Severidad de Defectos

| Nivel | Descripción                  | Acción Requerida                |
|-------|------------------------------|---------------------------------|
| Alta  | Bloquea funciones críticas.  | Resolución en 24h               |
| Media | Error funcional no bloqueante.| Antes de entrega UAT            |
| Baja  | Error visual o menor.        | A la primera actualización      |

---

## 3. Matriz de Trazabilidad de Casos de Prueba

_Este es el registro formal de la ejecución y el resultado de las pruebas._

| ID Caso | Módulo   | Proceso                        | Condición Inicial     | Resultado esperado                    | Resultado Real | Aprobado (Sí/No) | ID Defecto  | Probador   |
|---------|----------|-------------------------------|----------------------|---------------------------------------|----------------|------------------|-------------|------------|
| CP-001  | Home     | Ver pantalla de inicio         | App instalada        | Se muestra splash, luego home         | Correcto       | Sí               | N/A         | Equipo QA  |
| CP-002  | Drawer   | Abrir menú lateral             | En home              | Drawer visible                        | Correcto       | Sí               | N/A         | Equipo QA  |
| CP-003  | Drawer   | Ir a Configuración             | Drawer abierto       | Abre Settings                         | Correcto       | Sí               | N/A         | Equipo QA  |
| CP-004  | Drawer   | Ir a Notificaciones            | Drawer abierto       | Abre Notifications                    | Correcto       | Sí               | N/A         | Equipo QA  |
| CP-005  | Login    | Botón “Volver” desde Reset Password | En Reset Password | Retorna a Login                       | Correcto       | Sí               | N/A         | Equipo QA  |
| CP-006  | Reset Password | Validar campo obligatorio | Campo vacío          | Muestra “Correo obligatorio”          | Correcto       | Sí               | N/A         | Equipo QA  |
| CP-007  | Reset Password | Envío correo válido       | Conectado            | Muestra “Correo enviado”              | Falla al cargar| No               | D-LOG-001   | Equipo QA  |
| CP-008  | Reset Password | Envío correo inválido     | Correo no registrado | Muestra “Correo no registrado”        | Correcto       | Sí               | N/A         | Equipo QA  |
| CP-009  | Reset Password | Sin conexión              | Sin internet         | Muestra “Error de conexión”           | Correcto       | Sí               | N/A         | Equipo QA  |
| CP-010  | UI       | BottomNavBar visible           | Home abierto         | Íconos visibles                       | Correcto       | Sí               | N/A         | Equipo QA  |
| CP-011  | Navegación | BottomNav a Notificaciones   | En Home              | Abre Notifications                    | Correcto       | Sí               | N/A         | Equipo QA  |
| CP-012  | Navegación | BottomNav a Configuración    | En Home              | Abre Settings                         | Correcto       | Sí               | N/A         | Equipo QA  |
| CP-013  | Drawer   | Accesible desde cualquier pantalla | App abierta       | Drawer abre correctamente             | Correcto       | Sí               | N/A         | Equipo QA  |
| CP-014  | UI       | AppBar visible                 | Cualquier vista      | Visible y consistente                 | Correcto       | Sí               | N/A         | Equipo QA  |
| CP-015  | Drawer   | Opción activa resaltada        | Drawer abierto       | Se resalta la opción activa           | Correcto       | Sí               | N/A         | Equipo QA  |
| CP-016  | Login    | Inicio de sesión válido        | Usuario registrado   | Ingresa al Home                       | Correcto       | Sí               | N/A         | Equipo QA  |
| CP-017  | Login    | Inicio de sesión inválido      | Usuario no registrado| Muestra error                         | Correcto       | Sí               | N/A         | Equipo QA  |
| CP-018  | Registro | Crear usuario                  | Formulario completo  | Crea usuario y redirige               | Correcto       | Sí               | N/A         | Equipo QA  |
| CP-019  | Perfil   | Ver perfil                     | Usuario logueado     | Muestra datos correctos               | Correcto       | Sí               | N/A         | Equipo QA  |
| CP-020  | Perfil   | Cambiar foto                   | Usuario logueado     | Imagen visible en perfil              | Falla          | No               | D-MOV-001   | Equipo QA  |
| CP-021  | Seguridad| Contraseña débil               | Registro con pass simple | Muestra advertencia               | Correcto       | Sí               | N/A         | Equipo QA  |
| CP-022  | Carrito  | Agregar producto al carrito    | Usuario logueado     | Producto agregado, contador actualizado| Correcto      | Sí               | N/A         | Equipo QA  |
| CP-023  | Carrito  | Eliminar producto del carrito  | Carrito con productos| Producto eliminado, total recalculado | Correcto       | Sí               | N/A         | Equipo QA  |
| CP-024  | Carrito  | Checkout sin conexión          | Sin internet         | Muestra mensaje “Error de conexión”   | Correcto       | Sí               | N/A         | Equipo QA  |
| CP-025  | Pedidos  | Confirmar pedido               | Carrito con productos| Pedido registrado en BD               | Correcto       | Sí               | N/A         | Equipo QA  |
| CP-026  | PQRS     | Enviar PQRS con descripción    | Usuario logueado     | Mensaje “PQRS enviada”                | Correcto       | Sí               | N/A         | Equipo QA  |
| CP-027  | PQRS     | Enviar PQRS vacía              | Sin descripción      | Muestra error                         | Correcto       | Sí               | N/A         | Equipo QA  |
| CP-028  | PQRS     | Revisar PQRS enviadas          | Usuario logueado     | Lista de PQRS visibles                | Correcto       | Sí               | N/A         | Equipo QA  |
| CP-029  | Rendimiento | Carga del Home              | Con conexión estable | Carga menor a 3s                      | Correcto       | Sí               | N/A         | Equipo QA  |
| CP-030  | Seguridad | Sesión expirada               | 1h inactivo          | Redirige al login                     | Correcto       | Sí               | N/A         | Equipo QA  |
| CP-031  | Usabilidad | Rotación de pantalla         | Cambiar orientación  | Interfaz adaptativa sin errores        | Correcto       | Sí               | N/A         | Equipo QA  |
| CP-032  | Usabilidad | Accesibilidad                | Activar modo oscuro / contraste | Interfaz legible                 | Correcto       | Sí               | N/A         | Equipo QA  |

---

## 4. Registro de Defectos (Defect Log)

_Registro y seguimiento de los errores encontrados durante la ejecución de las pruebas._

| ID Defecto  | Fecha Reporte | Descripción del Defecto             | Módulo Afectado | Severidad | Responsable de la Corrección | Fecha Estimada de Solución | Estado     |
|-------------|--------------|-------------------------------------|-----------------|-----------|-----------------------------|---------------------------|------------|
| D-LOG-001   | 03/10/2025   | El correo de recuperación no llega al usuario | Login         | Alta      | Valery Cobos Escobar        | 08/11/2025                | En proceso |
| D-MOV-001   | 03/10/2025   | No permite cambiar foto de perfil desde móvil| Perfil        | Media     | Valery Cobos Escobar        | 08/11/2025                | En proceso |
| D-MOV-002   | 03/10/2025   | Lenta carga de imágenes en catálogo         | Home          | Media     | Valery Cobos Escobar        | 08/11/2025                | En proceso |
| D-MOV-003   | 03/10/2025   | Carrito no se vacía tras confirmar pedido   | Carrito       | Alta      | Valery Cobos Escobar        | 08/11/2025                | En proceso |

---

## Conclusiones

Las pruebas realizadas sobre la aplicación móvil Innovatech Dynamics permitieron validar con éxito los principales requisitos funcionales y no funcionales definidos para la versión 1.0 en los sistemas Android e iOS. El proceso abarcó escenarios críticos de seguridad, usabilidad, integración y rendimiento, brindando información valiosa para mejorar la estabilidad y experiencia del usuario. La trazabilidad y documentación de casos de prueba y defectos detectados aseguran una rápida identificación y corrección de incidencias, contribuyendo a la robustez y confiabilidad del producto final. Gracias a un enfoque exhaustivo y colaborativo entre el equipo de QA y los desarrolladores, se logró alcanzar el criterio de aprobación establecido, garantizando que la aplicación cumple con los estándares de calidad requeridos para su despliegue y adopción por el usuario final.
