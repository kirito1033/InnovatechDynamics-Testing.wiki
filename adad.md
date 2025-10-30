# Documento de Arquitectura del Sistema (DAS)

**Título del Proyecto:** Plataforma en línea para ventas y gestión de inventario - Inovatech Dynamics

**Versión:** 1.0

**Fecha:** 28 de Octubre de 2025

**Elaborado por:** Equipo de Desarrollo Inovatech Dynamics

---

## 0. Historial de Versiones

| **Versión** | **Fecha** | **Autor** | **Descripción del Cambio** |
|-------------|-----------|-----------|----------------------------|
| 1.0 | 28/10/2025 | Cristian Sebastián Osorio Rincón | Creación del documento |

---

## Tabla de Contenido

1. Introducción
2. Problema
3. Solución Propuesta
4. Objetivos
   - 4.1. Objetivo general
   - 4.2. Objetivos específicos
5. Propuesta Arquitectónica
   - 5.1. Definición y Estilo de la Arquitectura
   - 5.2. Perspectiva Lógica (Vista de Casos de Uso)
   - 5.3. Perspectiva del Desarrollo (Despliegue e Implementación)
   - 5.4. Requisitos de Calidad
   - 5.5. Vista de Integración con APIs Externas
6. Definiciones Técnicas
   - 6.1. Lenguajes de Programación y Frameworks
   - 6.2. Lenguaje de Programación de Base de Datos
   - 6.3. Extensiones y Librerías Requeridas
   - 6.4. Integraciones Externas
7. Requisitos de Hardware y Despliegue
8. Consideraciones
9. Anexos
   - 9.1. Glosario de Términos
   - 9.2. Referencias

---

## 1. Introducción

Innovatech Dynamics es una empresa dedicada a la comercialización de productos tecnológicos que requiere modernizar sus procesos operativos. Actualmente, la gestión de inventarios, ventas, clientes y proveedores se realiza de manera manual o con herramientas ofimáticas básicas, lo que genera inconsistencias en la información, errores humanos y dificultades para escalar el negocio.

El presente documento describe la arquitectura del sistema de información que se desarrollará para Innovatech Dynamics, diseñado para satisfacer las necesidades operativas de la empresa mediante una solución integral que incluye:

- **Aplicación Web:** Construida con CodeIgniter 4 (MVC)
- **Aplicación Móvil:** Desarrollada en Flutter(dart)
- **API Backend:** Implementada en Node.js para servicios RESTful

El sistema permitirá la gestión completa de usuarios, clientes, proveedores, inventarios, pedidos, ventas, distribuciones y PQRS, proporcionando información en tiempo real y mejorando significativamente la eficiencia operativa de la compañía.

---

## 2. Problema

Innovatech Dynamics, comercializadora de productos tecnológicos fundada en 2023, ha enfrentado desde sus inicios dificultades críticas en el seguimiento y control de sus operaciones. La ausencia de un sistema de información integrado ha generado errores recurrentes en la gestión de inventarios, pérdidas de productos y deficiencias en los procesos de ventas que impactan directamente su rentabilidad.

Esta problemática se manifiesta en múltiples frentes operativos. La falta de visibilidad del inventario en tiempo real ocasiona desabastecimientos de productos con alta rotación y acumulación de mercancía obsoleta. Los procesos manuales de registro y facturación generan inconsistencias en los datos, retrasos en la atención al cliente y errores en la emisión de facturas electrónicas. La dispersión de información en documentos físicos y hojas de cálculo desconectadas dificulta el acceso a datos confiables para la toma de decisiones estratégicas.

El impacto financiero es significativo. Las pérdidas por descontrol de inventario, los costos operativos elevados derivados de procesos ineficientes y la necesidad de asignar recursos adicionales para resolver problemas operativos erosionan continuamente los márgenes de ganancia. Esta situación ha generado un ambiente laboral tenso donde los empleados experimentan frustración ante la carga administrativa excesiva, la incertidumbre operativa y la imposibilidad de brindar un servicio ágil a los clientes.

De no implementarse una solución tecnológica integral de forma inmediata, Innovatech Dynamics enfrenta riesgos críticos para su sostenibilidad. El deterioro progresivo del servicio al cliente podría ocasionar pérdida de confianza en el mercado y migración hacia competidores que ofrezcan experiencias de compra más ágiles y confiables. Las dificultades para cumplir obligaciones fiscales y mantener información financiera precisa podrían derivar en sanciones legales. La imposibilidad de escalar operaciones sin sistemas adecuados limitaría el crecimiento empresarial y comprometería la viabilidad a largo plazo del negocio.

---

## 3. Solución Propuesta

Se propone el desarrollo e implementación de un **sistema de información integral multiplataforma** que modernizará los procesos operativos de Innovatech Dynamics mediante tres componentes tecnológicos principales:

### 3.1. Aplicación Web (MVC - CodeIgniter 4)

La aplicación web constituye la plataforma administrativa central de Innovatech, accesible desde cualquier navegador y desarrollada bajo arquitectura MVC con CodeIgniter 4. Este componente permite la gestión completa de usuarios, roles y permisos, garantizando control granular sobre el acceso a funcionalidades del sistema. La administración de inventarios incorpora indicadores de stock en tiempo real que facilitan la identificación de niveles críticos y la planificación de reposiciones.

El módulo de control centraliza la información de clientes, proveedores y productos, eliminando la duplicidad de datos y proporcionando una fuente única de verdad. La generación de reportes y análisis de ventas ofrece visualizaciones interactivas que soportan la toma de decisiones estratégicas basada en datos. La gestión integral de pedidos, distribuciones y PQRS permite el seguimiento completo del ciclo operativo y la atención oportuna a solicitudes de clientes.

### 3.2. Aplicación Móvil (Flutter)

La aplicación móvil, desarrollada en Flutter para dispositivos Android, está diseñada específicamente para clientes de Innovatech, proporcionando acceso directo y conveniente a los servicios de la empresa desde cualquier ubicación. Este componente permite a los clientes consultar el catálogo completo de productos tecnológicos con información actualizada de precios, especificaciones y disponibilidad en tiempo real.

El módulo de compras facilita la generación de pedidos de forma ágil e intuitiva. Los clientes pueden agregar productos al carrito, revisar sus órdenes, confirmar compras y realizar seguimiento del estado de sus pedidos desde la solicitud hasta la entrega. El historial de compras proporciona visibilidad completa de transacciones previas, facilitando la recompra de productos frecuentes y el acceso a facturas electrónicas.

La gestión de PQRS integrada en la aplicación permite a los clientes presentar peticiones, quejas, reclamos o sugerencias directamente desde sus dispositivos móviles, como tambien pueden realizar seguimiento del estado de sus solicitudes. 

### 3.3. API Backend (Node.js)

El servicio backend, desarrollado en Node.js, constituye el núcleo de comunicación del sistema mediante una arquitectura RESTful que garantiza interoperabilidad entre todos los componentes. Esta API proporciona endpoints seguros para gestionar operaciones de inventarios, pedidos, usuarios, productos y PQRS, implementando autenticación y autorización mediante tokens JWT que aseguran que solo usuarios autorizados accedan a funcionalidades específicas según sus roles y permisos.

La arquitectura desacoplada centraliza la lógica de negocio, permitiendo que tanto la aplicación web como la móvil consuman los mismos servicios de manera consistente. Esta modularidad facilita el mantenimiento, las actualizaciones y la escalabilidad horizontal del sistema conforme crezcan las necesidades operativas de Innovatech. La comunicación mediante HTTPS garantiza la seguridad en la transmisión de datos sensibles entre clientes y servidor.

### 3.4. Integraciones Externas

El sistema incorpora integraciones estratégicas con servicios externos que optimizan procesos críticos del negocio y garantizan el cumplimiento de obligaciones legales y comerciales. La API de Factus Colombia proporciona capacidades completas de facturación electrónica, generando automáticamente facturas conforme a las normativas de la DIAN, emitiendo notas crédito y débito para ajustes contables, y gestionando rangos de numeración autorizados. Esta integración permite la validación inmediata de documentos tributarios y su descarga en formatos PDF, asegurando trazabilidad completa y cumplimiento normativo en todas las transacciones comerciales.

La integración con la pasarela de pagos PayU amplía significativamente las opciones de pago disponibles para los clientes de Innovatech. El sistema procesa de forma segura transacciones con tarjetas de crédito y débito mediante tokenización de datos sensibles, protegiendo la información financiera de los usuarios. Los clientes pueden además realizar pagos en efectivo a través de convenios con puntos autorizados o utilizar transferencias bancarias en línea mediante PSE. La plataforma gestiona el ciclo completo de transacciones incluyendo confirmaciones, reembolsos y conciliaciones, proporcionando visibilidad en tiempo real del estado de los pagos y facilitando la gestión financiera del negocio.

### 3.5. Beneficios Generales del Sistema

La implementación del sistema integrado transforma la operación de Innovatech Dynamics mediante la automatización de tareas repetitivas que anteriormente consumían recursos significativos, reduciendo drásticamente los tiempos de respuesta en procesos administrativos y operativos. La optimización del flujo de trabajo elimina cuellos de botella y permite que los empleados se enfoquen en actividades de mayor valor agregado como la atención personalizada a clientes y el desarrollo de estrategias comerciales.

La gestión sistematizada centraliza toda la información empresarial en una fuente única y consistente, eliminando la dispersión de datos en múltiples archivos y documentos físicos. La trazabilidad completa de operaciones proporciona visibilidad del ciclo de vida de cada transacción, desde la solicitud inicial hasta la entrega final, facilitando auditorías y el análisis de procesos.

---

## 4. Objetivos

### 4.1. Objetivo General

Diseñar, desarrollar e implementar un sistema de información web y movil, mediante la definición de necesidades de la compañía Innovatech,  para la mejora operativa en la gestión de inventarios y procesos de venta, proporcionando informes detallados en tiempo real, disminuyendo los posibles errores humanos en la gestión de la información.

### 4.2. Objetivos Específicos

1. **Desarrollar una aplicación web administrativa** utilizando el patrón MVC con CodeIgniter 4 que permita la gestión completa de usuarios, roles, clientes, proveedores, inventarios, pedidos, ventas y PQRS desde cualquier navegador web.

2. **Implementar una API RESTful con Node.js** que centralice la lógica de negocio, proporcione endpoints seguros para todas las operaciones del sistema y facilite la comunicación entre la aplicación móvil y la base de datos.

3. **Crear una aplicación móvil para Android con Flutter** que permita a los clientes consultar productos, realizar compras, consultar historial de pedidos y gestionar PQRS desde sus dispositivos móviles.

4. **Integrar el sistema con la API de Factus Colombia** para la generación automática de facturas electrónicas, notas crédito y documentos soporte, cumpliendo con la normativa de la DIAN.

5. **Integrar la pasarela de pagos PayU** para procesar transacciones seguras con tarjetas de crédito/débito, pagos en efectivo y transferencias bancarias.

6. **Diseñar e implementar una base de datos MySQL optimizada** que almacene de forma segura y eficiente toda la información del sistema, garantizando integridad referencial y normalización.

7. **Implementar los siguientes módulos funcionales:**
   - Módulo de Gestión de Usuarios
   - Módulo de Gestión de Roles y Permisos
   - Módulo de Gestión de usuarios
   - Módulo de Gestión de Proveedores
   - Módulo de Gestión de Inventarios
   - Módulo de Gestión de Pedidos
   - Módulo de Gestión de Ventas
   - Módulo de Gestión de Distribuciones
   - Módulo de Gestión de PQRS

8. **Desarrollar un sistema de reportes y análisis** que genere informes detallados de inventario, ventas, productos más vendidos y métricas de negocio.

9. **Implementar mecanismos de seguridad robustos** incluyendo autenticación mediante JWT, cifrado de contraseñas, validación de datos y protección contra vulnerabilidades comunes (SQL Injection, XSS, CSRF).

10. **Elaborar documentación técnica completa** que incluya diagramas de arquitectura, casos de uso, diagrama relacional, manual de usuario y guías de mantenimiento del sistema.

11. **Realizar capacitaciones al personal** sobre el uso del sistema web y móvil, garantizando una adopción efectiva de la herramienta.

---

## 5. Propuesta Arquitectónica

Esta sección sustenta la solución propuesta desde la perspectiva técnica de arquitectura, sirviendo como referencia para el diseño, análisis e implementación del sistema.

### 5.1. Definición y Estilo de la Arquitectura

#### Estilo Arquitectónico Principal

El sistema implementa una **arquitectura híbrida** que combina los siguientes patrones:

**Arquitectura en Capas (Layered Architecture):**
- Separación clara de responsabilidades
- Capa de Presentación (Aplicación Web MVC con CodeIgniter 4 y Aplicación Móvil con Flutter)
- Capa de Lógica de Negocio (API Backend Node.js y Controladores MVC)
- Capa de Datos (Base de Datos MySQL)
<img width="1000" height="500" alt="Diagrama sin título drawio (5)" src="https://github.com/user-attachments/assets/f674a2e6-6d02-43ff-a380-fcb274e02d34" />

**Arquitectura Orientada a Servicios (SOA):**
- Aplicación Web MVC (CodeIgniter 4): Se conecta directamente con los servicios externos de Factus y PayU para gestionar facturación electrónica y procesar pagos desde la interfaz administrativa web.​
- API RESTful Backend (Node.js): Sirve como punto de comunicación para la aplicación móvil y también integra los servicios de Factus y PayU, permitiendo que los clientes móviles realicen compras y reciban facturas electrónicas.​

**Servicios Externos:**
- API Factus: Integrada con ambos componentes (Web MVC y API Backend) para generar facturas electrónicas conforme a normativas DIAN.​
- API PayU: Integrada con ambos componentes para procesar transacciones de pago de forma segura.​
- Base de Datos MySQL: Accedida tanto por la aplicación web MVC como por la API Backend para persistencia de datos.

<img width="1000" height="700" alt="Diagrama sin título drawio (6)" src="https://github.com/user-attachments/assets/be1228ec-6258-4f36-946f-b23d40c6d948" />

**Arquitectura Cliente-Servidor:**
- Clientes: Aplicación móvil desarrollada en Flutter (Android) que permite a los usuarios interactuar con el sistema mediante peticiones REST seguras y una interfaz ágil.
- Servidor: API Backend en Node.js + Express que gestiona la lógica de negocio, la autenticación y la comunicación con servicios externos.
- Base de Datos: MySQL centralizada, utilizada para almacenar y mantener la integridad de la información del sistema de forma segura y unificada.

<img width="891" height="886" alt="Diagrama sin título drawio (7)" src="https://github.com/user-attachments/assets/76c0e71a-3ba4-45d9-b4a0-0c4f8357dc7d" />


**Patrón MVC (Model-View-Controller):**

- **Usuario a Vista:** El usuario interacciona con la interfaz mediante clicks, formularios o acciones en la aplicación web desarrollada con Codeigniter 4.​​

- **Vista a Controlador:** La vista envía la solicitud al controlador de CodeIgniter 4, que actúa como intermediario entre la vista y el modelo.​

- **Controlador a Modelo:** El controlador procesa la solicitud y determina qué operación de datos necesita ejecutar, invocando los métodos apropiados del modelo.​

- **Modelo a Base de Datos:** El modelo ejecuta consultas SQL para interactuar con la base de datos MySQL, ya sea para recuperar, insertar, actualizar o eliminar información.​

- **Base de Datos a Modelo:** La base de datos retorna los resultados de las consultas al modelo.​

- **Modelo a Controlador:** El modelo procesa los datos aplicando las reglas de negocio y retorna los resultados al controlador.​

- **Controlador a Vista:** El controlador prepara los datos recibidos del modelo y los envía a la vista para su presentación.​

- **Vista a Usuario:** La vista renderiza la interfaz actualizada con los datos procesados, mostrando el resultado al usuario en formato HTML.

<img width="901" height="861" alt="Diagrama sin título drawio (8)" src="https://github.com/user-attachments/assets/5e90b661-4449-4e08-a9a5-f33c90e226d9" />

#### Patrones de Diseño Implementados

**1. Modelo-Vista-Controlador (MVC) - Aplicación Web**

La aplicación web implementa el patrón MVC mediante CodeIgniter 4, separando claramente las responsabilidades del sistema. Los **modelos** encapsulan la lógica de negocio y gestionan la interacción con la base de datos MySQL mediante consultas estructuradas y validaciones de datos, además de integrar las APIs de Factus para generación de facturas electrónicas y PayU para procesamiento de pagos desde la interfaz administrativa. Las **vistas** generan la interfaz de usuario con HTML, CSS, JavaScript y Bootstrap, presentando la información de forma clara y responsiva para usuarios administrativos, incluyendo formularios de facturación y módulos de pago integrados. Los **controladores** actúan como intermediarios procesando solicitudes HTTP, invocando métodos de los modelos para obtener o modificar datos, coordinando las llamadas a servicios externos de facturación y pagos, y seleccionando las vistas apropiadas para renderizar las respuestas. Esta arquitectura facilita el mantenimiento del código, permite el desarrollo paralelo de componentes, simplifica la implementación de nuevas funcionalidades sin afectar otros módulos del sistema, y centraliza la integración con servicios externos en la capa de modelos garantizando reutilización y consistencia en todas las operaciones de facturación y pagos.

**2. Arquitectura Cliente-Servidor - Aplicación Móvil Flutter**

La aplicación móvil implementa arquitectura cliente-servidor donde el cliente Flutter gestiona la interfaz de usuario y experiencia del usuario en dispositivos Android, realizando peticiones HTTP/HTTPS a la API RESTful Node.js para operaciones CRUD de productos, pedidos, compras y PQRS, recibiendo respuestas JSON que se procesan y visualizan mediante widgets. El servidor backend procesa todas las solicitudes mediante endpoints RESTful, ejecuta validaciones de negocio, gestiona autenticación JWT y coordina persistencia de datos en MySQL centralizada. Esta arquitectura proporciona escalabilidad permitiendo agregar nuevos clientes sin modificar el servidor, mantenibilidad al centralizar la lógica de negocio en un único punto, flexibilidad para actualizar funcionalidades del servidor de forma independiente, y comunicación segura mediante HTTPS que protege los datos sensibles durante su transmisión entre dispositivos móviles y servidores.


**3. API Gateway Pattern**

La API RESTful Node.js implementa el patrón API Gateway actuando como punto único de entrada para todas las solicitudes de la aplicación móvil, centralizando el control de acceso y la orquestación de servicios. El gateway gestiona la autenticación y autorización mediante tokens JWT, validando credenciales de usuarios y permisos antes de procesar cualquier operación. Enruta las solicitudes entrantes hacia los controladores y servicios apropiados según los endpoints definidos, transformando y adaptando las respuestas para optimizar el consumo desde dispositivos móviles. Integra servicios externos de Factus para facturación electrónica y PayU para procesamiento de pagos, actuando como intermediario que abstrae la complejidad de estas integraciones y proporciona interfaces uniformes al cliente móvil. Este patrón simplifica la arquitectura del cliente al encapsular múltiples servicios backend detrás de una API unificada, facilita la implementación de políticas transversales como logging, monitoreo y manejo de errores en un punto centralizado, y permite escalar servicios internos de forma independiente sin impactar al cliente móvil.

#### Vistas de Alto Nivel

**Arquitectura de 3 Niveles:**

1. **Nivel de Presentación:**
   - Aplicación Web (CodeIgniter 4 con HTML, CSS, JavaScript y Bootstrap)
   - Aplicación Móvil (Flutter Android)
   - Interacción con usuarios finales
   - Validación de entrada de datos
   - Renderizado de interfaces

2. **Nivel de Lógica de Negocio:**
   - Controladores MVC (CodeIgniter 4)
   - API REST (Node.js)
   - Procesamiento de solicitudes
   - Validaciones de negocio
   - Orquestación de servicios
   - Autenticación y autorización
   - Integración con APIs externas:
     - API Factus (Facturación electrónica DIAN)
     - API PayU (Pasarela de pagos)

3. **Nivel de Datos:**
   - Base de datos MySQL
   - Almacenamiento persistente
   - Gestión de transacciones
   - Integridad referencial
   - Respaldos automáticos

**Propósitos de la Arquitectura:**

- **Flexibilidad:** Permite cambios en cualquier capa sin afectar las demás
- **Escalabilidad:** Cada capa puede escalar independientemente según demanda
- **Mantenibilidad:** Separación de responsabilidades facilita mantenimiento
- **Reutilización:** Componentes modulares reutilizables
- **Seguridad:** Múltiples capas de seguridad y validación
- **Rendimiento:** Optimización independiente de cada capa

#### Diagrama de Alto Nivel de la Arquitectura

<img width="1382" height="988" alt="Diagrama sin título drawio (9)" src="https://github.com/user-attachments/assets/76851841-d5b5-43a8-a01f-8df938e7a9f0" />

---

### 5.2. Perspectiva Lógica (Vista de Casos de Uso)

Esta perspectiva describe las funcionalidades principales del sistema desde el punto de vista de los usuarios que interactúan con la plataforma.

#### Actores del Sistema

**1. Administrador**
- **Descripción:** Usuario con privilegios completos sobre el sistema
- **Formación:** Profesional en Ingeniería de Sistemas, Programación o Marketing Digital
- **Responsabilidades:**
  - Control total del sistema y configuraciones generales
  - Gestión de usuarios, roles y permisos
  - Gestión de proveedores
  - Acceso a todos los módulos del sistema
  - Generación de reportes de ventas
  - Configuración de parámetros del sistema
  - Supervisión de operaciones críticas

**2. Auxiliar Administrativo**
- **Descripción:** Usuario encargado de operaciones diarias del negocio
- **Formación:** Técnico o Tecnólogo en áreas comerciales, administrativas o contables
- **Responsabilidades:**
  - Gestión de inventarios (productos, stock)
  - Gestión de pedidos y su procesamiento
  - Gestión de distribuciones y asignación a transportistas
  - Respuesta a PQRS de clientes
  - Creación y edición de usuarios operativos
  - Generación de informes de inventario

**3. Cliente**
- **Descripción:** Usuario final que realiza compras en la plataforma
- **Formación:** No aplica
- **Responsabilidades:**
  - Registro en la plataforma
  - Navegación y búsqueda de productos
  - Gestión de carrito de compras
  - Realización de pedidos
  - Procesamiento de pagos
  - Consulta de estado de pedidos
  - Creación y seguimiento de PQRS
  - Gestión de perfil personal

**4. Transportista**
- **Descripción:** Usuario responsable de entregas físicas
- **Formación:** Habilidades en uso de aplicaciones móviles
- **Responsabilidades:**
  - Consulta de distribuciones asignadas
  - Actualización de estado de entregas
  - Navegación de rutas de entrega
  - Confirmación de entregas exitosas
  - Reporte de incidencias

#### Casos de Uso Principales

**Módulo de Autenticación:**

**CU-000: Ingreso a la Plataforma**
- **Actor:** Todos los usuarios
- **Descripción:** Permite a los usuarios autenticarse en el sistema mediante credenciales
- **Flujo Principal:**
  1. Usuario accede a URL del sistema
  2. Sistema presenta formulario de login
  3. Usuario ingresa usuario/correo y contraseña
  4. Sistema valida credenciales
  5. Sistema genera token JWT
  6. Sistema redirige según rol de usuario

**CU-000.1: Registro de Clientes**
- **Actor:** Cliente
- **Descripción:** Permite el registro de nuevos clientes en la plataforma
- **Flujo Principal:**
  1. Usuario selecciona opción de registro
  2. Sistema presenta formulario de registro
  3. Usuario completa datos personales
  4. Sistema valida información
  5. Sistema crea cuenta de cliente
  6. Sistema envía correo de confirmación

**Módulo de Gestión de Usuarios:**

**CU-001: Gestión de Usuarios**
- **Actores:** Administrador, Auxiliar Administrativo
- **Descripción:** Permite crear, editar, buscar y eliminar usuarios del sistema
- **Funcionalidades:**
  - Crear nuevo usuario con rol asignado
  - Editar información de usuarios existentes
  - Buscar usuarios por ID, nombre o correo
  - Eliminar usuarios del sistema
  - Activar/desactivar usuarios

**Módulo de Gestión de Roles:**

**CU-002: Gestión de Roles**
- **Actor:** Administrador
- **Descripción:** Administración de roles y permisos del sistema
- **Funcionalidades:**
  - Crear roles personalizados
  - Asignar permisos a roles
  - Editar roles existentes
  - Eliminar roles no utilizados

**Módulo de Gestión de Clientes:**

**CU-003: Gestión de Clientes**
- **Actor:** Cliente
- **Descripción:** Permite a los clientes gestionar su perfil
- **Funcionalidades:**
  - Ver información personal
  - Editar datos de perfil
  - Cambiar contraseña
  - Eliminar cuenta

**Módulo de Gestión de Inventarios:**

**CU-004: Gestión de Inventarios**
- **Actores:** Administrador, Auxiliar Administrativo
- **Descripción:** Administración completa del inventario de productos
- **Funcionalidades:**
  - Agregar nuevos productos con imágenes
  - Editar información de productos
  - Buscar productos por ID, nombre o categoría
  - Eliminar productos
  - Actualizar stock
  - Configurar niveles de alerta de inventario
  - Descargar informe de stock con semáforo de niveles (Verde: óptimo, Amarillo: bajo, Rojo: crítico)

**Módulo de Gestión de Proveedores:**

**CU-005: Gestión de Proveedores**
- **Actor:** Administrador
- **Descripción:** Administración de información de proveedores
- **Funcionalidades:**
  - Registrar nuevos proveedores
  - Editar información de proveedores
  - Buscar proveedores
  - Eliminar proveedores
  - Consultar historial de compras

**Módulo de Gestión de Pedidos:**

**CU-006: Gestión de Pedidos**
- **Actores:** Auxiliar Administrativo, Cliente
- **Descripción:** Procesamiento y seguimiento de pedidos
- **Funcionalidades:**
  - Crear pedidos desde carrito de compras (Cliente)
  - Visualizar pedidos pendientes (Auxiliar)
  - Editar estado de pedidos
  - Asignar pedidos a distribuciones
  - Consultar historial de pedidos
  - Generar facturas electrónicas

**Módulo de Gestión de Ventas:**

**CU-007: Gestión de Ventas**
- **Actor:** Administrador
- **Descripción:** Análisis y reporte de ventas
- **Funcionalidades:**
  - Descargar informes de ventas por período
  - Visualizar productos más vendidos
  - Análisis de tendencias de ventas
  - Reportes de facturación

**Módulo de Gestión de Compras:**

**CU-008: Gestión de Compras**
- **Actor:** Cliente
- **Descripción:** Proceso de compra en la plataforma
- **Funcionalidades:**
  - Agregar productos al carrito
  - Editar cantidades en carrito
  - Eliminar productos del carrito
  - Proceder al pago
  - Seleccionar método de pago (tarjeta, efectivo, PSE)
  - Confirmar compra y realizar pago mediante PayU

**Módulo de Gestión de Distribuciones:**

**CU-009: Gestión de Distribuciones**
- **Actores:** Auxiliar Administrativo, Transportista
- **Descripción:** Administración de entregas
- **Funcionalidades:**
  - Crear distribuciones desde pedidos (Auxiliar)
  - Asignar transportista a distribución
  - Actualizar estado de entrega (Transportista)
  - Consultar rutas de entrega
  - Confirmar entrega exitosa
  - Enviar notificaciones automáticas a clientes

**Módulo de Gestión de PQRS:**

**CU-010: Gestión de PQRS**
- **Actores:** Cliente, Auxiliar Administrativo
- **Descripción:** Sistema de atención al cliente
- **Funcionalidades:**
  - Crear nueva PQRS (Cliente)
  - Visualizar PQRS pendientes (Auxiliar)
  - Responder PQRS
  - Cambiar estado de PQRS
  - Consultar historial de PQRS

**Módulo de Gestión de Ofertas:**

**CU-011: Gestión de Ofertas**
- **Actor:** Administrador
- **Descripción:** Creación y administración de ofertas
- **Funcionalidades:**
  - Crear ofertas con descuentos
  - Definir período de vigencia
  - Asignar productos a ofertas
  - Editar ofertas activas
  - Eliminar ofertas

#### Diagrama de Casos de Uso

![caso de uso](https://github.com/user-attachments/assets/cbf62a64-05a2-49dc-9e6d-bedfe0680c76)


---

### 5.3. Perspectiva del Desarrollo (Despliegue e Implementación)

Esta perspectiva describe la organización física de los componentes del sistema y su distribución en la infraestructura.

#### Arquitectura de Despliegue

**Entorno de Producción:**

**Servidor Web / Aplicación:**
- Hospeda la aplicación web MVC (CodeIgniter 4)
- Sirve assets de Flutter Web
- Servidor web Apache o Nginx como proxy inverso
- Certificado SSL/TLS para HTTPS
- Sistema operativo: Ubuntu Server 22.04 LTS o superior
- Configuración de firewall y seguridad

**Servidor API Backend:**
- Aplicación Node.js ejecutándose con PM2
- API RESTful para aplicación móvil
- Autenticación mediante JWT
- CORS configurado para clientes permitidos
- Rate limiting para prevenir abusos
- Logs de auditoría y monitoreo

**Servidor de Base de Datos:**
- MySQL Server 8.0 o superior
- Configuración de usuarios con privilegios mínimos
- Respaldos automatizados diarios
- Réplicas para alta disponibilidad (opcional)
- Monitoreo de rendimiento

**Servicios Externos:**
- **Factus API:** Integración para facturación electrónica
- **PayU Gateway:** Pasarela de pagos segura
- **Servidor de correo:** Envío de notificaciones y confirmaciones

**Aplicaciones Cliente:**
- **Aplicación Web:** Accesible desde navegadores modernos (Chrome, Firefox, Safari, Edge)
- **Aplicación Móvil:** Descargable desde Google Play Store (Android) y App Store (iOS)

#### Diagrama de Despliegue

```
[ESPACIO PARA DIAGRAMA DE DESPLIEGUE]

Incluir diagrama UML de despliegue que muestre:
- Nodos de hardware (servidores físicos/virtuales)
- Componentes de software en cada nodo
- Protocolos de comunicación (HTTPS, MySQL, etc.)
- Relaciones entre nodos
- Servicios externos (Factus, PayU)
- Clientes (navegadores web, apps móviles)
```

#### Arquitectura de Componentes

**Componentes de la Aplicación Web (CodeIgniter 4):**

**1. Estructura MVC:**
```
/app
  /Controllers        # Controladores HTTP
    - UserController.php
    - InventoryController.php
    - OrderController.php
    - ...
  /Models            # Modelos de datos
    - UserModel.php
    - ProductModel.php
    - OrderModel.php
    - ...
  /Views             # Vistas (integración Flutter Web)
    - dashboard.php
    - login.php
    - ...
  /Config            # Configuraciones
    - Database.php
    - Routes.php
    - ...
  /Libraries         # Librerías personalizadas
  /Helpers           # Funciones auxiliares
```

**2. Componentes Adicionales:**
- **Authentication:** Manejo de sesiones y autenticación
- **Validation:** Validación de datos de entrada
- **API Client:** Cliente HTTP para integración con Factus y PayU
- **File Upload:** Manejo de carga de imágenes de productos
- **Report Generator:** Generación de reportes en PDF/Excel

**Componentes de la API Backend (Node.js):**

**1. Estructura de Servicios:**
```
/src
  /routes           # Definición de endpoints
    - userRoutes.js
    - productRoutes.js
    - orderRoutes.js
    - ...
  /controllers      # Lógica de controladores
    - userController.js
    - productController.js
    - ...
  /services         # Lógica de negocio
    - userService.js
    - authService.js
    - ...
  /models           # Modelos de datos (ORM)
    - User.js
    - Product.js
    - Order.js
    - ...
  /middleware       # Middleware personalizado
    - authMiddleware.js
    - validationMiddleware.js
    - errorHandler.js
  /config           # Configuraciones
    - database.js
    - jwt.js
  /utils            # Utilidades
    - logger.js
    - emailService.js
```

**2. Módulos Principales:**
- **Express.js:** Framework web
- **Sequelize/TypeORM:** ORM para MySQL
- **JWT:** Autenticación basada en tokens
- **bcrypt:** Encriptación de contraseñas
- **Multer:** Manejo de archivos
- **Axios:** Cliente HTTP para APIs externas
- **Winston:** Sistema de logs
- **Helmet:** Seguridad HTTP headers
- **Express Validator:** Validación de datos

**Componentes de la Aplicación Móvil (Flutter):**

**1. Estructura Clean Architecture:**
```
/lib
  /core               # Funcionalidades transversales
    /network          # Cliente HTTP
    /error            # Manejo de errores
    /utils            # Utilidades
  /features           # Funcionalidades por módulo
    /auth
      /domain         # Entidades y casos de uso
      /data           # Repositorios e implementaciones
      /presentation   # UI y gestores de estado
    /inventory
      /domain
      /data
      /presentation
    /orders
      ...
  /main.dart          # Punto de entrada
```

**2. Dependencias Principales:**
- **flutter_riverpod:** Gestión de estado
- **dio:** Cliente HTTP
- **flutter_secure_storage:** Almacenamiento seguro
- **sqflite:** Base de datos local
- **cached_network_image:** Caché de imágenes
- **firebase_messaging:** Notificaciones push
- **get_it:** Dependency injection
- **flutter_bloc:** Patrón BLoC (alternativa)

#### Modelo de Datos (Diagrama Físico Relacional)

```
[ESPACIO PARA DIAGRAMA ENTIDAD-RELACIÓN DE BASE DE DATOS]

Incluir diagrama ER que muestre:
- Tablas principales (users, roles, customers, products, orders, etc.)
- Relaciones entre tablas (1:1, 1:N, N:M)
- Claves primarias y foráneas
- Atributos principales de cada tabla
- Índices importantes
```

**Tablas Principales:**

1. **users:** Usuarios del sistema (administradores, auxiliares)
2. **roles:** Roles y permisos
3. **customers:** Clientes registrados
4. **suppliers:** Proveedores
5. **products:** Productos del inventario
6. **categories:** Categorías de productos
7. **orders:** Pedidos realizados
8. **order_details:** Detalle de productos en pedidos
9. **invoices:** Facturas generadas
10. **distributions:** Distribuciones/entregas
11. **pqrs:** Peticiones, quejas, reclamos
12. **transactions:** Transacciones de pago
13. **offers:** Ofertas y descuentos
14. **audit_logs:** Logs de auditoría

#### Diagrama de Componentes Técnicos

```
[ESPACIO PARA DIAGRAMA DE COMPONENTES]

Incluir diagrama UML de componentes que muestre:
- Componentes principales (Web App, Mobile App, API, Database)
- Subcomponentes de cada módulo
- Interfaces entre componentes
- Dependencias y comunicación
- Librerías externas utilizadas
```

---

### 5.4. Requisitos de Calidad

La arquitectura propuesta garantiza el cumplimiento de los siguientes atributos de calidad no funcionales:

#### Seguridad

**Autenticación y Autorización:**
- Sistema de autenticación basado en JWT (JSON Web Tokens)
- Tokens con expiración configurable (1 hora por defecto)
- Refresh tokens para renovación sin re-login
- Control de acceso basado en roles (RBAC)
- Sesiones seguras en aplicación web mediante cookies HTTPOnly
- Validación de permisos en cada endpoint de API

**Protección de Datos:**
- Encriptación de contraseñas mediante bcrypt (salt rounds: 10)
- Cifrado SSL/TLS en todas las comunicaciones (HTTPS)
- Tokenización de datos de tarjetas mediante PayU
- Sanitización de entradas para prevenir SQL Injection
- Validación y escape de datos para prevenir XSS (Cross-Site Scripting)
- Protección CSRF mediante tokens en formularios web

**Seguridad de API:**
- API Keys para autenticación de servicios externos
- Rate limiting para prevenir ataques DDoS (100 requests/min por IP)
- CORS configurado para dominios permitidos únicamente
- Validación exhaustiva de datos de entrada
- Headers de seguridad mediante Helmet (Node.js)

**Almacenamiento Seguro:**
- Variables de entorno para credenciales sensibles
- Encriptación de datos sensibles en base de datos
- Respaldos cifrados
- No almacenamiento de información de tarjetas (delegado a PayU)

**Auditoría:**
- Registro de operaciones críticas (login, cambios en inventario, transacciones)
- Logs de acceso a API
- Monitoreo de intentos de acceso no autorizado
- Trazabilidad de cambios en datos importantes

#### Rendimiento y Escalabilidad

**Optimización de Base de Datos:**
- Índices en columnas de búsqueda frecuente
- Consultas optimizadas con joins eficientes
- Paginación en listados grandes
- Connection pooling para reutilización de conexiones
- Caché de consultas frecuentes

**Escalabilidad Horizontal:**
- Arquitectura de 3 niveles permite escalar cada capa independientemente
- API stateless facilita balanceo de carga
- Base de datos con posibilidad de réplicas de lectura
- CDN para assets estáticos de aplicación web

**Rendimiento de API:**
- Respuestas JSON compactas
- Compresión gzip en respuestas HTTP
- Validación temprana de requests para rechazar rápido solicitudes inválidas
- Uso de async/await en Node.js para operaciones no bloqueantes
- Timeouts configurados para evitar bloqueos

**Optimización de Aplicación Móvil:**
- Caché de imágenes de productos
- Base de datos local (SQLite) para operación offline
- Sincronización inteligente de datos
- Lazy loading de listas largas
- Compresión de imágenes antes de subir

**Métricas de Rendimiento Objetivo:**
- Tiempo de respuesta API: < 200ms (promedio)
- Carga de página web: < 3 segundos
- Disponibilidad: 99.5% uptime
- Capacidad: 1000 usuarios concurrentes
- Procesamiento de transacciones: < 5 segundos

#### Disponibilidad

**Alta Disponibilidad:**
- Monitoreo continuo del sistema (uptime monitoring)
- Alertas automáticas ante fallos
- Respaldos automatizados de base de datos (diarios completos, incrementales cada 6 horas)
- Proceso de recuperación ante desastres documentado
- Mantenimiento programado en horarios de baja demanda

**Estrategias de Backup:**
- Respaldos completos de base de datos: Diarios (retención: 30 días)
- Respaldos incrementales: Cada 6 horas
- Respaldos de código fuente: Control de versiones Git
- Almacenamiento de respaldos en ubicación externa
- Pruebas periódicas de restauración

**Redundancia (Recomendada para Futuro):**
- Servidores redundantes con balanceo de carga
- Réplica de base de datos maestro-esclavo
- Failover automático ante caídas
- Múltiples zonas de disponibilidad

#### Mantenibilidad

**Código Limpio y Documentado:**
- Estándares de codificación definidos
- Comentarios en código complejo
- Documentación de API con Swagger/OpenAPI
- Nomenclatura descriptiva y consistente
- Principios SOLID aplicados

**Versionamiento:**
- Control de versiones con Git
- Ramas de desarrollo, staging y producción
- Versionamiento semántico (SemVer)
- Changelog documentado

**Testing:**
- Pruebas unitarias en componentes críticos
- Pruebas de integración de API
- Pruebas de interfaz de usuario
- Pruebas de carga para rendimiento
- Ambiente de staging para validaciones previas

**Monitoreo y Logs:**
- Sistema de logs centralizado (Winston, Morgan)
- Niveles de log: ERROR, WARN, INFO, DEBUG
- Dashboards de monitoreo (opcional: Grafana, Prometheus)
- Alertas configurables por correo/SMS

**Modularidad:**
- Componentes desacoplados y reutilizables
- Separación de responsabilidades clara
- Facilidad para agregar nuevas funcionalidades
- Reemplazo de módulos sin afectar el sistema completo

#### Usabilidad

**Interfaz Intuitiva:**
- Diseño responsivo para todos los dispositivos
- Navegación clara y consistente
- Mensajes de error descriptivos y accionables
- Retroalimentación visual de acciones (spinners, notificaciones)
- Accesibilidad básica (contraste, tamaños de fuente)

**Experiencia de Usuario:**
- Flujos simplificados para tareas comunes
- Búsquedas rápidas con autocompletado
- Confirmaciones en operaciones críticas
- Deshacer acciones cuando sea posible
- Ayuda contextual y tooltips

**Rendimiento Percibido:**
- Loaders durante operaciones largas
- Indicadores de progreso
- Carga progresiva de contenido
- Interacciones inmediatas (sin esperas innecesarias)

#### Portabilidad

**Multiplataforma:**
- Aplicación web funcional en todos los navegadores modernos
- Aplicación móvil nativa para Android e iOS
- Código compartido entre plataformas (Flutter)
- Adaptación a diferentes tamaños de pantalla

**Independencia de Plataforma:**
- Node.js compatible con Linux, Windows, macOS
- MySQL disponible en múltiples sistemas operativos
- Docker para contenedorización (opcional)
- Facilita migración entre proveedores de hosting

---

### 5.5. Vista de Integración con APIs Externas

Esta sección describe la integración del sistema con servicios externos críticos para el funcionamiento del negocio.

#### Integración con API Factus Colombia

**Descripción:**
Factus es un sistema de facturación electrónica certificado por la DIAN (Dirección de Impuestos y Aduanas Nacionales) que permite la generación, validación y gestión de documentos electrónicos cumpliendo con la normativa colombiana.

**Funcionalidades Implementadas:**

1. **Autenticación:**
   - Obtención de token de acceso mediante credenciales API
   - Renovación automática de token (caducidad: 1 hora)
   - Almacenamiento seguro de credenciales (variables de entorno)

2. **Creación de Facturas Electrónicas:**
   - Generación de factura al confirmar pedido
   - Envío de datos de cliente, productos y totales
   - Recepción de número de factura autorizado por DIAN
   - Almacenamiento de referencia de factura en BD

3. **Validación de Documentos:**
   - Verificación de estado de factura ante DIAN
   - Confirmación de aprobación o rechazo
   - Manejo de errores de validación

4. **Descarga de Documentos:**
   - Descarga de factura en formato PDF para cliente
   - Descarga de representación XML para contabilidad
   - Almacenamiento local de documentos

5. **Gestión de Notas Crédito:**
   - Emisión de notas crédito para devoluciones
   - Anulación de facturas mediante nota crédito
   - Descarga de documentos de notas crédito

**Flujo de Integración:**

```
[ESPACIO PARA DIAGRAMA DE SECUENCIA - INTEGRACIÓN FACTUS]

Incluir diagrama de secuencia que muestre:
1. Cliente realiza compra en plataforma
2. Sistema crea pedido en BD
3. Sistema solicita token a Factus API
4. Sistema envía datos de factura a Factus
5. Factus valida ante DIAN
6. Factus retorna factura aprobada
7. Sistema almacena referencia y descarga PDF
8. Sistema envía factura por correo a cliente
```

**Endpoints Utilizados:**

- `POST /api/auth/login` - Autenticación
- `POST /api/invoices` - Crear factura
- `GET /api/invoices/{id}` - Consultar factura
- `GET /api/invoices/{id}/pdf` - Descargar PDF
- `GET /api/invoices/{id}/xml` - Descargar XML
- `POST /api/credit-notes` - Crear nota crédito

**Manejo de Errores:**
- Reintentos automáticos en caso de fallo de red (máximo 3 intentos)
- Logs detallados de errores de integración
- Notificación a administrador en caso de fallo persistente
- Facturación manual como contingencia

#### Integración con API PayU

**Descripción:**
PayU es la pasarela de pagos líder en Colombia que permite procesar transacciones con tarjetas de crédito/débito, pagos en efectivo, PSE y otros métodos de pago, garantizando seguridad y cumplimiento PCI-DSS.

**Funcionalidades Implementadas:**

1. **Configuración de Cuenta:**
   - Registro de comercio en PayU
   - Obtención de credenciales (Merchant ID, Account ID, API Key)
   - Configuración de URL de confirmación de pagos
   - Configuración de métodos de pago habilitados

2. **Procesamiento de Pagos:**
   - Generación de firma digital para validación
   - Redirección segura a checkout de PayU
   - Tokenización de datos de tarjeta (no almacenados en sistema)
   - Procesamiento de pagos con tarjetas de crédito/débito
   - Procesamiento de pagos en efectivo (Baloto, Efecty, etc.)
   - Procesamiento de transferencias PSE

3. **Confirmación de Transacciones:**
   - Recepción de notificación de confirmación de pago (webhook)
   - Validación de firma digital de PayU
   - Actualización de estado de pedido
   - Generación de factura electrónica al confirmar pago
   - Envío de confirmación por correo a cliente

4. **Consulta de Transacciones:**
   - Verificación de estado de transacción
   - Consulta de detalles de pago
   - Historial de transacciones

5. **Gestión de Reembolsos:**
   - Solicitud de reembolso para devoluciones
   - Seguimiento de estado de reembolso
   - Actualización de registros en sistema

**Flujo de Integración:**

```
[ESPACIO PARA DIAGRAMA DE SECUENCIA - INTEGRACIÓN PAYU]

Incluir diagrama de secuencia que muestre:
1. Cliente confirma compra
2. Sistema calcula total y genera referencia de pago
3. Sistema crea firma digital con API Key
4. Sistema redirige a cliente a checkout PayU
5. Cliente ingresa datos de pago en PayU
6. PayU procesa transacción
7. PayU envía confirmación a URL webhook
8. Sistema valida firma y actualiza pedido
9. Sistema genera factura y notifica cliente
```

**Parámetros de Integración:**

**Datos Enviados a PayU:**
- Merchant ID, Account ID
- Referencia de pedido única
- Descripción de compra
- Valor total de transacción
- Moneda (COP)
- Email del cliente
- Firma digital (MD5 o SHA256)
- URLs de respuesta (confirmación, aprobación, rechazo)

**Respuesta de PayU:**
- Estado de transacción (APPROVED, DECLINED, PENDING, ERROR)
- Código de autorización
- Identificador de transacción
- Método de pago utilizado
- Fecha y hora de transacción
- Firma digital de validación

**Métodos de Pago Soportados:**

1. **Tarjetas de Crédito:**
   - Visa, MasterCard, American Express, Diners Club

2. **Tarjetas Débito:**
   - Débito Visa, Débito MasterCard

3. **Pagos en Efectivo:**
   - Baloto, Efecty, Su Red

4. **Transferencias Bancarias:**
   - PSE (Pagos Seguros en Línea)

**Seguridad:**
- Comunicación mediante HTTPS
- Firma digital en cada transacción
- Tokenización de datos de tarjeta
- Cumplimiento PCI-DSS (responsabilidad de PayU)
- No almacenamiento de datos de tarjetas en sistema

**Manejo de Estados de Transacción:**

- **APPROVED:** Pago aprobado → Generar factura, actualizar inventario, notificar cliente
- **DECLINED:** Pago rechazado → Notificar cliente, mantener pedido pendiente
- **PENDING:** Pago pendiente → Esperar confirmación, notificar estado
- **EXPIRED:** Pago expirado → Cancelar pedido, liberar inventario
- **ERROR:** Error en transacción → Registrar error, notificar administrador

#### Diagrama de Arquitectura de Integraciones

```
[ESPACIO PARA DIAGRAMA DE INTEGRACIONES]

Incluir diagrama que muestre:
- Sistema Inovatech (API Node.js)
- Integración con Factus API (flujo bidireccional)
- Integración con PayU API (flujo de pago)
- Flujo de datos entre sistemas
- Webhooks y confirmaciones
- Manejo de errores y reintentos
```

---

## 6. Definiciones Técnicas

Esta sección detalla las tecnologías, frameworks, lenguajes de programación y herramientas que se utilizarán para el desarrollo e implementación del sistema.

### 6.1. Lenguajes de Programación y Frameworks

#### Backend Web (MVC)

**Lenguaje:** PHP 8.0 o superior

**Framework:** CodeIgniter 4
- Framework PHP ligero y rápido
- Patrón MVC nativo
- Pequeña curva de aprendizaje
- Excelente rendimiento
- Amplia documentación y comunidad
- Funcionalidades:
  - Enrutamiento avanzado
  - Validación de formularios
  - Manejo de sesiones
  - Biblioteca de consultas de base de datos
  - Helpers y bibliotecas personalizables

**Estructura de Directorios:**
```
/application
  /Controllers    # Lógica de control
  /Models         # Lógica de datos
  /Views          # Presentación
  /Config         # Configuraciones
  /Libraries      # Librerías personalizadas
  /Helpers        # Funciones auxiliares
/public           # Archivos públicos
/writable         # Caché, logs, uploads
```

#### Frontend Web

**Framework:** Flutter Web
- Framework multiplataforma de Google
- Compilado a JavaScript optimizado
- Widgets personalizables
- Hot reload para desarrollo rápido
- Rendimiento cercano a nativo
- Código compartido con aplicación móvil

**Tecnologías Complementarias:**
- **HTML5:** Estructura semántica
- **CSS3:** Estilos y animaciones
- **JavaScript ES6+:** Funcionalidades adicionales si requerido

#### API Backend

**Lenguaje:** JavaScript (Node.js)

**Runtime:** Node.js v18 LTS o superior
- Entorno de ejecución de JavaScript del lado del servidor
- Arquitectura orientada a eventos
- No bloqueante (asíncrono)
- Alta concurrencia
- Ecosistema npm extenso

**Framework Principal:** Express.js 4.x
- Framework web minimalista y flexible
- Middleware robusto
- Enrutamiento simple
- Ampliamente adoptado en industria

**Librerías Principales:**

**ORM/Query Builder:**
- **Sequelize** o **TypeORM:** Mapeo objeto-relacional para MySQL
- Migraciones de base de datos
- Validaciones
- Relaciones entre modelos

**Autenticación:**
- **jsonwebtoken:** Generación y verificación de JWT
- **bcryptjs:** Hash de contraseñas
- **passport.js:** Estrategias de autenticación (opcional)

**Validación:**
- **express-validator:** Validación de datos de entrada
- **joi:** Validación de esquemas

**Utilidades:**
- **dotenv:** Manejo de variables de entorno
- **cors:** Configuración de CORS
- **helmet:** Seguridad de headers HTTP
- **morgan:** Logging de requests HTTP
- **winston:** Sistema de logs avanzado
- **multer:** Manejo de uploads multipart/form-data

**Testing:**
- **jest:** Framework de testing
- **supertest:** Testing de APIs HTTP

**Gestión de Procesos:**
- **PM2:** Gestor de procesos para Node.js en producción
- Reinicio automático ante fallos
- Balanceo de carga
- Monitoreo

#### Aplicación Móvil

**Framework:** Flutter (Dart)
- SDK multiplataforma de Google
- Lenguaje Dart
- Compilación nativa (Android, iOS)
- Hot reload
- Widgets ricos y personalizables
- Rendimiento excelente

**Arquitectura:** Clean Architecture + Riverpod

**Paquetes/Plugins Principales:**

**Networking:**
- **dio:** Cliente HTTP avanzado
- **http:** Cliente HTTP básico (alternativa)
- **retrofit:** Generación de clientes API (opcional)

**Gestión de Estado:**
- **flutter_riverpod:** Gestión de estado reactiva
- **provider:** Alternativa para gestión de estado

**Almacenamiento Local:**
- **sqflite:** Base de datos SQLite local
- **shared_preferences:** Almacenamiento clave-valor
- **flutter_secure_storage:** Almacenamiento encriptado

**Autenticación:**
- **flutter_secure_storage:** Almacenamiento seguro de tokens

**UI/UX:**
- **cached_network_image:** Caché de imágenes
- **flutter_svg:** Soporte SVG
- **shimmer:** Efectos de carga
- **flutter_spinkit:** Indicadores de carga
- **fluttertoast:** Notificaciones toast

**Navegación:**
- **go_router:** Enrutamiento declarativo
- **auto_route:** Generación de rutas (alternativa)

**Formularios y Validación:**
- **flutter_form_builder:** Construcción de formularios
- **form_field_validator:** Validadores

**Notificaciones:**
- **firebase_messaging:** Push notifications
- **flutter_local_notifications:** Notificaciones locales

**Utilidades:**
- **intl:** Internacionalización y formateo
- **path_provider:** Acceso a directorios del sistema
- **url_launcher:** Abrir URLs externas
- **image_picker:** Selección de imágenes

**Testing:**
- **flutter_test:** Testing unitario y de widgets
- **mockito:** Mocking para tests
- **integration_test:** Tests de integración

### 6.2. Lenguaje de Programación de Base de Datos

**Motor de Base de Datos:** MySQL 8.0 o superior

**Características:**
- Sistema de gestión de bases de datos relacional
- Código abierto
- Alto rendimiento
- Escalabilidad
- Soporte de transacciones ACID
- Replicación y clustering
- Amplia adopción en industria

**Herramientas de Gestión:**

**phpMyAdmin:**
- Interfaz web para administración de MySQL
- Gestión de bases de datos, tablas, usuarios
- Ejecución de consultas SQL
- Importación/exportación de datos
- Gestión de privilegios

**MySQL Workbench:**
- Herramienta oficial de diseño de MySQL
- Diseño visual de base de datos
- Modelado ER
- Ingeniería inversa
- Optimización de consultas
- Monitoreo de rendimiento

**Comandos y Lenguajes:**
- **SQL:** Lenguaje de consulta estructurado
- **DDL (Data Definition Language):** CREATE, ALTER, DROP
- **DML (Data Manipulation Language):** SELECT, INSERT, UPDATE, DELETE
- **DCL (Data Control Language):** GRANT, REVOKE
- **Stored Procedures:** Procedimientos almacenados para lógica compleja
- **Triggers:** Disparadores para automatización de tareas

**Estrategia de Base de Datos:**
- Normalización hasta 3FN (Tercera Forma Normal)
- Índices en columnas de búsqueda frecuente
- Claves foráneas con integridad referencial
- Tipos de datos optimizados
- Charset UTF-8 (utf8mb4) para soporte internacional

### 6.3. Extensiones y Librerías Requeridas

#### Servidor Web (PHP - CodeIgniter 4)

**Extensiones PHP Requeridas:**
- **intl:** Internacionalización
- **mbstring:** Manejo de strings multibyte
- **json:** Manejo de JSON
- **xml:** Procesamiento XML
- **mysqli:** Conector MySQL mejorado
- **pdo_mysql:** PDO para MySQL
- **curl:** Cliente HTTP
- **gd:** Manipulación de imágenes
- **openssl:** Funciones de encriptación
- **zip:** Compresión de archivos

**Librerías de Composer:**
- **guzzlehttp/guzzle:** Cliente HTTP para integración con APIs externas
- **phpmailer/phpmailer:** Envío de correos electrónicos
- **intervention/image:** Manipulación avanzada de imágenes
- **mpdf/mpdf:** Generación de PDFs
- **phpoffice/phpspreadsheet:** Generación de Excel

**Configuración php.ini:**
```ini
upload_max_filesize = 20M
post_max_size = 20M
max_execution_time = 300
memory_limit = 256M
```

#### Servidor API (Node.js)

**Módulos npm Principales:**

**Core:**
```json
{
  "express": "^4.18.0",
  "mysql2": "^3.0.0",
  "sequelize": "^6.28.0",
  "dotenv": "^16.0.0"
}
```

**Autenticación y Seguridad:**
```json
{
  "jsonwebtoken": "^9.0.0",
  "bcryptjs": "^2.4.3",
  "helmet": "^7.0.0",
  "cors": "^2.8.5",
  "express-rate-limit": "^6.7.0"
}
```

**Validación:**
```json
{
  "express-validator": "^7.0.0",
  "joi": "^17.7.0"
}
```

**Utilities:**
```json
{
  "axios": "^1.3.0",
  "multer": "^1.4.5",
  "morgan": "^1.10.0",
  "winston": "^3.8.0",
  "moment": "^2.29.0"
}
```

**Desarrollo:**
```json
{
  "nodemon": "^2.0.20",
  "jest": "^29.4.0",
  "supertest": "^6.3.0"
}
```

#### Aplicación Móvil (Flutter)

**Dependencias pubspec.yaml:**

```yaml
dependencies:
  flutter:
    sdk: flutter
  
  # Gestión de Estado
  flutter_riverpod: ^2.3.0
  
  # Networking
  dio: ^5.0.0
  
  # Almacenamiento
  sqflite: ^2.2.0
  shared_preferences: ^2.1.0
  flutter_secure_storage: ^8.0.0
  
  # UI/UX
  cached_network_image: ^3.2.0
  shimmer: ^3.0.0
  flutter_spinkit: ^5.1.0
  fluttertoast: ^8.2.0
  
  # Notificaciones
  firebase_messaging: ^14.6.0
  flutter_local_notifications: ^14.0.0
  
  # Utilidades
  intl: ^0.18.0
  path_provider: ^2.0.0
  url_launcher: ^6.1.0
  image_picker: ^0.8.7
  
  # Navegación
  go_router: ^7.0.0
  
  # Formularios
  flutter_form_builder: ^9.0.0
  form_field_validator: ^1.1.0

dev_dependencies:
  flutter_test:
    sdk: flutter
  mockito: ^5.4.0
  build_runner: ^2.3.0
```

### 6.4. Integraciones Externas

#### API Factus Colombia

**Tipo:** REST API

**Autenticación:** Bearer Token (OAuth 2.0)

**Documentación:** https://developers.factus.com.co

**Credenciales Requeridas:**
- Client ID
- Client Secret
- URL Base API

**Librerías de Cliente:**
- PHP: guzzlehttp/guzzle
- Node.js: axios
- Flutter: dio

#### API PayU Colombia

**Tipo:** REST API + Redirección a WebCheckout

**Autenticación:** API Key + Firma Digital

**Documentación:** https://developers.payulatam.com

**Credenciales Requeridas:**
- Merchant ID
- Account ID
- API Key
- Public Key (para pagos tokenizados)

**Algoritmos de Firma:**
- MD5 o SHA256 para generación de firma

**URLs:**
- Producción: https://checkout.payulatam.com/ppp-web-gateway-payu/
- Sandbox: https://sandbox.checkout.payulatam.com/ppp-web-gateway-payu/

**Librerías de Cliente:**
- PHP: cURL nativo o Guzzle
- Node.js: axios
- Flutter: dio

---

## 7. Requisitos de Hardware y Despliegue

Esta sección define los requisitos mínimos y recomendados de hardware para el despliegue del sistema en producción.

### Servidor de Aplicaciones Web

**Mínimo Requerido:**

| Componente | Especificación |
|------------|----------------|
| CPU | 2 vCPU o cores |
| RAM | 4 GB |
| Almacenamiento | 40 GB SSD |
| Ancho de Banda | 1 TB/mes |
| Sistema Operativo | Ubuntu Server 22.04 LTS o superior |
| Software | Apache 2.4+ o Nginx 1.18+, PHP 8.0+ |

**Recomendado para Producción:**

| Componente | Especificación |
|------------|----------------|
| CPU | 4 vCPU o cores |
| RAM | 8 GB |
| Almacenamiento | 80 GB SSD |
| Ancho de Banda | 3 TB/mes |
| Sistema Operativo | Ubuntu Server 22.04 LTS |
| Software | Nginx 1.20+, PHP 8.1+, SSL Certificate |

### Servidor API Backend (Node.js)

**Mínimo Requerido:**

| Componente | Especificación |
|------------|----------------|
| CPU | 2 vCPU o cores |
| RAM | 2 GB |
| Almacenamiento | 20 GB SSD |
| Ancho de Banda | 1 TB/mes |
| Sistema Operativo | Ubuntu Server 22.04 LTS |
| Software | Node.js 18 LTS, PM2 |

**Recomendado para Producción:**

| Componente | Especificación |
|------------|----------------|
| CPU | 4 vCPU o cores |
| RAM | 4 GB |
| Almacenamiento | 40 GB SSD |
| Ancho de Banda | 2 TB/mes |
| Sistema Operativo | Ubuntu Server 22.04 LTS |
| Software | Node.js 18 LTS, PM2, SSL Certificate |

### Servidor de Base de Datos

**Mínimo Requerido:**

| Componente | Especificación |
|------------|----------------|
| CPU | 2 vCPU o cores |
| RAM | 4 GB |
| Almacenamiento | 50 GB SSD |
| Sistema Operativo | Ubuntu Server 22.04 LTS |
| Software | MySQL 8.0+ |

**Recomendado para Producción:**

| Componente | Especificación |
|------------|----------------|
| CPU | 4 vCPU o cores |
| RAM | 8 GB |
| Almacenamiento | 100 GB SSD (con espacio para crecimiento) |
| Sistema Operativo | Ubuntu Server 22.04 LTS |
| Software | MySQL 8.0+, phpMyAdmin (opcional) |
| Backup | Almacenamiento adicional para respaldos: 100 GB |

**Configuración MySQL Recomendada:**
```ini
[mysqld]
max_connections = 200
innodb_buffer_pool_size = 4G
innodb_log_file_size = 512M
query_cache_size = 64M
```

### Arquitectura de Despliegue Recomendada

**Opción 1: Servidor Único (Startups / Bajo Tráfico)**
- Un único servidor VPS que hospede:
  - Aplicación Web (CodeIgniter + Flutter Web)
  - API Backend (Node.js)
  - Base de Datos (MySQL)
- **Especificaciones Mínimas:** 4 vCPU, 8 GB RAM, 120 GB SSD
- **Costo estimado:** $20-40 USD/mes

**Opción 2: Servidores Separados (Producción)**
- Servidor Web: 2 vCPU, 4 GB RAM, 40 GB SSD
- Servidor API: 2 vCPU, 2 GB RAM, 20 GB SSD
- Servidor BD: 2 vCPU, 4 GB RAM, 50 GB SSD
- **Costo estimado:** $40-80 USD/mes

**Opción 3: Alta Disponibilidad (Escalabilidad)**
- Balanceador de Carga
- Múltiples instancias de servidor web (2+)
- Múltiples instancias de servidor API (2+)
- Servidor BD con réplica de lectura
- Almacenamiento en la nube para archivos
- CDN para assets estáticos
- **Costo estimado:** $150-300 USD/mes

### Requisitos de Red

**Conectividad:**
- Conexión a Internet estable
- IP pública estática (recomendada)
- Certificado SSL/TLS (Let's Encrypt gratuito o comercial)
- Dominio registrado

**Puertos Abiertos:**
- Puerto 80 (HTTP) - para redirección a HTTPS
- Puerto 443 (HTTPS) - tráfico web seguro
- Puerto 3306 (MySQL) - solo accesible internamente o por IP específica
- Puerto 3000 o similar (Node.js API) - proxy inverso mediante Nginx
- Puerto 22 (SSH) - administración del servidor

**Seguridad de Red:**
- Firewall configurado (UFW, iptables)
- Reglas de acceso restringidas
- VPN para acceso administrativo (recomendado)
- Monitoreo de intentos de intrusión

### Requisitos de Clientes

**Aplicación Web (Navegadores):**

**Navegadores Soportados:**
- Google Chrome 90+
- Mozilla Firefox 88+
- Safari 14+
- Microsoft Edge 90+

**Requisitos del Cliente:**
- Conexión a Internet (mínimo 1 Mbps)
- Navegador actualizado con JavaScript habilitado
- Resolución mínima: 1280x720 (recomendado: 1920x1080)

**Aplicación Móvil:**

**Android:**
- Versión mínima: Android 5.0 (API 21)
- Versión recomendada: Android 9.0+ (API 28+)
- RAM: 2 GB mínimo
- Almacenamiento: 100 MB libres
- Conexión a Internet (WiFi o datos móviles)

**iOS:**
- Versión mínima: iOS 11.0
- Versión recomendada: iOS 14.0+
- RAM: 2 GB mínimo
- Almacenamiento: 100 MB libres
- Conexión a Internet (WiFi o datos móviles)

### Proveedores de Hosting Recomendados

**Opciones en Colombia:**
- **Hostinger Colombia**
- **Hosting Colombia**
- **SiteGround**

**Opciones Internacionales:**
- **DigitalOcean:** VPS escalables, buena relación calidad-precio
- **AWS (Amazon Web Services):** Escalabilidad empresarial, múltiples servicios
- **Google Cloud Platform:** Infraestructura global, integración con Firebase
- **Linode:** VPS económicos, buen rendimiento
- **Vultr:** VPS con ubicaciones globales

**Consideraciones para Selección:**
- Ubicación del servidor (latencia para usuarios colombianos)
- Costo mensual ajustado al presupuesto
- Escalabilidad (facilidad para aumentar recursos)
- Soporte técnico en español
- SLA (Service Level Agreement) de uptime
- Facilidad de respaldos
- Panel de control (cPanel, Plesk, custom)

### Software de Servidor Adicional

**Servidor Web:**
- **Nginx:** Proxy inverso, balanceador de carga, servidor estático
- **Apache:** Alternativa a Nginx (con mod_rewrite)

**Gestión de Procesos:**
- **PM2:** Gestor de procesos Node.js
- **Supervisor:** Alternativa para gestión de procesos

**Monitoreo:**
- **Netdata:** Monitoreo en tiempo real
- **Prometheus + Grafana:** Métricas y dashboards (avanzado)
- **New Relic / DataDog:** Soluciones comerciales (opcional)

**Seguridad:**
- **Fail2Ban:** Protección contra ataques de fuerza bruta
- **ModSecurity:** Web Application Firewall
- **ClamAV:** Antivirus (opcional)

**Respaldos:**
- **Restic:** Respaldos incrementales eficientes
- **Duplicity:** Respaldos encriptados
- Scripts personalizados con cron para automatización

---

## 8. Consideraciones

Esta sección incluye aspectos relevantes para la sostenibilidad, operación y evolución del sistema a lo largo de su ciclo de vida.

### 8.1. Mantenimiento y Actualización de Software

**Plan de Mantenimiento:**

**Actualizaciones de Seguridad:**
- Aplicación inmediata de parches críticos de seguridad (< 24 horas)
- Actualización mensual de dependencias con vulnerabilidades
- Monitoreo continuo de CVEs (Common Vulnerabilities and Exposures)
- Uso de herramientas: npm audit, composer audit, Snyk

**Actualizaciones de Sistema Operativo:**
- Actualizaciones de seguridad automáticas habilitadas
- Actualización de paquetes del sistema mensualmente
- Actualización de versión mayor del SO anualmente (con testing previo)

**Actualizaciones de Aplicación:**
- Releases menores (bug fixes): Quincenales
- Releases de funcionalidades: Mensuales
- Releases mayores (breaking changes): Trimestrales
- Changelog documentado para cada release

**Proceso de Actualización:**
1. Desarrollo y testing en ambiente local
2. Despliegue en ambiente de staging
3. Pruebas de regresión y QA
4. Respaldo completo de producción
5. Despliegue en producción en horario de baja demanda
6. Monitoreo post-despliegue
7. Rollback si se detectan problemas críticos

**Documentación de Cambios:**
- Mantener registro de cambios (CHANGELOG.md)
- Documentar procedimientos de actualización
- Comunicar cambios a usuarios finales
- Capacitación de equipo en nuevas funcionalidades

### 8.2. Estrategia de Backup y Recuperación

**Política de Respaldos:**

**Base de Datos:**
- **Respaldos Completos:** Diarios a las 2:00 AM (hora local)
- **Respaldos Incrementales:** Cada 6 horas
- **Retención:** 
  - Diarios: 30 días
  - Semanales: 3 meses
  - Mensuales: 1 año
- **Ubicación:** Almacenamiento externo (nube o servidor separado)
- **Encriptación:** AES-256

**Archivos de Aplicación:**
- **Código Fuente:** Controlado por Git (GitHub/GitLab)
- **Archivos Subidos (imágenes productos):** Respaldo semanal
- **Configuraciones:** Incluidas en respaldos de código

**Configuraciones de Servidor:**
- Respaldo mensual de configuraciones de Nginx/Apache
- Respaldo mensual de configuraciones de MySQL
- Documentación de configuraciones críticas

**Procedimiento de Respaldo:**
```bash
# Script automatizado con cron
0 2 * * * /scripts/backup_database.sh
0 */6 * * * /scripts/backup_incremental.sh
0 3 * * 0 /scripts/backup_uploads.sh
```

**Procedimiento de Recuperación:**

**Recuperación de Base de Datos:**
1. Detener aplicaciones que acceden a BD
2. Restaurar respaldo completo más reciente
3. Aplicar respaldos incrementales posteriores
4. Verificar integridad de datos
5. Reiniciar aplicaciones
6. Validar funcionalidad

**Tiempo de Recuperación Objetivo (RTO):**
- Recuperación de BD: < 2 horas
- Recuperación completa del sistema: < 4 horas

**Punto de Recuperación Objetivo (RPO):**
- Pérdida máxima de datos: 6 horas (último respaldo incremental)

**Pruebas de Restauración:**
- Pruebas trimestrales de restauración de respaldos
- Documentar tiempo de recuperación real
- Ajustar procedimientos según resultados

### 8.3. Controles de Seguridad

**Seguridad en Capas:**

**Capa de Red:**
- Firewall configurado en servidor
- VPN para acceso administrativo
- Bloqueo de IPs sospechosas mediante Fail2Ban
- Rate limiting en API (100 requests/min)

**Capa de Aplicación:**
- Validación exhaustiva de entradas
- Sanitización de datos
- Protección CSRF en formularios
- Headers de seguridad (X-Frame-Options, CSP, etc.)
- Escape de outputs para prevenir XSS

**Capa de Datos:**
- Consultas parametrizadas (prevención SQL Injection)
- Encriptación de contraseñas con bcrypt
- Encriptación de datos sensibles en BD
- Permisos mínimos para usuarios de BD

**Autenticación y Autorización:**
- Contraseñas con requisitos de complejidad
- Bloqueo temporal tras intentos fallidos de login
- Tokens JWT con expiración
- Control de acceso basado en roles (RBAC)
- Cierre de sesión automático por inactividad

**Monitoreo de Seguridad:**
- Logs de acceso y errores
- Alertas de actividad sospechosa
- Revisión periódica de logs de seguridad
- Escaneos de vulnerabilidades trimestrales

**Auditoría:**
- Registro de operaciones críticas (login, cambios en usuarios, transacciones)
- Trazabilidad de cambios en datos importantes
- Logs inmutables (append-only)

**Cumplimiento Normativo:**
- Cumplimiento con Ley de Protección de Datos (Colombia - Ley 1581 de 2012)
- Política de privacidad publicada
- Consentimiento explícito para tratamiento de datos personales
- Derecho de acceso, rectificación y eliminación de datos

### 8.4. Entornos de Prueba

**Ambientes Requeridos:**

**1. Desarrollo (Local):**
- Máquinas de desarrolladores
- Base de datos local con datos de prueba
- Sin restricciones de seguridad
- Datos ficticios

**2. Staging (Pruebas):**
- Réplica exacta de producción
- Base de datos con copia de producción (datos anonimizados)
- Integración con servicios de prueba (Factus Sandbox, PayU Sandbox)
- Acceso restringido al equipo de desarrollo y QA
- Validación de actualizaciones antes de producción

**3. Producción:**
- Ambiente en vivo accesible a usuarios finales
- Datos reales
- Alta disponibilidad
- Monitoreo continuo

**Propósito de Staging:**
- Validación de nuevas funcionalidades
- Pruebas de integración
- Pruebas de rendimiento
- Pruebas de actualización sin riesgo
- Capacitación de usuarios

**Proceso de Migración entre Ambientes:**
1. Desarrollo → Staging: Cuando se complete una funcionalidad
2. Validación en Staging: QA y pruebas de aceptación
3. Staging → Producción: Tras aprobación, en ventana de mantenimiento
4. Rollback: Procedimiento documentado en caso de fallo

### 8.5. Gestión de Certificado SSL

**Certificado SSL/TLS:**

**Proveedor Recomendado:**
- **Let's Encrypt:** Certificados gratuitos, renovación automática cada 90 días
- **Alternativas Comerciales:** DigiCert, Sectigo (para certificados con garantía)

**Instalación:**
- Uso de Certbot para automatización
- Configuración de renovación automática
```bash
sudo certbot --nginx -d inovatech.com -d www.inovatech.com
```

**Configuración Nginx:**
```nginx
server {
    listen 443 ssl http2;
    server_name inovatech.com;
    
    ssl_certificate /etc/letsencrypt/live/inovatech.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/inovatech.com/privkey.pem;
    
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;
    ...
}
```

**Renovación:**
- Renovación automática: 30 días antes de expiración
- Monitoreo de fecha de expiración
- Alertas si falla renovación

**Testing:**
- Verificar instalación con SSL Labs (https://www.ssllabs.com/ssltest/)
- Objetivo: Calificación A o A+

### 8.6. Escalabilidad Futura

**Estrategias de Crecimiento:**

**Escalabilidad Vertical (Scale Up):**
- Aumento de recursos en servidores existentes
- Más CPU, RAM, almacenamiento
- Limitado por hardware físico
- Más costoso a largo plazo

**Escalabilidad Horizontal (Scale Out):**
- Múltiples instancias de servidores web y API
- Balanceador de carga (Nginx, HAProxy, AWS ELB)
- Réplica de lectura en base de datos
- Escalabilidad prácticamente ilimitada

**Caché:**
- Redis para caché de sesiones y datos frecuentes
- Caché de consultas de BD
- CDN para assets estáticos
- Reducción de carga en servidor

**Base de Datos:**
- Índices optimizados
- Particionamiento de tablas grandes
- Réplica maestro-esclavo para lectura
- Sharding para distribución horizontal (avanzado)

**Microservicios (Futuro):**
- Descomposición de monolito en servicios independientes
- Escalabilidad granular por servicio
- Mayor complejidad operacional
- Recomendado cuando tráfico justifique

### 8.7. Soporte y Capacitación

**Soporte Técnico:**

**Niveles de Soporte:**
- **Nivel 1 (Usuario Final):** Preguntas básicas, dudas de uso
- **Nivel 2 (Técnico):** Problemas de funcionalidad, errores
- **Nivel 3 (Desarrollador):** Bugs críticos, incidentes de sistema

**Canales de Soporte:**
- Correo electrónico: [email protected]
- Sistema de tickets interno
- Chat en vivo (opcional)
- Teléfono para emergencias

**SLA (Service Level Agreement):**
- Crítico (sistema caído): Respuesta < 1 hora
- Alto (funcionalidad crítica no disponible): Respuesta < 4 horas
- Medio (error no crítico): Respuesta < 24 horas
- Bajo (mejora, consulta): Respuesta < 48 horas

**Capacitación:**

**Capacitación Inicial:**
- 2 sesiones de 4 horas para administradores
- 1 sesión de 2 horas para auxiliares administrativos
- Material de capacitación (videos, guías)

**Manuales:**
- Manual de Usuario (aplicación web)
- Manual de Usuario (aplicación móvil)
- Manual de Administrador
- Guía de solución de problemas comunes (FAQ)

**Actualización Continua:**
- Capacitación en nuevas funcionalidades
- Webinars periódicos
- Videos tutoriales en canal de YouTube
- Base de conocimiento online

### 8.8. Monitoreo y Métricas

**Indicadores de Rendimiento (KPIs):**

**Técnicos:**
- Tiempo de respuesta promedio de API
- Tasa de errores (error rate)
- Uptime del sistema
- Uso de recursos (CPU, RAM, disco)
- Número de usuarios concurrentes

**Negocio:**
- Número de ventas diarias/mensuales
- Valor promedio de pedidos
- Productos más vendidos
- Tasa de conversión
- Tiempo promedio de entrega
- Satisfacción de clientes (PQRS resueltas)

**Herramientas de Monitoreo:**
- Logs de aplicación (Winston)
- Logs de servidor (syslog)
- Uptime monitoring (UptimeRobot, Pingdom)
- Dashboards personalizados (Grafana - opcional)
- Alertas por correo/SMS en caso de incidentes

### 8.9. Consideraciones Legales

**Protección de Datos Personales:**
- Cumplimiento Ley 1581 de 2012 (Colombia)
- Política de privacidad y tratamiento de datos
- Registro de bases de datos ante SIC (Superintendencia de Industria y Comercio)
- Consentimiento informado de usuarios

**Facturación Electrónica:**
- Cumplimiento normativa DIAN
- Habilitación como facturador electrónico
- Numeración autorizada de facturas
- Conservación de facturas electrónicas por 10 años

**Términos y Condiciones:**
- Términos de uso de la plataforma
- Políticas de devoluciones y garantías
- Condiciones de compra y entrega
- Aceptación explícita por usuarios

**Propiedad Intelectual:**
- Código fuente propiedad de Innovatech Dynamics
- Licencias de software de terceros respetadas
- Derechos de uso de imágenes y contenido

---

## 9. Anexos

### 9.1. Glosario de Términos

**API (Application Programming Interface):** Interfaz de programación de aplicaciones que permite la comunicación entre diferentes sistemas de software.

**Backend:** Parte del sistema que se ejecuta en el servidor y no es visible para el usuario final, encargada de la lógica de negocio y acceso a datos.

**bcrypt:** Algoritmo de hashing de contraseñas que incluye un factor de costo para dificultar ataques de fuerza bruta.

**CDN (Content Delivery Network):** Red de distribución de contenido que almacena copias de recursos estáticos en múltiples ubicaciones geográficas para mejorar velocidad de carga.

**Clean Architecture:** Patrón arquitectónico que separa el código en capas con dependencias direccionadas hacia el núcleo de negocio.

**CORS (Cross-Origin Resource Sharing):** Mecanismo que permite que recursos restringidos en una página web sean solicitados desde otro dominio.

**CRUD:** Operaciones básicas de persistencia: Create (Crear), Read (Leer), Update (Actualizar), Delete (Eliminar).

**CSRF (Cross-Site Request Forgery):** Tipo de ataque donde un sitio malicioso induce a usuarios a ejecutar acciones no deseadas en un sitio autenticado.

**DIAN:** Dirección de Impuestos y Aduanas Nacionales de Colombia.

**Factus:** Plataforma de facturación electrónica certificada por la DIAN.

**Frontend:** Parte del sistema que se ejecuta en el navegador o dispositivo del usuario, encargada de la presentación e interacción.

**JWT (JSON Web Token):** Estándar para tokens de acceso que permite transmitir información de forma segura entre partes como un objeto JSON.

**MVC (Model-View-Controller):** Patrón de arquitectura de software que separa la lógica de negocio (Modelo), la presentación (Vista) y el control (Controlador).

**ORM (Object-Relational Mapping):** Técnica que permite convertir datos entre sistemas incompatibles usando programación orientada a objetos.

**PayU:** Pasarela de pagos que facilita transacciones electrónicas en América Latina.

**PQRS:** Peticiones, Quejas, Reclamos y Sugerencias.

**PSE (Pagos Seguros en Línea):** Sistema de pago electrónico de Colombia que permite pagos desde cuentas bancarias.

**REST (Representational State Transfer):** Estilo de arquitectura de software para sistemas distribuidos que usa HTTP.

**Riverpod:** Framework de gestión de estado para Flutter.

**SSL/TLS:** Protocolos criptográficos que proporcionan comunicaciones seguras en redes.

**SQL Injection:** Técnica de ataque que consiste en insertar código SQL malicioso en consultas de base de datos.

**XSS (Cross-Site Scripting):** Tipo de vulnerabilidad que permite inyectar scripts maliciosos en páginas web vistas por otros usuarios.

### 9.2. Referencias

**Documentación Oficial:**

1. CodeIgniter 4 User Guide: https://codeigniter.com/user_guide/
2. Flutter Documentation: https://flutter.dev/docs
3. Node.js Documentation: https://nodejs.org/docs/
4. Express.js Guide: https://expressjs.com/
5. MySQL Documentation: https://dev.mysql.com/doc/
6. Riverpod Documentation: https://riverpod.dev/

**APIs Externas:**

7. Factus API Developers: https://developers.factus.com.co
8. PayU Latam Developers: https://developers.payulatam.com/

**Normativas:**

9. Ley 1581 de 2012 - Protección de Datos Personales (Colombia)
10. Resolución 000042 de 2020 - Facturación Electrónica DIAN

**Estándares y Mejores Prácticas:**

11. IEEE 830-1998 - Especificación de Requisitos de Software
12. REST API Design Best Practices: https://restfulapi.net/
13. OWASP Top 10 - Web Application Security Risks: https://owasp.org/www-project-top-ten/
14. Clean Architecture - Robert C. Martin

**Herramientas de Desarrollo:**

15. Visual Studio Code: https://code.visualstudio.com/
16. Postman API Platform: https://www.postman.com/
17. Git Version Control: https://git-scm.com/
18. GitHub: https://github.com/
19. Docker: https://www.docker.com/

---

## Espacios para Diagramas

A continuación se listan los diagramas que deben ser incluidos en este documento para complementar la documentación arquitectónica:

### Diagramas de Arquitectura:

1. **Diagrama de Arquitectura de Alto Nivel** (Sección 5.1)
   - Componentes principales del sistema
   - Interacciones entre capas
   - Flujo de datos general

2. **Diagrama de Casos de Uso** (Sección 5.2)
   - Actores del sistema
   - Casos de uso agrupados por módulos
   - Relaciones include/extend

3. **Diagrama de Despliegue UML** (Sección 5.3)
   - Nodos de hardware y software
   - Protocolos de comunicación
   - Servicios externos

4. **Diagrama de Componentes Técnicos** (Sección 5.3)
   - Componentes de aplicación web
   - Componentes de API
   - Componentes de app móvil
   - Interfaces entre componentes

5. **Diagrama Entidad-Relación de Base de Datos** (Sección 5.3)
   - Tablas principales
   - Relaciones y cardinalidades
   - Claves primarias y foráneas

6. **Diagrama de Secuencia - Integración Factus** (Sección 5.5)
   - Flujo de generación de factura electrónica
   - Interacciones entre sistema y Factus API

7. **Diagrama de Secuencia - Integración PayU** (Sección 5.5)
   - Flujo de procesamiento de pagos
   - Interacciones entre sistema, usuario y PayU

8. **Diagrama de Arquitectura de Integraciones** (Sección 5.5)
   - Conexiones con servicios externos
   - Flujos de datos bidireccionales

---

**Fin del Documento de Arquitectura del Sistema**

---

**Notas Importantes:**

- Este documento debe ser revisado y actualizado periódicamente según evolucione el proyecto
- Los diagramas indicados deben ser creados usando herramientas apropiadas (Lucidchart, Draw.io, PlantUML, etc.)
- Se recomienda versionar este documento junto con el código fuente del proyecto
- Las secciones marcadas como "[ESPACIO PARA DIAGRAMA]" deben ser completadas con los diagramas correspondientes

**Aprobaciones:**

| Rol | Nombre | Firma | Fecha |
|-----|--------|-------|-------|
| Arquitecto de Software | | | |
| Líder Técnico | | | |
| Gerente de Proyecto | | | |
| Cliente | | | |
