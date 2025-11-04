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

- [0. Historial de Versiones](#0-historial-de-versiones)
- [1. Introducción](#1-introducción)
- [2. Problema](#2-problema)
- [3. Solución Propuesta](#3-solución-propuesta)
  - [3.1. Aplicación Web (MVC - CodeIgniter 4)](#31-aplicación-web-mvc---codeigniter-4)
  - [3.2. Aplicación Móvil (Flutter)](#32-aplicación-móvil-flutter)
  - [3.3. API Backend (Node.js)](#33-api-backend-nodejs)
  - [3.4. Integraciones Externas](#34-integraciones-externas)
  - [3.5. Beneficios Generales del Sistema](#35-beneficios-generales-del-sistema)
- [4. Objetivos](#4-objetivos)
  - [4.1. Objetivo General](#41-objetivo-general)
  - [4.2. Objetivos Específicos](#42-objetivos-específicos)
- [5. Propuesta Arquitectónica](#5-propuesta-arquitectónica)
  - [5.1. Definición y Estilo de la Arquitectura](#51-definición-y-estilo-de-la-arquitectura)
  - [5.2. Perspectiva Lógica (Vista de Casos de Uso)](#52-perspectiva-lógica-vista-de-casos-de-uso)
  - [5.3. Perspectiva del Desarrollo (Despliegue e Implementación)](#53-perspectiva-del-desarrollo-despliegue-e-implementación)
  - [5.4. Requisitos de Calidad](#54-requisitos-de-calidad)
  - [5.5. Vista de Integración con APIs Externas](#55-vista-de-integración-con-apis-externas)
- [6. Definiciones Técnicas](#6-definiciones-técnicas)
  - [6.1. Lenguajes de Programación y Frameworks](#61-lenguajes-de-programación-y-frameworks)
  - [6.2. Lenguaje de Programación de Base de Datos](#62-lenguaje-de-programación-de-base-de-datos)
  - [6.3. Extensiones y Librerías Requeridas](#63-extensiones-y-librerías-requeridas)
  - [6.4. Integraciones Externas](#64-integraciones-externas)
- [7. Requisitos de Hardware y Despliegue](#7-requisitos-de-hardware-y-despliegue)
- [8. Consideraciones](#8-consideraciones)
- [9. Anexos](#9-anexos)
  - [9.1. Glosario de Términos](#91-glosario-de-términos)
  - [9.2. Referencias](#92-referencias)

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

<img width="1000" height="988" alt="Diagrama sin título drawio (9)" src="https://github.com/user-attachments/assets/76851841-d5b5-43a8-a01f-8df938e7a9f0" />


**Arquitectura de Contenedores (Container-Based Architecture):**

El sistema se distribuye en contenedores Docker independientes que encapsulan cada componente con sus dependencias específicas, conectándose a servicios externos según necesidad:

**Contenedores Docker:**

- **Contenedor Web:** Apache/Nginx + CodeIgniter 4 + PHP 8.0
- **Contenedor API:** Node.js 18 LTS + Express + Dependencias NPM
- **Contenedor Redis (opcional):** Caché distribuido para sesiones y datos frecuentes

**Servicios Externos:**

- **Servidor de Base de Datos MySQL:** Servidor dedicado externo con MySQL 8.0+ (no contenedorizado)
  - Separación física permite mayor rendimiento y capacidad de almacenamiento
  - Administración independiente de respaldos y alta disponibilidad
  - Acceso mediante red privada desde contenedores

**Beneficios de esta arquitectura híbrida:**

- **Portabilidad:** Los contenedores de aplicación se ejecutan consistentemente en cualquier entorno (desarrollo, staging, producción)
- **Aislamiento:** Cada servicio de aplicación opera independientemente sin conflictos de dependencias
- **Escalabilidad:** Contenedores web y API escalan horizontalmente sin afectar base de datos
- **Despliegue rápido:** Imágenes pre-construidas aceleran implementaciones y rollbacks de aplicaciones
- **Versionamiento:** Control preciso de versiones de dependencias por contenedor
- **Rendimiento de DB:** Base de datos dedicada optimizada sin overhead de contenedorización
- **Persistencia garantizada:** Datos críticos almacenados en servidor dedicado con estrategias de respaldo empresariales

<img width="1250" height="550" alt="1_09i6gCc0tBhSsXToKA7Cnw" src="https://github.com/user-attachments/assets/559ed4ce-956d-4aa6-a3a3-c60d3083837d" />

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

### Componentes de Despliegue

**Nodo 1: PC Cliente (<<pc client>>)**
- Usuario administrativo/Cliente accediendo vía navegador web
- Conexión mediante protocolo HTTPS al Servidor Web
- Navegadores soportados: Chrome, Firefox, Brave, Edge

**Nodo 2: Móvil Cliente (<<mobile device>>)**
- Aplicación móvil Flutter para Android
- Artefacto desplegado: `innovatech_app.apk` (<<executable>>)
- Conexión mediante protocolo HTTPS/REST al Servidor de Aplicaciones
- Descargable desde Google Play Store y Mediafire.

**Nodo 3: Servidor Web (<<web server>>)**
- Servidor web Apache o Nginx
- Hospeda aplicación web MVC CodeIgniter 4
- Artefacto ejecutable: Aplicación `Innovatech`
- Componentes internos:
  - MODELO (lógica de negocio)
  - VISTA HTML, CSS, JS, Bootstrap (presentación)
  - CONTROLADOR (coordinación)
  - Filters (seguridad y validaciones)
- Certificado SSL/TLS para comunicación HTTPS
- Sistema operativo: Ubuntu Server 22.04 LTS o superior
- Configuración de firewall y seguridad
- Conexiones:
  - Protocolo TCP/IP MySQL hacia Servidor de Base de Datos
  - Protocolo HTTPS/REST hacia API Factus
  - Protocolo HTTPS/REST hacia API PayU

**Nodo 4: Servidor de Aplicaciones (<<application server>>)**
- Servidor de Aplicaciones Node.js
- Artefacto ejecutable: `api-Innovatech`
- Componentes internos:
  - Express Router (enrutamiento de peticiones)
  - Middleware de autenticación (JWT)
  - Controladores (lógica de API)
  - Library (dependencias NPM)
- API RESTful para aplicación móvil
- CORS configurado para clientes permitidos
- Conexiones:
  - Protocolo TCP/IP MySQL hacia Servidor de Base de Datos
  - Protocolo HTTPS/REST hacia API Factus
  - Protocolo HTTPS/REST hacia API PayU

**Nodo 5: Servidor de Base de Datos (<<database server>>)**
- MySQL Server 8.0 o superior
- Base de datos: `innovatech_db` (<<Data Base>>)
- Tablas relacionales (esquema normalizado)
- Configuración de usuarios con privilegios mínimos
- Respaldos automatizados diarios
- Monitoreo de rendimiento
- Puerto: 3306
- Conexiones mediante protocolo TCP/IP MySQL desde:
  - Servidor Web
  - Servidor de Aplicaciones

**Nodo 6: Servicio Externo Factus (<<cloud service>>)**
- API de facturación electrónica conforme a normativas DIAN Colombia
- Protocolo: HTTPS/REST
- Funcionalidades:
  - Generación automática de facturas electrónicas
  - Emisión de notas crédito y débito
  - Validación y descarga de documentos PDF/XML
  - Gestión de rangos de numeración autorizados

**Nodo 7: Servicio Externo PayU (<<cloud service>>)**
- Pasarela de pagos segura
- Protocolo: HTTPS/REST
- Funcionalidades:
  - Procesamiento de pagos con tarjetas crédito/débito
  - Pagos en efectivo mediante convenios
  - Transferencias bancarias PSE
  - Tokenización de datos de tarjetas
  - Gestión de transacciones y reembolsos

### Protocolos de Comunicación

- **HTTPS**: Comunicación segura entre clientes (web y móvil) y servidores
- **HTTPS/REST**: Comunicación con servicios externos (Factus, PayU)
- **TCP/IP - MySQL**: Conexión a base de datos desde servidores
- **SSL/TLS**: Cifrado de todas las comunicaciones externas

### Seguridad y Configuración

- Certificados SSL/TLS en todos los servidores expuestos a internet
- Firewall configurado permitiendo únicamente puertos necesarios
- Autenticación JWT para API Backend
- Privilegios mínimos en base de datos
- Respaldos automáticos diarios de base de datos

#### Diagrama de Despliegue

<img width="1500" height="900" alt="Diagrama de Despliegue Innovatech drawio" src="https://github.com/user-attachments/assets/07a13c33-e769-46d0-afd7-fd587ce51279" />

### Arquitectura de Despliegue con Docker

**Servidor de Aplicaciones (Contenedores Docker):**
- Sistema Operativo: Ubuntu Server 22.04 LTS
- Docker Engine: 24.0+
- Docker Compose: 2.20+
- Red privada con acceso al servidor de base de datos

**Contenedores Docker:**

1. **Contenedor `innovatech-web`**
   - Imagen base: `php:8.0-apache` o `nginx:alpine + php:8.0-fpm`
   - Puerto expuesto: `80:80` o `443:443` (HTTPS)
   - Volúmenes:
     - `./app/web:/var/www/html` (código CodeIgniter)
     - `./uploads:/var/www/html/writable/uploads` (persistencia de archivos)
   - Variables de entorno:
     - `DB_HOST=192.168.1.50` (IP del servidor MySQL externo)
     - `DB_PORT=3306`
     - `DB_NAME=innovatech_db`
     - `DB_USER=${DB_USER}`
     - `DB_PASSWORD=${DB_PASSWORD}`
     - `API_URL=http://innovatech-api:3000`
   - Red: `innovatech-network` (bridge interna) + acceso externo a DB

2. **Contenedor `innovatech-api`**
   - Imagen base: `node:18-alpine`
   - Puerto expuesto: `3000:3000`
   - Volúmenes:
     - `./app/api:/usr/src/app` (código Node.js)
     - `./logs:/usr/src/app/logs` (persistencia de logs)
   - Variables de entorno:
     - `DB_HOST=192.168.1.50` (IP del servidor MySQL externo)
     - `DB_PORT=3306`
     - `DB_NAME=innovatech_db`
     - `DB_USER=${DB_USER}`
     - `DB_PASSWORD=${DB_PASSWORD}`
     - `JWT_SECRET=${JWT_SECRET}`
     - `NODE_ENV=production`
   - Red: `innovatech-network` + acceso externo a DB

**Servidor de Base de Datos (Externo):**

> [!IMPORTANT]
> El servidor de base de datos es un servidor físico o virtual dedicado, independiente de los contenedores Docker.

- **Ubicación:** Servidor dedicado (IP: 192.168.1.50 o dominio: db.innovatech.local)
- **Sistema Operativo:** Ubuntu Server 22.04 LTS o similar
- **DBMS:** MySQL 8.0+ instalado nativamente (no contenedorizado)
- **Almacenamiento:** Disco SSD dedicado con particiones separadas
- **Acceso:** Solo accesible desde red privada (firewall configurado)
- **Puertos:** 3306 (solo acepta conexiones desde IPs de contenedores)
- **Respaldos:** Sistema de respaldo automático independiente
- **Alta disponibilidad (opcional):** Replicación maestro-esclavo

**Configuración de Red:**

- **Red Docker interna:** `innovatech-network` (172.18.0.0/16)
  - Comunicación entre contenedores web y API
- **Red privada corporativa:** `192.168.1.0/24`
  - Acceso de contenedores al servidor MySQL externo
  - Configurar rutas en Docker para permitir acceso a red externa
- **Firewall del servidor MySQL:**
  - Permitir solo IPs del servidor Docker (ej: 192.168.1.100)
  - Bloquear acceso público a puerto 3306

**Diagrama de Comunicación:**

<img width="821" height="571" alt="Diagrama sin título drawio (10)" src="https://github.com/user-attachments/assets/c7d33c08-096d-4b1e-8427-bb16d9e1299e" />




#### Arquitectura de Componentes

### Componentes de la Aplicación Web (CodeIgniter 4)

#### 1. Estructura MVC

**Controladores (/app/Controllers):**

La aplicación implementa 50+ controladores especializados que gestionan diferentes módulos del sistema:

**Gestión de Productos e Inventario:**
- `ProductoController.php` - CRUD de productos tecnológicos
- `CategoriaController.php` - Gestión de categorías de productos
- `MarcaController.php` - Administración de marcas
- `ModelosController.php` - Gestión de modelos de productos
- `ColorController.php` - Administración de colores disponibles
- `SistemaOperativoController.php` - Gestión de sistemas operativos
- `EstadoProductoController.php` - Control de estados de productos
- `IngresoProductoController.php` - Registro de ingresos de mercancía
- `ProductosIngresoProductoController.php` - Relación productos-ingresos
- `OfertasController.php` - Gestión de ofertas y descuentos

**Gestión de Almacenamiento:**
- `AlmacenamientoController.php` - Control de ubicaciones de almacenamiento
- `AlmacenamientoAleatorioController.php` - Asignación aleatoria de ubicaciones

**Gestión de Ventas y Facturación:**
- `CarritoController.php` - Gestión del carrito de compras
- `Facturas.php` - Generación y administración de facturas
- `EstadoFacturaController.php` - Control de estados de facturas

**Gestión de Envíos y Logística:**
- `EnvioController.php` - Administración de envíos
- `EstadoEnvioController.php` - Control de estados de envío
- `CiudadController.php` - Gestión de ciudades de destino
- `DepartamentoController.php` - Administración de departamentos

**Gestión de Usuarios y Seguridad:**
- `UsuarioController.php` - CRUD de usuarios
- `AuthController.php` - Autenticación y autorización
- `PerfilController.php` - Gestión de perfiles de usuario
- `RolController.php` - Administración de roles
- `PermisosController.php` - Gestión de permisos
- `ModelosRolController.php` - Relación entre modelos y roles
- `PermisosModelosRolController.php` - Permisos por modelo y rol
- `EstadoUsuarioController.php` - Control de estados de usuarios
- `TipoDocumentoController.php` - Tipos de documentos de identidad

**PQRS (Peticiones, Quejas, Reclamos, Sugerencias):**
- `PqrsController.php` - Gestión completa de PQRS
- `TipoPqrsController.php` - Clasificación de tipos de PQRS
- `EstadoPqrsController.php` - Control de estados de PQRS

**Gestión de Proveedores:**
- `ProveedorController.php` - CRUD de proveedores
- `PedidoProveedorController.php` - Órdenes de compra a proveedores

**Otros Módulos:**
- `GarantiaController.php` - Gestión de garantías de productos
- `ResolucionController.php` - Resoluciones de facturación DIAN
- `DashboardController.php` - Panel de control administrativo
- `Home.php` - Controlador de página principal
- `ErrorController.php` - Manejo de errores personalizados
- `LoginTerminos.php` - Términos y condiciones de uso

**API y Servicios Externos:**
- `ApiController.php` - Endpoints API internos
- `ApiUserController.php` - API de gestión de usuarios
- `TestEmailController.php` - Pruebas de envío de correos

**Modelos (/app/Models):**

La capa de modelos encapsula toda la lógica de acceso a datos con 40+ modelos que representan las entidades del negocio:

**Modelos Principales:**
- `ProductosModel.php` - Lógica de negocio de productos
- `UsuarioModel.php` - Gestión de datos de usuarios
- `FacturaModel.php` - Procesamiento de facturas
- `FacturaCompraModel.php` - Facturas desde perspectiva del cliente
- `FacturaTemporalModel.php` - Facturas en proceso
- `CarritoModel.php` - Gestión del carrito de compras
- `PedidoModel.php` - Procesamiento de pedidos
- `EnvioModel.php` - Gestión de envíos y logística
- `PqrsModel.php` - Manejo de PQRS
- `ProveedorModel.php` - Datos de proveedores
- `GarantiaModel.php` - Información de garantías

**Modelos de Catálogos y Configuración:**
- `CategoriaModel.php`, `MarcaModel.php`, `ModelosModel.php`
- `ColorModel.php`, `SistemaOperativoModel.php`
- `EstadoProductoModel.php`, `EstadoUsuarioModel.php`, `EstadoFacturaModel.php`, `EstadoEnvioModel.php`, `EstadoPqrsModel.php`
- `TipoDocumentoModel.php`, `TipoPqrsModel.php`
- `CiudadModel.php`, `DepartamentoModel.php`

**Modelos de Seguridad:**
- `LoginModel.php` - Autenticación
- `TokenModel.php` - Gestión de tokens de sesión
- `ResetTokenModel.php` - Tokens de recuperación de contraseña
- `RolModel.php`, `PermisosModel.php`
- `ModelosRolModel.php`, `PermisosModelosRolModel.php`

**Modelos de Inventario:**
- `AlmacenamientoModel.php`, `AlmacenamientoAleatorioModel.php`
- `IngresoProductoModel.php`, `ProductosIngresoProductoModel.php`
- `SalidaProductoModel.php`

**Otros Modelos:**
- `OfertasModel.php` - Descuentos y promociones
- `ResolucionModel.php` - Resoluciones DIAN
- `PedidoProveedorModel.php` - Órdenes a proveedores
- `ProductosPedidoModel.php` - Detalle de productos en pedidos
- `ApiUserModel.php` - Usuarios de API

**Vistas (/app/Views):**

La capa de presentación está organizada en 40+ directorios temáticos con vistas HTML, CSS y JavaScript:

**Vistas Principales:**
- `/home` - Página principal del sitio
- `/dasboard` - Panel de control administrativo (responsive)
- `/auth` - Login, registro y recuperación de contraseña
- `/perfil` - Perfil de usuario

**Vistas de Gestión:**
- `/producto`, `/categoria`, `/marca`, `/modelos` - Gestión de productos
- `/usuario`, `/rol`, `/permisos` - Administración de usuarios
- `/facturas` - Facturación electrónica
- `/envio` - Gestión de envíos
- `/pqrs` - Sistema de PQRS
- `/proveedor`, `/pedidoproveedor` - Gestión de proveedores
- `/garantia` - Administración de garantías
- `/oferta` - Gestión de ofertas

**Vistas de Catálogos:**
- `/color`, `/sistemaoperativo`, `/tipodocumento`, `/tipopqrs`
- `/estadoproducto`, `/estadousuario`, `/estadofactura`, `/estadoenvio`, `/estadopqrs`
- `/ciudad`, `/departamento`

**Vistas de Inventario:**
- `/almacenamiento`, `/almacenamientoaleatorio`
- `/ingresoproducto`, `/ProductosIngresoProducto`

**Vistas de Soporte:**
- `/compras` - Historial de compras del cliente
- `/errors` - Páginas de error personalizadas
- `/footer` - Pie de página
- `/nav` - Navegación principal (responsive)
- `/partials` - Componentes reutilizables
- `/preload` - Pantalla de carga
- `/preguntas frecuentes` - FAQ
- `/terminos y condiciones` - Términos legales

**Vistas Especializadas:**
- `/apiuser` - Gestión de usuarios API
- `/modelos`, `/modelosrol`, `/modelosrolpermisos` - Sistema de permisos avanzado
- `/resolucion` - Resoluciones DIAN

**Assets (/app/Views/assets):**
- CSS, JavaScript, imágenes y recursos estáticos
- Diseño responsive con Bootstrap
- Optimización para dispositivos móviles

#### 2. Componentes Adicionales

**Authentication & Security:**
- Sistema de autenticación basado en sesiones de CodeIgniter 4
- Gestión de roles y permisos granulares mediante `ModelosRolController` y `PermisosController`
- Tokens de sesión y recuperación de contraseña mediante `TokenModel` y `ResetTokenModel`
- Filtros de autorización para proteger rutas administrativas

**Validation:**
- Validación de datos de entrada en todos los formularios
- Reglas de validación personalizadas en modelos
- Mensajes de error contextualizados en español

**API Client - Integraciones Externas:**
- Cliente HTTP para integración con **API Factus** (facturación electrónica DIAN)
- Cliente HTTP para integración con **API PayU** (pasarela de pagos)
- Gestión de respuestas y manejo de errores de servicios externos
- Implementado en controladores de facturación y carrito

**File Upload:**
- Manejo de carga de imágenes de productos mediante `ProductoController`
- Validación de tipos de archivo y tamaños
- Almacenamiento organizado en directorio `/writable/uploads`

**Report Generator:**
- Generación de reportes de ventas y análisis
- Dashboard con métricas en tiempo real mediante `DashboardController`
- Visualización de indicadores de gestión (KPIs)

**Email Service:**
- Envío de notificaciones por correo electrónico
- Confirmaciones de pedidos y facturas
- Recuperación de contraseñas
- Implementado mediante `TestEmailController` y configuración SMTP

**Shopping Cart:**
- Sistema de carrito de compras completo mediante `CarritoController`
- Gestión de sesión de carrito
- Cálculo de totales, descuentos y ofertas
- Integración con sistema de facturación

**PQRS Management:**
- Sistema completo de gestión de PQRS
- Clasificación por tipos y estados
- Seguimiento y resolución de casos
- Notificaciones automáticas

**Inventory Control:**
- Control de ubicaciones de almacenamiento (fijo y aleatorio)
- Registro de ingresos y salidas de productos
- Alertas de stock mínimo
- Trazabilidad completa de movimientos

**2. Componentes Adicionales:**
- **Authentication:** Manejo de sesiones y autenticación
- **Validation:** Validación de datos de entrada
- **API Client:** Cliente HTTP para integración con Factus y PayU
- **File Upload:** Manejo de carga de imágenes de productos
- **Report Generator:** Generación de reportes en PDF/Excel

### Componentes de la API Backend (Node.js)

#### 1. Estructura de Servicios

**Rutas (/src/routes):**

La API implementa 25+ archivos de rutas que definen los endpoints RESTful del sistema:

**Rutas de Gestión de Productos:**
- `productos.routes.js` - CRUD completo de productos tecnológicos
- `categoria.routes.js` - Gestión de categorías
- `marca.routes.js` - Administración de marcas
- `modelos.routes.js` - Gestión de modelos de productos
- `color.routes.js` - Administración de colores
- `ram.routes.js` - Gestión de especificaciones de RAM
- `so.routes.js` - Sistemas operativos disponibles
- `estadoProducto.routes.js` - Estados de productos
- `ofertas.routes.js` - Ofertas y descuentos
- `garantia.routes.js` - Gestión de garantías

**Rutas de Gestión de Usuarios:**
- `usuario.routes.js` - CRUD de usuarios clientes
- `apiUser.routes.js` - Autenticación y gestión de usuarios API
- `rol.routes.js` - Administración de roles
- `permisos.routes.js` - Gestión de permisos
- `modelosRol.routes.js` - Relación modelos-roles
- `permisosModelosRol.routes.js` - Permisos granulares por modelo y rol
- `estadoUsuario.routes.js` - Estados de usuarios
- `tipoDocumento.routes.js` - Tipos de documentos de identidad

**Rutas de Operaciones Comerciales:**
- `pqrs.routes.js` - Gestión de PQRS (Peticiones, Quejas, Reclamos, Sugerencias)
- `estadoPqrs.routes.js` - Estados de PQRS
- `tipoPqrs.routes.js` - Tipos de PQRS

**Rutas de Configuración y Catálogos:**
- `ciudad.routes.js` - Gestión de ciudades
- `almacenamiento.routes.js` - Control de almacenamiento
- `resolucion.routes.js` - Resoluciones DIAN

**Controladores (/src/controllers):**

La API implementa 26+ controladores que procesan la lógica de negocio de cada endpoint:

**Controladores Principales:**
- `productos.controller.js` - Lógica de gestión de productos
- `usuario.controller.js` - Operaciones de usuarios clientes
- `apiUser.controller.js` - Autenticación y registro de usuarios
- `pqrs.controller.js` - Procesamiento de PQRS
- `pago.controller.js` - Procesamiento de pagos (integración PayU)

**Controladores de Catálogos:**
- `categoria.controller.js`, `marca.controller.js`, `modelos.controller.js`
- `color.controller.js`, `ram.controller.js`, `so.controller.js`
- `garantia.controller.js`, `ofertas.controller.js`
- `estadoProducto.controller.js`, `estadoPqrs.controller.js`, `estadoUsuario.controller.js`
- `tipoDocumento.controller.js`, `tipoPqrs.controller.js`

**Controladores de Seguridad y Permisos:**
- `rol.controller.js` - Gestión de roles de usuario
- `permisos.controller.js` - Administración de permisos
- `modelosRol.controller.js` - Relación entre modelos y roles
- `permisosModelosRol.controller.js` - Permisos específicos por modelo y rol

**Controladores de Configuración:**
- `ciudad.controller.js` - Gestión de ciudades de entrega
- `almacenamiento.controller.js` - Control de ubicaciones de almacenamiento
- `resolucion.controller.js` - Resoluciones de facturación DIAN

**Middleware (/src/middleware):**

Componentes de middleware para procesamiento transversal de peticiones:

- `authMiddleware.js` - Autenticación mediante tokens JWT, verificación de usuarios y validación de permisos

**Library (/src/library):**

Utilidades y funciones auxiliares reutilizables:

- `appBcrypt.js` - Funciones de encriptación y comparación de contraseñas mediante bcrypt para seguridad de credenciales

**Configuración (/src/config/db):**

Archivos de configuración del sistema:

- Configuración de conexión a base de datos MySQL
- Parámetros de conexión, pool de conexiones y opciones de Sequelize ORM

**Aplicación Principal (/src/app):**

Archivo principal de la aplicación Express:

- Configuración del servidor Express
- Importación y registro de todas las rutas
- Configuración de middleware global (CORS, body-parser, helmet)
- Manejo de errores centralizado
- Inicialización de servicios

#### 3. Características Principales de la API

**Arquitectura RESTful:**
- Endpoints organizados por recursos (productos, usuarios, PQRS)
- Uso adecuado de métodos HTTP (GET, POST, PUT, DELETE)
- Respuestas JSON estructuradas con códigos de estado HTTP apropiados

**Autenticación y Autorización:**
- Sistema de autenticación basado en JWT
- Middleware de autorización que valida tokens en rutas protegidas
- Control de acceso basado en roles y permisos granulares

**Validación de Datos:**
- Validación exhaustiva de entrada en todos los endpoints
- Mensajes de error descriptivos y contextualizados
- Prevención de inyecciones SQL y XSS

**Integración con Servicios Externos:**
- **API Factus:** Generación automática de facturas electrónicas DIAN
- **API PayU:** Procesamiento seguro de pagos (implementado en `pago.controller.js`)
- Manejo de errores y reintentos en comunicaciones externas

**Gestión de Errores:**
- Middleware centralizado de manejo de errores
- Logs detallados de excepciones
- Respuestas de error consistentes para el cliente móvil

**Seguridad:**
- Headers HTTP seguros mediante Helmet
- Encriptación de contraseñas con bcrypt (salt rounds configurables)
- Protección contra ataques de fuerza bruta
- Validación de tokens JWT en cada petición protegida
- CORS configurado para orígenes específicos

**Optimización de Consultas:**
- Uso de Sequelize ORM para consultas eficientes
- Eager loading para reducir consultas N+1
- Índices en base de datos para consultas frecuentes

**Escalabilidad:**
- Arquitectura modular con separación de responsabilidades
- Pool de conexiones a base de datos configurable
- Preparada para despliegue horizontal con balanceadores de carga
- Stateless mediante JWT (sin sesiones en servidor)

### Componentes de la Aplicación Móvil (Flutter)

#### 1. Estructura de la Aplicación

La aplicación móvil Flutter implementa una arquitectura organizada por capas funcionales:

**Modelos de Datos (/lib/models):**

Representaciones de las entidades del negocio con serialización JSON:

- `producto_model.dart` - Modelo de productos tecnológicos con atributos (nombre, precio, descripción, imágenes, especificaciones técnicas)
- `usuario_model.dart` - Modelo de usuarios clientes con datos personales y credenciales
- `categoria_model.dart` - Categorías de productos para organización y filtrado
- `oferta_model.dart` - Ofertas y descuentos aplicables a productos
- `pqrs_model.dart` - Peticiones, Quejas, Reclamos y Sugerencias de clientes
- `cart_model.dart` - Modelo del carrito de compras con gestión de productos seleccionados
- `ciudad_model.dart` - Ciudades disponibles para envío
- `tipo_documento_model.dart` - Tipos de documentos de identidad (CC, CE, Pasaporte)

Cada modelo implementa:
- Métodos `fromJson()` para deserialización de respuestas API
- Métodos `toJson()` para serialización de peticiones
- Propiedades con tipos de datos específicos de Dart
- Validaciones básicas de datos

**Pantallas (/lib/screens):**

La aplicación implementa 14 pantallas principales que cubren toda la experiencia del usuario:

**Autenticación:**
- `splash_screen.dart` - Pantalla de carga inicial con branding de Innovatech
- `login_screen.dart` - Inicio de sesión de usuarios con validación
- `registerscreen.dart` - Registro de nuevos clientes con captura de datos completos
- `change_password_screen.dart` - Cambio de contraseña para usuarios autenticados
- `reset_password_screen.dart` - Recuperación de contraseña por correo electrónico

**Navegación Principal:**
- `home_screen.dart` - Pantalla principal con catálogo de productos, ofertas destacadas y categorías
- `busqueda_screen.dart` - Búsqueda y filtrado avanzado de productos por nombre, categoría, precio
- `product_detail_screen.dart` - Detalle completo de producto con especificaciones, imágenes, precio y botón de compra
- `cart_screen.dart` - Carrito de compras con resumen de productos, cantidades y totales

**Funcionalidades del Usuario:**
- `profile_screen.dart` - Perfil del usuario con datos personales y opciones de cuenta
- `notifications_screen.dart` - Centro de notificaciones sobre pedidos, ofertas y actualizaciones
- `pqrsscreens.dart` - Gestión completa de PQRS con formulario de creación y seguimiento de casos
- `settings_screen.dart` - Configuración de la aplicación (tema, notificaciones, privacidad)
- `about_screen.dart` - Información sobre Innovatech, contacto y términos de servicio

**Servicios (/lib/services):**

Capa de servicios que encapsula la comunicación con el backend y lógica de negocio:

**Servicios de API:**
- `api_service.dart` - Cliente HTTP genérico para comunicación con API REST Node.js, manejo de peticiones, respuestas y errores HTTP
- `base_url.dart` - Configuración de URL base del API backend y constantes de endpoints

**Servicios de Dominio:**
- `auth_service.dart` - Gestión de autenticación (login, registro, logout, recuperación de contraseña), manejo de tokens JWT y persistencia de sesión
- `producto.dart` - Operaciones CRUD de productos, búsqueda, filtrado y obtención de detalles
- `oferta_service.dart` - Consulta de ofertas activas y aplicación de descuentos
- `pqrs_service.dart` - Creación y gestión de PQRS, consulta de estado y respuestas
- `cart_service.dart` - Gestión del carrito de compras (agregar, eliminar, actualizar cantidades, calcular totales)

**Utilidades:**
- `user_helper.dart` - Funciones auxiliares para gestión de datos de usuario, almacenamiento local con SharedPreferences

**Widgets Reutilizables (/lib/widgets):**

Componentes de UI modulares y reutilizables:

**Navegación:**
- `appbar.dart` - Barra de aplicación personalizada con logo, título, búsqueda y acciones
- `bottom_navbar.dart` - Barra de navegación inferior con iconos de Home, Búsqueda, Carrito y Perfil
- `custom_drawer.dart` - Menú lateral deslizable con opciones de navegación y configuración

**Componentes de Producto:**
- `productos_carrusel.dart` - Carrusel horizontal de productos con scroll
- `ofertas_carousel.dart` - Carrusel de ofertas destacadas con imágenes y descuentos
- `category_title.dart` - Título de categoría estilizado para secciones

**Carpeta de Detalle de Producto:**
- `/product_detail/` - Componentes especializados para pantalla de detalle (galería de imágenes, especificaciones, botones de acción)

**Formularios:**
- `custom_text_field.dart` - Campo de texto personalizado con validación, estilos consistentes e iconos
- `registerwidget.dart` - Formulario completo de registro con validaciones
- `pqrswidget.dart` - Formulario de creación de PQRS con clasificación por tipo

**Punto de Entrada (main.dart):**

Archivo principal que inicializa la aplicación:

- Configuración de MaterialApp con tema personalizado de Innovatech
- Definición de rutas nombradas para navegación
- Inicialización de providers para gestión de estado
- Configuración de splash screen como pantalla inicial
- Configuración de tema claro/oscuro
- Gestión de persistencia de sesión al iniciar

#### 2. Tecnologías y Paquetes Principales

**Flutter Framework:**
- SDK multiplataforma para desarrollo nativo Android (actualmente implementado)
- Widgets Material Design para interfaz consistente
- Hot reload para desarrollo ágil

**HTTP Client:**
- Paquete `http` o `dio` para comunicación con API REST Node.js
- Serialización/deserialización JSON automática
- Manejo de timeouts y reintentos

**Gestión de Estado:**
- Provider o Riverpod para state management reactivo
- Separación entre estado de UI y lógica de negocio
- Actualización eficiente de widgets

**Almacenamiento Local:**
- `shared_preferences` para persistencia de configuración y tokens
- Almacenamiento de sesión de usuario
- Caché de datos frecuentes

**Navegación:**
- Sistema de rutas nombradas de Flutter
- Navegación con argumentos entre pantallas
- Stack de navegación para back navigation

**UI/UX:**
- Widgets personalizados con diseño consistente
- Animaciones y transiciones fluidas
- Responsividad para diferentes tamaños de pantalla
- Soporte para temas claro/oscuro

**Manejo de Imágenes:**
- `cached_network_image` para carga eficiente de imágenes desde API
- Placeholders durante carga
- Caché automático de imágenes

**Validación de Formularios:**
- Validadores personalizados en campos de texto
- Mensajes de error contextualizados
- Validación en tiempo real

#### 3. Funcionalidades Principales Implementadas

**Autenticación y Registro:**
- Login seguro con validación de credenciales
- Registro de nuevos usuarios con captura completa de datos
- Recuperación de contraseña mediante correo electrónico
- Cambio de contraseña para usuarios autenticados
- Persistencia de sesión con tokens JWT

**Catálogo de Productos:**
- Visualización de productos con imágenes, nombres y precios
- Detalle completo de producto con especificaciones técnicas
- Carruseles de productos destacados y ofertas
- Sistema de categorías para organización

**Búsqueda y Filtrado:**
- Búsqueda de productos por nombre
- Filtrado por categorías
- Filtrado por rango de precios
- Ordenamiento (precio, popularidad, nuevos)

**Carrito de Compras:**
- Agregar productos al carrito
- Modificar cantidades de productos
- Eliminar productos del carrito
- Cálculo automático de totales y subtotales
- Persistencia del carrito entre sesiones

**Gestión de PQRS:**
- Formulario de creación de PQRS
- Clasificación por tipo (Petición, Queja, Reclamo, Sugerencia)
- Adjuntar descripciones detalladas
- Seguimiento de estado de PQRS
- Consulta de respuestas

**Perfil de Usuario:**
- Visualización de datos personales
- Edición de información de perfil
- Gestión de configuración de cuenta
- Historial de compras (en desarrollo)

**Sistema de Notificaciones:**
- Centro de notificaciones integrado
- Alertas sobre estados de pedidos
- Notificaciones de ofertas especiales
- Respuestas a PQRS

**Configuración:**
- Ajustes de tema (claro/oscuro)
- Preferencias de notificaciones
- Información de la aplicación
- Términos y condiciones

**Experiencia de Usuario:**
- Splash screen con animación de carga
- Navegación intuitiva con bottom navbar y drawer
- Diseño responsive adaptable
- Transiciones suaves entre pantallas
- Feedback visual en acciones (loading, errores, éxito)

### Dependencias y Tecnologías del Sistema

#### Aplicación Web MVC (CodeIgniter 4)

**Framework y Lenguaje:**
- **PHP 7.4+** - Lenguaje de programación del lado del servidor
- **CodeIgniter 4** - Framework MVC para desarrollo web rápido y estructurado

**Frontend:**
- **HTML5, CSS3** - Estructura y estilos de páginas web
- **JavaScript (ES6+)** - Interactividad del lado del cliente
- **Bootstrap 5** - Framework CSS para diseño responsive
- **jQuery** - Manipulación DOM y AJAX
- **Font Awesome** - Iconografía

**Base de Datos:**
- **MySQL 8.0+** - Sistema de gestión de base de datos relacional
- **MySQLi/PDO** - Drivers de conexión a base de datos

**Servicios Externos:**
- **API Factus** - Integración para facturación electrónica DIAN
- **API PayU** - Pasarela de pagos
- **SMTP (PHPMailer)** - Envío de correos electrónicos

**Seguridad:**
- **bcrypt** - Encriptación de contraseñas
- **CSRF Protection** - Protección contra ataques Cross-Site Request Forgery (integrado en CodeIgniter)
- **XSS Filtering** - Filtrado de Cross-Site Scripting

**Utilidades:**
- **Composer** - Gestor de dependencias PHP
- **GuzzleHTTP** - Cliente HTTP para consumo de APIs externas

#### API Backend (Node.js)

**Entorno y Framework:**
- **Node.js 16+** - Entorno de ejecución JavaScript del lado del servidor
- **Express.js 4.x** - Framework web minimalista y flexible

**ORM y Base de Datos:**
- **Sequelize** - ORM para MySQL con soporte de migraciones y relaciones
- **mysql2** - Driver nativo de MySQL para Node.js

**Autenticación y Seguridad:**
- **jsonwebtoken (JWT)** - Generación y verificación de tokens de autenticación
- **bcrypt** - Encriptación segura de contraseñas con salt
- **helmet** - Protección de headers HTTP contra vulnerabilidades comunes
- **cors** - Configuración de Cross-Origin Resource Sharing
- **express-validator** - Validación y sanitización de datos de entrada

**Cliente HTTP:**
- **axios** - Cliente HTTP para integración con APIs externas (Factus, PayU)

**Utilidades:**
- **dotenv** - Gestión de variables de entorno
- **body-parser** - Parseo de cuerpos de peticiones HTTP
- **morgan** - Logger de peticiones HTTP
- **winston** - Sistema avanzado de logging
- **nodemon** - Reinicio automático del servidor en desarrollo
- **pm2** - Gestor de procesos para producción

**Servicios Externos:**
- **API Factus Colombia** - Facturación electrónica DIAN
- **API PayU Colombia** - Procesamiento de pagos

#### Aplicación Móvil (Flutter)

**Framework:**
- **Flutter SDK 3.x** - Framework de desarrollo multiplataforma
- **Dart 3.x** - Lenguaje de programación

**Gestión de Estado:**
- **provider** - Patrón de gestión de estado simple y eficiente
- **riverpod** (alternativa) - Versión mejorada de Provider con tipado fuerte

**Networking:**
- **http** - Cliente HTTP para comunicación con API REST
- **dio** (alternativa) - Cliente HTTP avanzado con interceptores y manejo de errores

**Almacenamiento Local:**
- **shared_preferences** - Almacenamiento de configuración y datos simples
- **flutter_secure_storage** - Almacenamiento seguro de tokens y credenciales

**UI/UX:**
- **cached_network_image** - Caché inteligente de imágenes desde red
- **flutter_svg** - Soporte para imágenes vectoriales SVG
- **carousel_slider** - Carruseles de imágenes y productos
- **shimmer** - Efectos de carga skeleton

**Navegación:**
- **go_router** (recomendado) - Sistema de navegación declarativa
- **Flutter Navigator 2.0** - Sistema de navegación nativo

**Validación:**
- **flutter_form_builder** - Construcción y validación de formularios
- **email_validator** - Validación de correos electrónicos

**Notificaciones:**
- **firebase_messaging** - Notificaciones push (Firebase Cloud Messaging)
- **flutter_local_notifications** - Notificaciones locales

**Utilidades:**
- **intl** - Internacionalización y formateo de fechas/números
- **logger** - Sistema de logging para debugging
- **connectivity_plus** - Detección de conectividad de red
- **image_picker** - Selección de imágenes desde cámara/galería (para PQRS)

**Dependencias de Desarrollo:**
- **flutter_launcher_icons** - Generación de iconos de aplicación
- **flutter_native_splash** - Configuración de splash screen
- **lint** - Reglas de linting para código limpio

#### Servidor Web

**Servidor HTTP:**
- **Apache 2.4+** - Servidor web para aplicación CodeIgniter 4
- **Nginx** (alternativa) - Servidor web de alto rendimiento

**SSL/TLS:**
- **Let's Encrypt** - Certificados SSL gratuitos
- **Certbot** - Cliente de gestión de certificados

**Servidor de Aplicaciones:**
- **PM2** - Gestor de procesos Node.js para API Backend
- **Node.js Runtime** - Entorno de ejecución

## Base de Datos

**Sistema de Gestión:**
- **MySQL 8.0+** - Base de datos relacional centralizada

**Herramientas:**
- **phpMyAdmin** - Administración web de MySQL
- **MySQL Workbench** - Herramienta de diseño y administración

#### Infraestructura y DevOps

**Sistema Operativo:**
- **Ubuntu Server 22.04 LTS** - Sistema operativo de servidores

**Control de Versiones:**
- **Git** - Sistema de control de versiones
- **GitHub** - Repositorio remoto y colaboración

**Monitoreo:**
- **PM2 Monitor** - Monitoreo de aplicación Node.js
- **MySQL Monitoring** - Monitoreo de rendimiento de base de datos

**Seguridad:**
- **UFW (Uncomplicated Firewall)** - Firewall de Ubuntu
- **Fail2Ban** - Protección contra ataques de fuerza bruta

#### Modelo de Datos 

- [Modelo De datos Innovatech.pdf](https://github.com/user-attachments/files/23242646/Modelo.De.datos.Innovatech.pdf)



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
---

### 5.4. Requisitos de Calidad

La arquitectura propuesta para Innovatech ha sido diseñada considerando rigurosos atributos de calidad no funcionales que garantizan un sistema robusto, seguro y escalable. Estos requisitos establecen los estándares mínimos que el sistema debe cumplir para proporcionar una experiencia confiable tanto a usuarios administrativos como a clientes finales, asegurando la protección de datos sensibles, el rendimiento óptimo bajo carga, la disponibilidad continua del servicio y la capacidad de evolucionar según las necesidades futuras del negocio.

#### Seguridad

El sistema implementa una arquitectura de seguridad multicapa que protege los datos sensibles de clientes, transacciones comerciales y operaciones administrativas mediante mecanismos de autenticación robustos y cifrado de extremo a extremo. La autenticación se basa en tokens JWT (JSON Web Tokens) con expiración configurable de una hora por defecto, complementados con refresh tokens que permiten renovar sesiones sin solicitar credenciales nuevamente, mientras que el control de acceso basado en roles (RBAC) garantiza que cada usuario solo pueda ejecutar operaciones correspondientes a sus permisos asignados.

Las contraseñas de usuarios se encriptan mediante el algoritmo bcrypt con 10 salt rounds, y todas las comunicaciones entre clientes y servidores se cifran mediante SSL/TLS utilizando protocolo HTTPS, eliminando la posibilidad de interceptación de datos en tránsito. Para proteger la información financiera de los clientes, el sistema delega completamente la tokenización y almacenamiento de datos de tarjetas a la pasarela PayU, cumpliendo con estándares PCI-DSS sin almacenar información sensible localmente.

La API REST implementa rate limiting con un máximo de 100 peticiones por minuto por dirección IP para prevenir ataques de denegación de servicio (DDoS), mientras que la configuración CORS restringe el acceso únicamente a dominios autorizados. Adicionalmente, el sistema aplica sanitización exhaustiva de todas las entradas de usuario para prevenir inyecciones SQL, validación y escape de datos para evitar ataques XSS (Cross-Site Scripting), y protección CSRF mediante tokens únicos en todos los formularios web.

Para garantizar trazabilidad y detección de anomalías, se registran todas las operaciones críticas incluyendo inicios de sesión, modificaciones de inventario, transacciones comerciales y cambios en datos sensibles, generando logs centralizados que permiten auditorías completas y detección temprana de intentos de acceso no autorizado.

**Rendimiento y Escalabilidad:**

La arquitectura del sistema ha sido optimizada para proporcionar tiempos de respuesta rápidos y capacidad de crecimiento horizontal conforme aumenta la demanda de usuarios y transacciones comerciales. La base de datos MySQL implementa índices estratégicos en columnas de búsqueda frecuente, consultas optimizadas con joins eficientes que minimizan operaciones costosas, y paginación en todos los listados grandes para reducir transferencia de datos innecesarios.

La arquitectura de tres niveles (presentación, lógica de negocio, datos) permite escalar cada capa de forma independiente según las necesidades específicas, mientras que el diseño stateless de la API REST facilita el balanceo de carga distribuyendo peticiones entre múltiples instancias de servidores sin problemas de sincronización de sesiones. El backend Node.js aprovecha el modelo de operaciones no bloqueantes mediante async/await, procesando múltiples peticiones concurrentes sin esperas innecesarias, y comprime todas las respuestas HTTP mediante gzip reduciendo el ancho de banda utilizado.

La aplicación móvil Flutter implementa caché inteligente de imágenes de productos reduciendo descargas repetitivas, base de datos local SQLite que permite operación offline con sincronización posterior, lazy loading en listas largas que carga contenido progresivamente solo cuando el usuario lo necesita, y compresión automática de imágenes antes de subirlas al servidor.

El sistema establece métricas de rendimiento objetivo que incluyen tiempos de respuesta API inferiores a 200 milisegundos en promedio, carga completa de páginas web en menos de 3 segundos, disponibilidad garantizada del 99.5% uptime anual, capacidad de soportar 1000 usuarios concurrentes activos simultáneamente, y procesamiento completo de transacciones de pago en menos de 5 segundos desde confirmación hasta generación de factura electrónica.

**Disponibilidad:**

El sistema garantiza disponibilidad continua mediante estrategias de monitoreo proactivo, respaldos automatizados y planes de recuperación documentados que minimizan el impacto de fallos técnicos. Se implementa monitoreo continuo mediante herramientas de uptime monitoring que verifican constantemente la disponibilidad de todos los servicios, enviando alertas automáticas por correo electrónico ante cualquier caída o degradación del servicio que permita respuesta inmediata.

La estrategia de respaldos automatizados incluye copias completas diarias de la base de datos con retención de 30 días que permiten recuperar el sistema a cualquier punto en el último mes, respaldos incrementales cada 6 horas que capturan únicamente los cambios recientes optimizando espacio de almacenamiento, versionamiento completo del código fuente mediante Git que facilita rollback a versiones estables anteriores, y almacenamiento de todos los respaldos en ubicaciones externas geográficamente separadas para protección contra desastres físicos.

El sistema establece procesos documentados de recuperación ante desastres que especifican paso a paso las acciones necesarias para restaurar el servicio completo en el menor tiempo posible, incluyendo pruebas periódicas de restauración que validan la integridad de los respaldos y la efectividad de los procedimientos. Todo mantenimiento planificado del sistema se programa cuidadosamente en horarios de baja demanda, típicamente durante las madrugadas o días con menor actividad comercial, notificando con anticipación a los usuarios sobre ventanas de mantenimiento para minimizar interrupciones en las operaciones del negocio.

Para implementaciones futuras se recomienda incorporar redundancia mediante servidores duplicados con balanceo automático de carga, réplicas de base de datos en configuración maestro-esclavo que separan operaciones de escritura y lectura, failover automático que detecta caídas y transfiere tráfico a servidores de respaldo sin intervención manual, y distribución geográfica en múltiples zonas de disponibilidad que protege contra fallos regionales de infraestructura cloud.

**Mantenibilidad:**

El código del sistema se ha desarrollado siguiendo principios de ingeniería de software que facilitan su evolución, depuración y mantenimiento a largo plazo por equipos de desarrollo. Se aplican estándares de codificación consistentes en todos los componentes del sistema que incluyen nomenclatura descriptiva de variables, funciones y clases que revela claramente su propósito, comentarios explicativos en secciones de código complejo que documentan decisiones técnicas y algoritmos no evidentes, aplicación rigurosa de principios SOLID que promueven código modular, cohesivo y débilmente acoplado, y documentación completa de la API REST mediante especificación Swagger/OpenAPI que facilita integración con sistemas externos y testing automatizado.

El control de versiones mediante Git estructura el desarrollo en ramas claramente diferenciadas: una rama de desarrollo para integración continua de nuevas características, una rama de staging para validaciones previas a producción con datos similares al entorno real, y una rama de producción protegida que contiene únicamente código estable desplegado en el ambiente productivo. El proyecto adopta versionamiento semántico (SemVer) para comunicar claramente el impacto de cada actualización mediante números de versión mayor.menor.parche, complementado con un changelog detallado que documenta cronológicamente todas las modificaciones, nuevas características, correcciones de errores y cambios incompatibles con versiones anteriores.

La calidad del código se garantiza mediante pruebas unitarias en componentes críticos que validan comportamiento esperado de forma aislada, pruebas de integración que verifican comunicación correcta entre módulos del sistema, pruebas de interfaz de usuario que simulan interacciones reales de usuarios finales, pruebas de carga que evalúan rendimiento bajo volúmenes de tráfico proyectados, y ambiente completo de staging que replica el entorno productivo para validaciones previas al despliegue.

El monitoreo continuo se implementa mediante sistema de logs centralizado que consolida registros de todos los componentes utilizando herramientas como Winston y Morgan, establece niveles jerárquicos de severidad (ERROR para fallos críticos, WARN para situaciones anormales que no detienen operación, INFO para eventos relevantes del sistema, DEBUG para información detallada de depuración), y permite configurar dashboards visuales opcionales mediante Grafana o Prometheus para seguimiento en tiempo real de métricas del sistema, complementados con alertas configurables que notifican automáticamente a administradores por correo o SMS cuando se detectan condiciones anormales.

La arquitectura modular con componentes desacoplados facilita agregar nuevas funcionalidades sin modificar código existente, permite reemplazar módulos individuales sin afectar el resto del sistema, y simplifica la distribución de trabajo entre equipos de desarrollo que pueden trabajar paralelamente en diferentes módulos con mínimas dependencias.

**Usabilidad:**

El sistema prioriza la experiencia del usuario mediante interfaces intuitivas, flujos de trabajo simplificados y retroalimentación constante que minimizan la curva de aprendizaje y maximizan la productividad. La aplicación web y móvil implementan diseño responsive que adapta automáticamente el layout a diferentes tamaños de pantalla desde smartphones hasta monitores de escritorio, navegación consistente con menús claramente estructurados que permiten acceder a cualquier funcionalidad en máximo tres clics desde la página principal, mensajes de error descriptivos y accionables que explican claramente qué salió mal y cómo corregirlo evitando frustración del usuario, retroalimentación visual inmediata de todas las acciones mediante spinners durante operaciones en curso y notificaciones de éxito o error tras completar acciones.

El sistema considera aspectos básicos de accesibilidad incluyendo contraste suficiente entre texto y fondo para legibilidad adecuada, tamaños de fuente configurables que acomodan preferencias de usuarios con dificultades visuales, y estructura semántica HTML que facilita navegación mediante tecnologías asistivas. Los flujos de trabajo para tareas comunes se han simplificado eliminando pasos innecesarios, el sistema implementa búsquedas con autocompletado que sugiere resultados mientras el usuario escribe reduciendo tiempo de localización de productos o información, todas las operaciones críticas como eliminaciones o confirmaciones de compra requieren confirmación explícita mediante diálogos que previenen acciones accidentales.

Cuando es técnicamente posible el sistema proporciona funcionalidad de deshacer cambios recientes permitiendo recuperarse de errores sin consecuencias permanentes. La ayuda contextual integrada mediante tooltips informativos aparece al posicionar el cursor sobre elementos de interfaz complejos, proporcionando orientación justo en el momento y lugar donde el usuario la necesita sin requerir consultar manuales extensos.

Para optimizar el rendimiento percibido y evitar que usuarios abandonen operaciones pensando que el sistema no responde, se muestran loaders animados durante todas las operaciones largas que requieren procesamiento de servidor, indicadores de progreso con porcentajes en operaciones que pueden estimarse como subidas de archivos o procesamiento de lotes, carga progresiva de contenido que renderiza primero elementos visibles y continúa cargando contenido adicional conforme el usuario navega, e interacciones inmediatas que responden instantáneamente a acciones del usuario antes de confirmar con el servidor, proporcionando sensación de fluidez y rendimiento superior.

**Portabilidad:**

El sistema ha sido diseñado con tecnologías multiplataforma que maximizan la flexibilidad de despliegue y minimizan la dependencia de proveedores o infraestructuras específicas. La aplicación web funciona correctamente en todos los navegadores modernos incluyendo Google Chrome 90+, Mozilla Firefox 88+, Safari 14+ y Microsoft Edge 90+ sin requerir plugins o extensiones adicionales gracias al uso de estándares web universales como HTML5, CSS3 y JavaScript ES6+.

La aplicación móvil desarrollada en Flutter compila a código nativo tanto para Android como para iOS desde una única base de código Dart, eliminando la necesidad de mantener aplicaciones separadas para cada plataforma móvil y garantizando consistencia visual y funcional en ambos ecosistemas, mientras adapta automáticamente la interfaz a diferentes tamaños de pantalla desde smartphones compactos hasta tablets de gran formato.

El backend Node.js es inherentemente multiplataforma ejecutándose sin modificaciones en sistemas operativos Linux, Windows y macOS, facilitando que desarrolladores trabajen en sus entornos preferidos y permitiendo flexibilidad en la selección de infraestructura de producción. La base de datos MySQL está disponible oficialmente para todas las plataformas principales garantizando portabilidad de datos, y el sistema puede opcionalmente contenedorizarse mediante Docker empaquetando aplicación y dependencias en imágenes portátiles que se ejecutan consistentemente en cualquier entorno con motor Docker instalado.

Esta arquitectura portable facilita migración entre proveedores de hosting sin quedar atrapado en soluciones propietarias específicas de un proveedor particular, permite adoptar estrategias multi-cloud distribuyendo componentes entre diferentes proveedores para maximizar disponibilidad y optimizar costos, y simplifica replicar el ambiente completo en infraestructura local para desarrollo y pruebas sin requerir conectividad constante a servicios cloud.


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

**Servidor de Aplicaciones (Contenedores Docker):**

**Mínimo (Desarrollo/Pruebas):**
- CPU: 2 vCPU
- RAM: 4 GB
- Disco: 30 GB SSD (sin base de datos)
- Docker Engine 24.0+
- Docker Compose 2.20+
- Conectividad de red a servidor MySQL

**Recomendado (Producción):**
- CPU: 4 vCPU
- RAM: 8 GB
- Disco: 60 GB SSD
- Docker Engine 24.0+
- Docker Compose 2.20+
- Red privada con baja latencia a servidor MySQL

**Servidor de Base de Datos MySQL (Dedicado):**

**Mínimo:**
- CPU: 2 vCPU
- RAM: 4 GB
- Disco: 100 GB SSD (solo datos)
- MySQL 8.0+

**Recomendado (Producción):**
- CPU: 4 vCPU
- RAM: 8 GB
- Disco: 250 GB SSD NVMe
- MySQL 8.0+
- RAID 10 para redundancia

**Alta Disponibilidad:**
- Servidor primario + réplica de solo lectura
- 4 vCPU, 16 GB RAM c/u
- 500 GB SSD c/u
- Sincronización automática


**Configuración MySQL Recomendada:**
```ini
[mysqld]
max_connections = 200
innodb_buffer_pool_size = 4G
innodb_log_file_size = 512M
query_cache_size = 64M
```

## 1. Infraestructura de Servidores

### Servidor de Aplicaciones (Docker Host)

```
Especificaciones Hardware
├── CPU: 4 vCPU
├── RAM: 8 GB
├── Disco: 60 GB SSD NVMe
├── Ancho de banda: 4 TB/mes
└── IP: Pública estática + Privada (red corporativa)
```

**Sistema Operativo:**
- Ubuntu Server 22.04 LTS (LTS = Long Term Support hasta 2032)
- Kernel mínimo: 5.4+
- Actualizado a últimos parches de seguridad

**Software Base:**
- Docker Engine: 24.0+
- Docker Compose: 2.20+
- Curl: para verificar servicios
- Git: para control de versiones

### Servidor de Base de Datos (Dedicado)

```
Especificaciones Hardware
├── CPU: 4 vCPU
├── RAM: 8 GB (4GB para MySQL, 4GB para SO y buffer)
├── Disco: 250 GB SSD NVMe (RAID 10 recomendado)
├── Ancho de banda: 2 TB/mes
└── IP: Privada en red corporativa (NO pública)
```

**Sistema Operativo:**
- Ubuntu Server 22.04 LTS
- Kernel optimizado para base de datos

**Software Base:**
- MySQL 8.0.35+ (instalación nativa, NO contenedor)
- mysqldump (respaldos)
- mysql-client (herramientas)

---

## 2. Contenedores Docker (Servidor de Aplicaciones)

### Contenedor Web (innovatech-web)

**Imagen Base:** `php:8.0-apache` o `nginx:1.24-alpine + php:8.0-fpm`

```
Especificaciones
├── Puertos: 80 (HTTP), 443 (HTTPS)
├── CPU Limit: 1.5 cores
├── Memory Limit: 2 GB
├── Volúmenes:
│   ├── ./web:/var/www/html (código)
│   └── uploads:/var/www/html/writable/uploads
├── Extensiones PHP:
│   ├── mysqli, pdo_mysql
│   ├── intl, gd, zip
│   └── opcache
└── Variables de Entorno:
    ├── DB_HOST=192.168.1.50
    ├── DB_PORT=3306
    ├── API_URL=http://innovatech-api:3000
    └── CI_ENVIRONMENT=production
```

### Contenedor API (innovatech-api)

**Imagen Base:** `node:18-alpine`

```
Especificaciones
├── Puertos: 3000
├── CPU Limit: 2 cores
├── Memory Limit: 3 GB
├── Volúmenes:
│   ├── ./api:/usr/src/app (código)
│   └── logs:/usr/src/app/logs
├── Dependencias NPM:
│   ├── express 4.18
│   ├── sequelize 6.35
│   ├── mysql2 3.6
│   ├── jsonwebtoken 9.0
│   ├── bcryptjs 2.4
│   ├── helmet 7.1
│   ├── cors 2.8
│   ├── dotenv 16.3
│   ├── axios 1.6
│   ├── winston 3.11
│   └── morgan 1.10
└── Variables de Entorno:
    ├── NODE_ENV=production
    ├── DB_HOST=192.168.1.50
    ├── JWT_SECRET=***
    ├── JWT_EXPIRES_IN=1h
    └── API_FACTUS_KEY=***
```

### Contenedor Redis (innovatech-redis) - OPCIONAL

**Imagen Base:** `redis:7-alpine`

```
Especificaciones
├── Puertos: 6379 (solo interno)
├── CPU Limit: 0.5 cores
├── Memory Limit: 1 GB
├── Volumen: redis-data:/data
├── Configuración:
│   ├── maxmemory 512mb
│   ├── maxmemory-policy allkeys-lru
│   └── save 60 1000
└── Uso:
    ├── Caché de sesiones
    ├── Caché de consultas
    └── Rate limiting
```

---

## 3. Red y Conectividad

### Red Interna Docker

```
Red: innovatech-network (bridge)
Subnet: 172.18.0.0/16

Contenedores
├── innovatech-web: 172.18.0.2:80
├── innovatech-api: 172.18.0.3:3000
└── innovatech-redis: 172.18.0.4:6379

Comunicación: Solo por nombres DNS internos
Ejemplo: http://innovatech-api:3000
```

### Red Privada Corporativa

```
Subnet: 192.168.1.0/24

Servidores
├── Servidor Docker: 192.168.1.100
└── Servidor MySQL: 192.168.1.50

Firewall MySQL
├── ALLOW: 192.168.1.100:* → 192.168.1.50:3306
└── DENY: Todo lo demás
```

### Puertos Abiertos al Público

```
80/TCP   → HTTP (redirige a HTTPS)
443/TCP  → HTTPS (tráfico web seguro)
22/TCP   → SSH (solo desde IPs administrativas)

BLOQUEADOS:
3306/TCP → MySQL (no exponer a internet)
3000/TCP → Node.js API (detrás de proxy Nginx)
6379/TCP → Redis (solo red interna)
```

---

## 4. Base de Datos MySQL

### Configuración Inicial

```sql
-- Crear base de datos
CREATE DATABASE innovatech_db 
CHARACTER SET utf8mb4 
COLLATE utf8mb4_unicode_ci;

-- Crear usuario con acceso SOLO desde servidor Docker
CREATE USER 'innovatech_user'@'192.168.1.100' 
IDENTIFIED BY 'secure_password_32_chars_minimum';

-- Otorgar privilegios
GRANT ALL PRIVILEGES ON innovatech_db.* 
TO 'innovatech_user'@'192.168.1.100';

-- NUNCA usar '%' (cualquier host) en producción
-- NUNCA otorgar GRANT OPTION sin necesidad

FLUSH PRIVILEGES;
```

### Configuración my.cnf

```ini
[mysqld]
# Red
bind-address = 192.168.1.50
port = 3306
skip-name-resolve = ON

# Memoria
max_connections = 200
innodb_buffer_pool_size = 4G
innodb_buffer_pool_instances = 4

# Rendimiento
max_allowed_packet = 256M
default_storage_engine = InnoDB
innodb_flush_log_at_trx_commit = 1

# Logs
slow_query_log = ON
slow_query_log_file = /var/log/mysql/slow.log
long_query_time = 2

# Seguridad
validate_password.policy = STRONG
require_secure_transport = ON
```

### Respaldos Automatizados

```bash
# Script: /root/backup_mysql.sh
#!/bin/bash

DATE=$(date +%Y-%m-%d_%H-%M)
BACKUP_DIR="/backups/mysql"
RETENTION=30  # días

# Respaldo completo
mysqldump -u root -p$MYSQL_ROOT_PASSWORD \
  --single-transaction \
  --quick \
  innovatech_db | gzip > $BACKUP_DIR/innovatech_$DATE.sql.gz

# Eliminar respaldos antiguos (>30 días)
find $BACKUP_DIR -name "*.sql.gz" -mtime +$RETENTION -delete

# Sincronizar a S3 (opcional)
aws s3 sync $BACKUP_DIR s3://innovatech-backups/
```

**Cron Schedule:**
```
# Respaldo completo diario a las 2 AM
0 2 * * * /root/backup_mysql.sh

# Respaldo incremental cada 6 horas
0 */6 * * * /root/backup_incremental.sh
```

---

## 5. Certificados SSL/TLS

### Let's Encrypt (Gratuito)

```bash
# Instalar Certbot
sudo apt install certbot python3-certbot-nginx

# Obtener certificado
sudo certbot certonly --nginx -d innovatech.com -d www.innovatech.com

# Certificado generado en:
# /etc/letsencrypt/live/innovatech.com/

# Renovación automática
sudo certbot renew --dry-run

# Cron automático (ya está configurado)
# Verifica diariamente y renueva si faltan <30 días
```

### Nginx SSL Configuration

```nginx
listen 443 ssl http2;
server_name innovatech.com www.innovatech.com;

ssl_certificate /etc/letsencrypt/live/innovatech.com/fullchain.pem;
ssl_certificate_key /etc/letsencrypt/live/innovatech.com/privkey.pem;

ssl_protocols TLSv1.2 TLSv1.3;
ssl_ciphers HIGH:!aNULL:!MD5;
ssl_prefer_server_ciphers on;

# HSTS (obligar HTTPS)
add_header Strict-Transport-Security "max-age=31536000" always;
```

---

## 6. Firewall y Seguridad

### Configuración UFW

```bash
# Reiniciar y resetear
sudo ufw reset

# Políticas por defecto
sudo ufw default deny incoming
sudo ufw default allow outgoing

# SSH desde IP específica
sudo ufw allow from 203.0.113.0/24 to any port 22

# HTTP y HTTPS (público)
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp

# MySQL desde Docker host
sudo ufw allow from 192.168.1.100 to any port 3306

# Activar
sudo ufw enable

# Verificar
sudo ufw status verbose
```

### Fail2Ban (Anti-Fuerza Bruta)

```bash
# Instalar
sudo apt install fail2ban

# Configurar SSH
sudo nano /etc/fail2ban/jail.local
```

```ini
[DEFAULT]
bantime = 3600
findtime = 600
maxretry = 5

[sshd]
enabled = true
port = ssh
filter = sshd
logpath = /var/log/auth.log
```

```bash
# Aplicar cambios
sudo systemctl restart fail2ban

# Verificar
sudo fail2ban-client status sshd
```

---

## 7. Monitoreo y Logs

### Netdata (Monitoreo en Tiempo Real)

```bash
# Instalar
bash <(curl -Ss https://my-netdata.io/kickstart.sh)

# Acceder
# http://192.168.1.100:19999

# Métricas disponibles
# - CPU, RAM, Disco, Red
# - Procesos
# - Docker (si está instalado el plugin)
```

### Logs Centralizados

**Aplicación Web (CodeIgniter):**
- Ubicación: `/var/www/html/writable/logs/`
- Acceso desde volumen: `logs:/var/www/html/writable/logs`

**API Backend (Node.js):**
- Framework: Winston
- Ubicación: `/usr/src/app/logs/`
- Acceso desde volumen: `logs:/usr/src/app/logs`

**Nginx/Apache:**
```bash
# Ver logs en tiempo real
tail -f /var/log/nginx/access.log
tail -f /var/log/nginx/error.log
```

**MySQL:**
```bash
# Query log
tail -f /var/log/mysql/slow.log
```

---

## 8. Proveedores y Costos

### Proveedor Recomendado: DigitalOcean

| Componente | Plan | Costo Mensual |
|------------|------|---------------|
| Servidor Aplicaciones | Droplet 4GB | $24 USD |
| Servidor Base de Datos | Droplet 8GB | $48 USD |
| Dominio | Registrar | $12 USD/año (~$1/mes) |
| SSL Certificate | Let's Encrypt | Gratis |
| Backups (100GB) | Backblaze B2 | $0.50 USD |
| **TOTAL MENSUAL** | | **$73.50 USD** |

### Alternativas Válidas

| Proveedor | Ventajas | Costo Aproximado |
|-----------|----------|-----------------|
| **Vultr** | 32 ubicaciones, mejor rendimiento | $48 USD/mes |
| **Linode** | Excelente soporte, SSD rápidos | $56 USD/mes |
| **Contabo** | Mejor precio/recurso | $20 USD/mes |
| **AWS Lightsail** | Ecosistema AWS | $40-60 USD/mes |

---

## 9. Deployments y CI/CD

### GitHub Actions (Automatizar Despliegues)

```yaml
# .github/workflows/deploy.yml

name: Deploy to Production

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Build Docker images
        run: docker-compose build
      
      - name: Push to registry
        run: docker-compose push
      
      - name: Deploy to server
        uses: appleboy/ssh-action@master
        with:
          host: ${{ secrets.SERVER_IP }}
          username: ${{ secrets.SSH_USER }}
          key: ${{ secrets.SSH_KEY }}
          script: |
            cd /app
            git pull origin main
            docker-compose down
            docker-compose up -d
            docker-compose exec api npm run migrate
```

### Renovación Automática de Certificados

```bash
# Cron automático ya configurado en:
# /etc/cron.d/certbot

# Verificar
sudo cat /etc/cron.d/certbot

# Renovación manual si es necesario
sudo certbot renew --force-renewal
```

---

## 10. Checklist de Despliegue

```
PRE-DESPLIEGUE
☐ Servidores aprovisionados (Docker host + MySQL)
☐ Red privada creada entre servidores
☐ Firewall configurado en ambos servidores
☐ Dominio registrado y apuntando a servidor
☐ SSH configurado con claves públicas
☐ Variables de entorno (.env) preparadas

DOCKER HOST
☐ Ubuntu 22.04 LTS instalado
☐ Docker Engine 24.0+ instalado
☐ Docker Compose 2.20+ instalado
☐ Nginx instalado como proxy inverso
☐ Certbot instalado (SSL/TLS)

SERVIDOR MYSQL
☐ MySQL 8.0+ instalado nativamente
☐ Base de datos creada
☐ Usuario MySQL creado (restringido a IP)
☐ my.cnf configurado
☐ Script de respaldo creado
☐ Cron de respaldo configurado

DESPLIEGUE
☐ Código descargado en servidor
☐ Variables de entorno configuradas
☐ docker-compose build
☐ docker-compose up -d
☐ Verificar contenedores corriendo
☐ SSL/TLS configurado en Nginx
☐ Firewall final verificado

POST-DESPLIEGUE
☐ Pruebas de conectividad (web, API)
☐ Pruebas de base de datos
☐ Respaldo manual de base de datos
☐ Monitoreo (Netdata) accesible
☐ Logs siendo capturados correctamente
☐ Alertas configuradas
```

---

## 11. Comandos Esenciales

```bash
# DOCKER
docker-compose up -d              # Levantar servicios
docker-compose down               # Detener servicios
docker-compose logs -f            # Ver logs en tiempo real
docker ps                         # Ver contenedores corriendo
docker stats                      # Ver uso de recursos
docker-compose exec api bash      # Entrar a contenedor

# MYSQL
mysql -h 192.168.1.50 -u innovatech_user -p    # Conectar
SHOW DATABASES;                   # Ver bases de datos
USE innovatech_db;                # Seleccionar BD
SHOW TABLES;                      # Ver tablas
mysqldump -u root -p innovatech_db > backup.sql  # Respaldar

# NGINX
sudo systemctl status nginx        # Ver estado
sudo nginx -t                      # Probar configuración
sudo systemctl reload nginx        # Recargar config
sudo tail -f /var/log/nginx/error.log  # Ver errores

# FIREWALL
sudo ufw status                    # Ver reglas
sudo ufw allow/deny PORT           # Agregar regla
sudo ufw enable/disable            # Activar/desactivar

# CERTIFICADOS
sudo certbot certificates          # Ver certificados
sudo certbot renew --dry-run       # Probar renovación
```

---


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


**Aprobaciones:**

| Rol | Nombre | Firma | Fecha |
|-----|--------|-------|-------|
| Arquitecto de Software | | | |
| Líder Técnico | | | |
| Gerente de Proyecto | | | |
| Cliente | | | |
