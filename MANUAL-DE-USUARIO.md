# MANUAL DE USUARIO - SOFTWARE Y MÓVIL INNOVATECH

## Propósito
Este manual tiene como objetivo proporcionar a los usuarios finales una guía completa y detallada para el uso del Sistema de Gestión INNOVATECH. El documento incluye instrucciones paso a paso para acceder, navegar y utilizar todas las funcionalidades disponibles en la plataforma, con el fin de facilitar la adopción del sistema, reduciendo la dependencia del soporte técnico y así garantizar un uso correcto y eficiente de las funcionalidades.

**Fecha de Elaboración:** 23/10/2025  
**Elaborado por:** Angela Salgado  
**Sistema Evaluado:** Innovatech  
**Versión Actual:** 1  

**Proyecto:** Innovatech Dynamics  

---

## Índice
   
Introducción  
Requisitos del Sistema  
Acceso al Sistema  
Estructura de la Interfaz (falta móvil)  
Funcionalidades  
Soporte y Contacto  

---

## Introducción
El presente manual de usuario está diseñado para guiar a los colaboradores de la compañía Innovatech en el uso eficaz del sistema de información desarrollado específicamente para apoyar la gestión de inventarios y los procesos de venta de productos tecnológicos. Este sistema surge de la necesidad de modernizar y optimizar la operatividad de la empresa, facilitando el control, registro y consulta de información clave en tiempo real, minimizando así los posibles errores humanos en la gestión de datos.

El sistema abarca diversos módulos que permiten gestionar usuarios, roles, ingresos a la plataforma, ventas, envíos, facturas, PQRS (Peticiones, Quejas, Reclamos y Sugerencias), compras, productos, proveedores, ofertas y modelos. Gracias a esta estructura modular, Innovatech contará con una herramienta robusta para la administración eficiente de los procesos internos y la generación de informes detallados.

El objetivo general del sistema es proporcionar un entorno digital intuitivo y seguro, donde los usuarios puedan realizar sus tareas diarias de manera ágil, contribuyendo a la mejora continua en la toma de decisiones y en la operatividad de la compañía.

---

## Requisitos del Sistema

### Requisitos de Hardware y Software

- **Para la aplicación web:**
  - Navegadores soportados: Google Chrome, Mozilla Firefox, Brave, Microsoft Edge (versiones recientes).
  - Sistema operativo recomendado: Windows 10/11, macOS, Ubuntu Desktop.
  - Acceso a Internet seguro y estable para transmisión vía HTTPS.

- **Para la aplicación móvil:**
  - Dispositivos compatibles: Teléfonos Android (versión 9 o superior).
  - Aplicación disponible en Google Play Store o descarga directa.

### Requisitos de Seguridad

- Autenticación y autorización mediante JWT (JSON Web Tokens).
- Encriptación de contraseñas con algoritmo bcrypt.
- Transmisión cifrada vía HTTPS para datos sensibles.
- Políticas de privilegios mínimos y monitoreo de accesos.
- Protección contra ataques (SQL Injection, XSS, CSRF) y firewall en servidores/aplicaciones.

---

## Acceso al Sistema

### Acceso Web (Administrativos y Auxiliares)

- Visita la URL oficial: [https://innovatech-mvc-v-2-0.onrender.com/)  
- Ingresa usuario/correo y contraseña.  
- Autenticación mediante token y redirección según rol.  
- Solicita creación de cuenta al área administrativa si eres nuevo.  
- Para recuperación de contraseña, utiliza "¿Olvidó su contraseña?".

### Acceso Móvil (Clientes)

- Descarga la aplicación Innovatech en Google Play o mediante enlace directo.  
- Instala y abre la app en dispositivo Android.  
- Regístrate como cliente en la primera ejecución o el área administrativa registra roles administrativos.  
- Ingresa con correo y contraseña para gestionar compras, PQRS y pedidos.  
- Autenticación mediante JWT que mantiene la sesión activa mientras no cierres sesión o expire el token.

### Seguridad y Soporte

- Bloqueo temporal tras intentos fallidos para proteger la cuenta.  
- Todos los módulos requieren inicio de sesión y respetan permisos.  
- Contacta soporte vía correo o sistema de tickets si tienes problemas.

---

## Estructura de la Interfaz  

### Interfaz Web - Cliente

- **Barra Superior:** Logotipo, búsqueda y carrito de compras.  
- **Menú de Navegación:** Inicio, Categorías, Mis compras, Ofertas, Ayuda/PQR, Iniciar sesión.  
- **Panel Central:** Promociones, lanzamientos y productos destacados.  
- **Pie de página:** Términos, soporte, cuenta de usuario y FAQ.

<img width="1896" height="882" alt="1" src="https://github.com/user-attachments/assets/be60dfd7-45d2-4810-8148-869690516946" />
<img width="1901" height="836" alt="2" src="https://github.com/user-attachments/assets/732b5399-1278-4c19-b8f1-2af7b8a813c5" />
<img width="926" height="676" alt="3" src="https://github.com/user-attachments/assets/5c187a21-30c5-4986-8b19-d3c7d8f3ded0" />
<img width="1895" height="831" alt="8" src="https://github.com/user-attachments/assets/50fee1ad-13f3-4076-b8fa-f776c001fab7" />
<img width="1895" height="828" alt="9" src="https://github.com/user-attachments/assets/98cc867c-0008-4d9d-806c-398aaf225ef1" />
<img width="1892" height="830" alt="10" src="https://github.com/user-attachments/assets/da172daf-4404-4754-b8e6-cc7ece0f638c" />
<img width="1897" height="892" alt="11" src="https://github.com/user-attachments/assets/af62c363-8842-4d5a-9718-46fa5565e8a9" />



## Estructura de la Interfaz Web — Dashboard Administrativo

La pantalla de **dashboard** o panel principal administrativo de Innovatech está diseñada para brindar un resumen visual y rápido de los datos clave del sistema y facilitar el acceso directo a los módulos más utilizados.

### Componentes principales

1. **Barra lateral (menú de navegación izquierdo):**
   - Incluye el logotipo de Innovatech.
   - Opciones de acceso a los principales módulos:
     - Dashboard
     - Facturación
     - Filtros
     - Modelos
     - PQRS
     - Productos
     - Proveedor
     - Usuarios
     - Envíos
   - Accesos secundarios en la parte inferior:
     - Perfil
     - Cerrar sesión

2. **Encabezado principal (parte superior):**
   - Muestra el título de la sección actual: “Dashboard”.

3. **Panel principal (zona central):**
   - Área dedicada a mostrar la información relevante de cada módulo seleccionado del menú de navegación.
   - Sus características y contenidos varían según el módulo, pero siempre presentan datos de manera clara mediante tarjetas, gráficos y tablas.

#### Paneles principales de cada módulo

- **Dashboard General:**
  - Tarjetas de resumen: usuarios totales, administradores, clientes, soporte.
  - Gráficos de usuarios por rol y distribución de estado (activos/inactivos).
  - Indicador de usuarios API.

- **PQRS:**
  - Resúmenes de PQRS totales y usuario con más PQRS.
  - Gráficos por tipo de PQRS, estado, PQRS por mes y usuarios con mayor número de PQRS.

- **Ofertas:**
  - Tarjetas con el número total, ofertas activas/inactivas y porcentaje de descuento promedio.
  - Gráficos de ofertas por estado, por mes y por rango de descuento.

- **Envíos:**
  - Tarjetas de total de envíos, entregados, en proceso, cancelados y en despacho.
  - Gráficos por estado y por mes.

- **Usuarios API:**
  - Tarjeta de usuarios API.
  - Gráficos: distribución por estado (activos/inactivos) y registrados por mes.

- **Productos:**
  - Tarjetas de total de productos, disponibles, categorías y marcas.
  - Gráficos de productos por categoría, por marca, por estado y por sistema operativo.
  - Gráficos por almacenamiento y color de los productos.

- **Facturación:**
  - Tarjetas: total facturas, tipos de factura, estados de factura, formas de pago.
  - Gráficos por estado de factura, tipo de factura y formas de pago.

---

Cada panel está organizado por secciones visuales diferenciadas, para facilitar el análisis rápido y la toma de decisiones.  
La información se presenta mediante barras, gráficos circulares y tablas que agrupan y clasifican los datos de manera intuitiva.


<img width="1650" height="908" alt="4" src="https://github.com/user-attachments/assets/fb1cf8bd-2bc4-4700-a938-2020347761d7" />

<img width="1638" height="897" alt="5" src="https://github.com/user-attachments/assets/437802d1-4f11-4ba6-8a56-68e6cbfa3bd0" />

<img width="1632" height="902" alt="6" src="https://github.com/user-attachments/assets/334e02fa-f1df-4a19-b5bd-038c2198b840" />

<img width="1633" height="900" alt="7" src="https://github.com/user-attachments/assets/612d820e-0a42-4d3e-94d5-d977c3456ceb" />


---

## Funcionalidades

### Web - Cliente
- Registro de usuario: [https://ior.ad/b6pJ](https://ior.ad/b6pJ)  
- Inicio de sesión: [https://ior.ad/b6pK](https://ior.ad/b6pK)  
- Navegación menú principal: [https://ior.ad/b6pM](https://ior.ad/b6pM)  
- Proceso de compra: [https://ior.ad/aYZd](https://ior.ad/aYZd)  
- PQRS: [https://ior.ad/b6pP](https://ior.ad/b6pP)  

### Web - Administrador
- Factura: [https://ior.ad/b6pY](https://ior.ad/b6pY)  
- Nota - Crédito: [https://ior.ad/b6q5](https://ior.ad/b6q5)  
- Filtros: [https://ior.ad/b7to](https://ior.ad/b7to)  
- Modelos: [https://ior.ad/b7tr](https://ior.ad/b7tr)  
- PQRS: [https://ior.ad/b7tv](https://ior.ad/b7tv)  
- Productos: [https://ior.ad/b7tA](https://ior.ad/b7tA)  
- Proveedor: [https://ior.ad/b7tC](https://ior.ad/b7tC)  
- Usuarios: [https://ior.ad/b7tD](https://ior.ad/b7tD)  
- Envío: [https://ior.ad/b7tI](https://ior.ad/b7tI)  

### Funcionalidades Móvil
https://ior.ad/b8hF?iframeHash=trysteps-1

---

## Soporte y Contacto
Para soporte técnico, consulta o reportes, por favor contacta al equipo de Innovatech a través del correo soporte@innovatech.com.


