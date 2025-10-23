# PLAN DE MIGRACIÓN DE DATOS

**Propósito:** Establecer la estrategia, los procedimientos, las responsabilidades y el cronograma para la extracción, limpieza, transformación y carga (ETL) de los datos del sistema fuente al sistema destino.

**Proyecto:** Sistema E-Commerce Innovatech Cloud  
**Sistema Fuente (Actual):** MySQL 8.0.22 (ba5y5n8oyxxeexbybziu)  
**Sistema Destino (Nuevo):** MySQL 8.0.35 - Servidor PHP Cloud  
**Fecha de Corte de Datos (Go-Live):** 15/12/2025

---

## 1. Alcance y Estrategia de Migración

| Concepto | Descripción Detallada |
|----------|----------------------|
| **Tipo de Migración** | Reemplazo Total - Se migrará completamente desde el servidor actual MySQL 8.0.22 hacia el nuevo servidor MySQL 8.0.35 con todas las tablas, relaciones y procedimientos almacenados |
| **Datos a Migrar** | Maestros (usuarios, productos, categorías, ubicaciones, roles), Saldos de Apertura (inventarios actuales), Histórico de 1 año (facturas, pedidos, PQRS), Catálogos de apoyo (estados, tipos, garantías) |
| **Datos Excluidos** | Logs de auditoría antiguos, facturas temporales con más de 1 mes, PQRS cerradas hace más de 1 años, proveedores sin movimiento en 1 año, tabla migrations (control técnico) |
| **Herramienta de Migración** | Scripts PHP con PDO/MySQLi para extracción, mysqldump para backup, scripts SQL personalizados para transformaciones complejas, phpMyAdmin para validaciones |
| **Equipo Responsable** | DBA Senior (coordinación técnica), Especialista en Datos (mapeos), Consultor Funcional (validaciones), Usuarios Clave (pruebas), QA Lead (validación) |

---

## 2. Inventario de Origen y Destino de Datos

Esta matriz detalla los elementos clave a migrar y la forma en que se mapearán entre los dos sistemas.

| Categoría de Dato | Tabla/Campo en Sistema Fuente | Tabla/Campo en Sistema Destino | Regla de Transformación | Volumen Estimado | Responsable |
|-------------------|-------------------------------|--------------------------------|------------------------|------------------|-------------|
| **Maestros de Usuarios** | usuario.idusuario, primernombre, correo | usuarios.user_id, primer_nombre, email | Mapeo 1:1. Validar formato email y completar direcciones faltantes | 25 registros | Usuarios Clave |
| **Maestros de Productos** | productos.id, nom, precio, existencias | productos.product_id, nombre, price, stock | Convertir precio a decimal. Validar existencias mayor o igual a 0 | 20 registros | Consultor Funcional |
| **Catálogo de Categorías** | categoria.id, nom | categorias.category_id, nombre | Mapeo directo. Homologar caracteres especiales y acentos | 7 registros | Consultor Funcional |
| **Ubicaciones** | ciudad.id, name, department | ubicaciones.ciudad_id, nombre, departamento_id | Crear relación jerárquica departamento hacia ciudad | 1,200 registros | DBA |
| **Histórico Facturas** | factura.id, fecha, valortl, metodopago | facturas.invoice_id, fecha, total, payment_method | Migrar solo último año. Convertir valores monetarios | 50 registros | Finanzas |
| **Histórico Pedidos** | pedido.id, fecha, valortl, UsuarioIdusuario | pedidos.order_id, fecha, total, user_id | Mantener integridad referencial con usuarios | 10 registros | IT |
| **Gestión PQRS** | pqrs.id, descripcion, tipopqrsid | pqrs.pqrs_id, description, type_id | Excluir cerradas hace más de 1 año | 30 registros | Servicio Cliente |
| **Catálogo Proveedores** | proveedores.id, nombre, nit | suppliers.supplier_id, name, tax_id | Validar formato NIT. Eliminar duplicados por NIT | 10 registros | Compras |
| **Ofertas Activas** | ofertas.id, descuento, productosid | promotions.promo_id, discount, product_id | Migrar solo ofertas vigentes al corte | 15 registros | Marketing |
| **Inventario Movimientos** | ingresoproducto.id, productosingresoproducto | inventory_movements.movement_id, products | Conciliar con saldos actuales de productos | 20 registros | Logística |

---

## 3. Plan de Limpieza y Calidad de Datos

Acciones específicas para asegurar la calidad de la información antes de la carga final.

| Problema de Calidad | Acción Correctiva (Limpieza) | Responsable | Fecha Finalización | Aprobación |
|---------------------|------------------------------|-------------|-------------------|------------|
| **Registros Duplicados** | Identificar y consolidar usuarios con el mismo correo electrónico y documento | Usuarios Clave | 10/12/2025 | Pendiente |
| **Datos Incompletos** | Rellenar campo "direccion" obligatorio para todos los usuarios activos. Completar teléfonos faltantes | Usuarios Clave | 10/12/2025 | Pendiente |
| **Homologación Unidades** | Normalizar unidades de almacenamiento (GB a GIGA, MB a MEGA). Estandarizar formatos de garantía | Consultor Funcional | 09/12/2025 | Pendiente |
| **Referencias Inválidas** | Validar y corregir claves foráneas inexistentes en productos hacia color, marca, categoría | DBA | 09/12/2025 | Pendiente |
| **Datos Obsoletos** | Archivar proveedores sin movimiento en 2 años. Marcar como inactivos usuarios sin login en 2 año | IT/Usuarios Clave | 10/12/2025 | Pendiente |
| **Formatos Inconsistentes** | Estandarizar códigos de ciudad. Normalizar nombres (mayúsculas/minúsculas) | Especialista Datos | 09/12/2025 | Pendiente |

---

## 4. Cronograma de Pruebas y Ejecución de Migración (ETL)

El plan incluye pruebas completas antes de la ejecución final.

| Fase | Tarea Específica | Responsable | Duración Estimada | Fecha Finalización | Completado |
|------|------------------|-------------|-------------------|-------------------|------------|
| **Desarrollo** | Desarrollo de scripts ETL, mapeos de transformación y validaciones | Especialista en Datos | 2 Semanas | 30/11/2025 | No |
| **Prueba 1 (QA)** | Ejecución migración muestra 10% datos (Test volumen bajo) | DBA | 1 Día | 05/12/2025 | No |
| **Validación 1** | Validación funcional y conciliación muestra migrada por usuarios clave | Usuarios Clave | 2 Días | 07/12/2025 | No |
| **Prueba 2 (Pre-Prod)** | SIMULACRO COMPLETO: Migración todos los datos volumen total | DBA | 3 Días | 11/12/2025 | No |
| **Validación Final** | Conciliación y aprobación final saldos y registros por Finanzas/Gerencia | Finanzas/GP | 3 Días | 14/12/2025 | No |
| **Ejecución Final** | MIGRACIÓN EN PRODUCCIÓN (GO-LIVE) | DBA/IT | 6 horas | 15/12/2025 | No |

---

## 5. Plan de Contingencia (Rollback)

Estrategia para revertir la migración en caso de fallo catastrófico en la ejecución final.

### Punto de Recuperación
Se tomará una copia de seguridad completa del sistema destino (MySQL 8.0.35) mediante mysqldump inmediatamente antes de iniciar la carga final de datos.

### Procedimiento de Desactivación
Si la migración falla o se detectan errores críticos dentro de las primeras **12 horas** de Go-Live, se procederá a:

1. **Detener inmediatamente el nuevo sistema** y suspender acceso de usuarios
2. **Restaurar la copia de seguridad** del sistema destino al estado previo a la carga mediante script de restauración
3. **Comunicar el fallo** y el retorno temporal al sistema fuente a todos los usuarios
4. **Activar comunicaciones** de emergencia al equipo de soporte y gerencia
5. **Documentar incidencias** y generar reporte post-mortem para análisis de causas raíz
6. **Reprogramar migración** una vez corregidos los problemas identificados

### Tiempo Máximo de Reversión Estimado
**4 horas** desde la detección del problema hasta la restauración completa del servicio.

---

## 6. Especificaciones Técnicas Detalladas

### 6.1 Arquitectura de Migración

**Sistema Fuente:**
- Servidor: ba5y5n8oyxxeexbybziu-mysql.services.clever-cloud.com:3306
- Motor: MySQL 8.0.22-13
- Charset: utf8mb4
- Collation: utf8mb4_general_ci
- Motor de Tablas: InnoDB
- Total tablas: 40
- Volumen estimado: 50 MB

**Sistema Destino:**
- Servidor: Nuevo servidor cloud PHP
- Motor: MySQL 8.0.35
- Charset: utf8mb4
- Collation: utf8mb4_unicode_ci
- Motor de Tablas: InnoDB
- Infraestructura: Cloud con soporte PHP 8.2+
- Estrategia backup: mysqldump automático cada 6h

### 6.2 Inventario Completo de Tablas (40 tablas)

#### Tablas Maestras (15 tablas)
| Numero | Tabla | Descripción | Registros Est. | Campos Principales |
|---|-------|-------------|----------------|-------------------|
| 1 | **almacenamiento** | Catálogo unidades almacenamiento | 10 | id, num, unidadestandar |
| 2 | **categoria** | Categorías de productos | 7 | id, nom |
| 3 | **ciudad** | Catálogo ciudades | 1,100 | id, code, name, department |
| 4 | **color** | Catálogo colores productos | 15 | idcolor, nom |
| 5 | **departamento** | Catálogo departamentos | 32 | id, nom |
| 6 | **garantia** | Tipos de garantía | 8 | id, numeromesao, mesao |
| 7 | **marca** | Marcas de productos | 12 | id, nom |
| 8 | **productos** | Catálogo principal productos | 20 | id, nom, descripcion, existencias, precio |
| 9 | **proveedores** | Catálogo proveedores | 10 | id, nombre, nit, direccion |
| 10 | **resolucion** | Resoluciones pantalla | 6 | id, nom |
| 11 | **sistemaoperativo** | Sistemas operativos | 8 | id, nom, version |
| 12 | **tipodocumento** | Tipos documento identidad | 5 | id, nom |
| 13 | **tipopqrs** | Tipos PQRS | 4 | id, nom, descripcion |
| 14 | **usuario** | Usuarios del sistema | 25 | idusuario, primernombre, correo, documento |
| 15 | **rol** | Roles del sistema | 5 | id, nom, descripcion |

#### Tablas Transaccionales (12 tablas)
| Numero | Tabla | Descripción | Registros Est. | Campos Principales |
|---|-------|-------------|----------------|-------------------|
| 16 | **carrito** | Carritos de compra | 50 | carritoid, usuarioid, productoid, cantidad |
| 17 | **envio** | Envíos logísticos | 200 | id, direccion, fecha, estadoenvioid |
| 18 | **factura** | Facturas de venta | 300 | id, fecha, valortl, metodopago |
| 19 | **facturastemporales** | Facturas en borrador | 20 | id, referencecode, facturajson |
| 20 | **ingresoproducto** | Ingresos a inventario | 100 | id, factura, usuarioid |
| 21 | **ofertas** | Ofertas y promociones | 15 | id, descuento, fechaini, fechafin |
| 22 | **pedido** | Pedidos de usuarios | 500 | id, fecha, valortl, UsuarioIdusuario |
| 23 | **pedidoproveedor** | Pedidos a proveedores | 50 | id, numerofactura, idproveedor |
| 24 | **pqrs** | PQRS del sistema | 200 | id, descripcion, tipopqrsid, usuarioid |
| 25 | **salidaproducto** | Salidas de inventario | 150 | id, Fecha, Cantidad, facturaid |
| 26 | **facturaenvio** | Relación factura-envío | 200 | id, facturaid, envioid |
| 27 | **productosingresoproducto** | Productos en ingresos | 200 | id, productoid, ingresoproductoid |

#### Tablas de Estado y Catálogos (8 tablas)
| Numero | Tabla | Descripción | Registros Est. | Campos Principales |
|---|-------|-------------|----------------|-------------------|
| 28 | **estadoenvio** | Estados de envío | 5 | id, nom |
| 29 | **estadofactura** | Estados de factura | 4 | id, nom |
| 30 | **estadopqrs** | Estados PQRS | 4 | id, nom |
| 31 | **estadoproducto** | Estados de producto | 3 | id, nom |
| 32 | **estadousuario** | Estados de usuario | 3 | id, Nombre, Descripción |
| 33 | **almacenamientoaleatorio** | Almacenamiento RAM | 8 | id, num, unidadestandar |
| 34 | **apiusers** | Usuarios API | 3 | id, apiuser, apirole |
| 35 | **migrations** | Control migraciones | N/A | id, version, class |

#### Tablas de Seguridad y Permisos (5 tablas)
| Numero | Tabla | Descripción | Registros Est. | Campos Principales |
|---|-------|-------------|----------------|-------------------|
| 36 | **modelos** | Modelos del sistema | 10 | id, Ruta, Descripción |
| 37 | **modelosrol** | Relación modelo-rol | 25 | id, Modelosid, Rolid |
| 38 | **permisos** | Permisos del sistema | 15 | id, nombre, descripción |
| 39 | **permisosmodelosrol** | Permisos por modelo-rol | 50 | id, Permisosid, ModelosRolId |
| 40 | **productospedido** | Productos por pedido | 800 | id, productoid, pedidoid |

### 6.3 Relaciones y Claves Foráneas (16 relaciones)

Las siguientes relaciones deben mantenerse durante la migración:

1. usuario hacia tipodocumento (tipodocumentoid)
2. usuario hacia ciudad (ciudadid)
3. usuario hacia rol (rolid)
4. usuario hacia estadousuario (estadousuarioid)
5. productos hacia marca (idmarca)
6. productos hacia categoria (idcategoria)
7. productos hacia color (idcolor)
8. productos hacia garantia (idgarantia)
9. factura hacia estadofactura (estadofacturaid)
10. factura hacia pedido (Pedidoid)
11. pedido hacia usuario (UsuarioIdusuario)
12. pqrs hacia tipopqrs (tipopqrsid)
13. pqrs hacia usuario (usuarioid)
14. envio hacia estadoenvio (estadoenvioid)
15. envio hacia usuario (usuarioid)
16. carrito hacia usuario (usuarioid)

---

## 7. Scripts de Validación y Monitoreo

### 7.1 Validación de Integridad
```sql
-- Validar counts por tabla
SELECT 
    'usuario' as tabla,
    (SELECT COUNT(*) FROM ba5y5n8oyxxeexbybziu.usuario) as origen,
    (SELECT COUNT(*) FROM ecommerce_nuevo.usuarios) as destino;
```

### 7.2 Validación de Relaciones
```sql
-- Verificar integridad referencial
SELECT COUNT(*) as registros_huerfanos
FROM productos p
LEFT JOIN marca m ON p.idmarca = m.id
WHERE p.idmarca IS NOT NULL AND m.id IS NULL;
```

### 7.3 Script de Backup Pre-Migración
```bash
# Backup completo del sistema fuente
mysqldump -h ba5y5n8oyxxeexbybziu-mysql.services.clever-cloud.com \
  -u usuario -p ba5y5n8oyxxeexbybziu \
  --single-transaction --routines --triggers \
  > backup_fuente_20251215.sql

# Backup completo del sistema destino (antes de carga)
mysqldump -h servidor-destino.com \
  -u admin -p ecommerce_nuevo \
  --single-transaction --routines --triggers \
  > backup_destino_pre_migracion_20251215.sql
```

### 7.4 Script de Restauración de Contingencia
```bash
# Restaurar backup en caso de rollback
mysql -h servidor-destino.com \
  -u admin -p ecommerce_nuevo \
  < backup_destino_pre_migracion_20251215.sql
```

---

## Anexos

<a href="https://github.com/kirito1033/InnovatechDynamics-Testing/wiki/A.-Comandos-de-Backup-Pre%E2%80%90Migraci%C3%B3n">A. Comandos de Backup Pre-Migración

<a href="https://github.com/kirito1033/InnovatechDynamics-Testing/wiki/B.-Scripts-ETL-Completos-(PHP,-PDO)">B. Scripts ETL Completos


<a href="https://github.com/kirito1033/InnovatechDynamics-Testing/wiki/C.-Matrices-de-Validaci%C3%B3n">C. Matrices de Validación


<a href="https://github.com/kirito1033/InnovatechDynamics-Testing/wiki/D.-Certificaciones-y-Aprobaciones">D. Certificaciones y Aprobaciones

---

**Elaborado por:** Equipo de Migración TI  
**Revisado por:** DBA Senior  
**Aprobado por:** Gerencia TI  
**Fecha:** 23/10/2025
