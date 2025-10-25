**Proyecto:** Sistema E-Commerce Innovatech Cloud  
**Versión del Sistema:** 1.0.0  
**Fecha de Elaboración:** 24/10/2025  
**Responsable:** Gerente de Proyecto TI

---

## 1. Propósito

Establecer un procedimiento detallado y probado para revertir el sistema E-Commerce Innovatech a su estado operativo previo al Go-Live en caso de fallo crítico durante o después de la migración, minimizando el impacto al negocio y garantizando la continuidad operacional.

---

## 2. Alcance del Rollback

### 2.1 Componentes Afectados

| Componente | Descripción | Acción de Rollback |
|------------|-------------|-------------------|
| Base de Datos MySQL | 40 tablas con datos maestros e históricos | Restauración completa desde backup pre-migración |
| Aplicación Web PHP | Backend e-commerce con APIs y módulos | Revertir a versión anterior del código |
| Servidor de Producción | Configuraciones y archivos del sistema | Restaurar snapshot del servidor |
| Integraciones Externas | Pasarelas de pago, APIs terceros | Reactivar endpoints legacy |
| DNS y Certificados SSL | Configuraciones de dominio | Redirigir a servidor anterior |

### 2.2 Datos a Preservar

- Backup completo de base de datos pre-migración (mysqldump)
- Snapshot del servidor de producción
- Código fuente de la versión anterior (repositorio Git)
- Configuraciones de red y firewall
- Certificados SSL vigentes
- Logs de la migración fallida

---

## 3. Criterios de Activación del Rollback

El Plan de Rollback se activará **ÚNICAMENTE** si se presenta alguna de las siguientes condiciones críticas:

| ID | Criterio de Activación | Severidad | Tiempo Máximo de Decisión |
|----|------------------------|-----------|---------------------------|
| RB-01 | Pérdida o corrupción de datos mayor al 5% | Crítica | 2 horas |
| RB-02 | Imposibilidad de procesar transacciones de venta | Crítica | 1 hora |
| RB-03 | Caída del sistema por más de 3 horas sin solución | Crítica | 3 horas |
| RB-04 | Fallo en integraciones con pasarelas de pago sin solución | Crítica | 2 horas |
| RB-05 | Errores críticos que afectan al 80% o más de usuarios | Crítica | 4 horas |
| RB-06 | Incompatibilidad de versiones PHP/MySQL sin workaround | Alta | 6 horas |
| RB-07 | Aprobación de Comité Directivo por razones de negocio | Alta | Inmediato |

**Autorización:** Solo el **Gerente de Proyecto** o el **Comité Directivo** pueden autorizar el rollback.

---

## 4. Procedimiento de Rollback Paso a Paso

### FASE 1: PREPARACIÓN Y COMUNICACIÓN (15 minutos)

| Paso | Tarea | Responsable | Duración |
|------|-------|-------------|----------|
| 1.1 | Declarar estado de ROLLBACK y activar equipo de crisis | Gerente Proyecto | 5 min |
| 1.2 | Comunicar a usuarios finales la suspensión temporal del servicio | Gerente Proyecto | 5 min |
| 1.3 | Notificar a Comité Directivo y documentar decisión | Gerente Proyecto | 5 min |
| 1.4 | Activar canal de comunicación de emergencia (Slack/Teams) | Gerente Proyecto | Inmediato |

**Plantilla de Comunicación:**

```
COMUNICADO URGENTE - MANTENIMIENTO DE EMERGENCIA

Estimados usuarios,

Por motivos técnicos estamos realizando un mantenimiento de emergencia 
del sistema E-Commerce Innovatech. El servicio estará suspendido 
temporalmente mientras restauramos la plataforma.

Tiempo estimado de restauración: 4 horas
Próxima actualización: [Hora + 1h]

Disculpe las molestias.
- Equipo Innovatech
```

---

### FASE 2: SUSPENSIÓN DEL SISTEMA NUEVO (30 minutos)

| Paso | Tarea | Responsable | Comando/Acción |
|------|-------|-------------|----------------|
| 2.1 | Poner servidor nuevo en modo mantenimiento | IT | `php artisan down` o página de mantenimiento |
| 2.2 | Detener todos los servicios del nuevo sistema | IT | `systemctl stop apache2 mysql` |
| 2.3 | Desactivar integraciones con pasarelas de pago | IT | Deshabilitar webhooks y API keys |
| 2.4 | Redirigir tráfico DNS al servidor legacy | IT | Modificar registros DNS tipo A |
| 2.5 | Deshabilitar accesos de usuarios al nuevo sistema | IT | Cerrar puerto 443, activar firewall |
| 2.6 | Tomar snapshot de evidencia del sistema fallido | DBA | `mysqldump` y logs de error |

**Scripts de Suspensión:**

```bash
#!/bin/bash
# Suspender nuevo sistema
echo "=== INICIANDO ROLLBACK - SUSPENSIÓN ===" >> /var/log/rollback.log

# Detener servicios
systemctl stop apache2
systemctl stop mysql

# Activar página de mantenimiento
cp /var/www/maintenance.html /var/www/html/index.html

# Backup de logs de error
tar -czf /backup/logs-error-$(date +%Y%m%d_%H%M%S).tar.gz /var/log/apache2/ /var/log/mysql/

echo "=== SUSPENSIÓN COMPLETADA ===" >> /var/log/rollback.log
```

---

### FASE 3: RESTAURACIÓN DE BASE DE DATOS (1-2 horas)

| Paso | Tarea | Responsable | Comando |
|------|-------|-------------|---------|
| 3.1 | Verificar integridad del backup pre-migración | DBA | `md5sum backup_pre_migracion.sql` |
| 3.2 | Eliminar base de datos del sistema nuevo | DBA | `DROP DATABASE ecommerce_nuevo;` |
| 3.3 | Restaurar backup de base de datos legacy | DBA | `mysql < backup_legacy_20260414.sql` |
| 3.4 | Verificar conteo de registros en tablas críticas | DBA | Ver script de validación |
| 3.5 | Ejecutar script de validación de integridad | DBA | Ver script de validación |
| 3.6 | Conciliar saldos y registros críticos con Finanzas | Finanzas | Comparar reportes |

**Script de Restauración de BD:**

```bash
#!/bin/bash
BACKUP_FILE="/backup/ba5y5n8oyxxeexbybziu_pre_migracion_20260414.sql"
DB_NAME="ba5y5n8oyxxeexbybziu"
DB_USER="root"

echo "=== RESTAURACIÓN DE BASE DE DATOS LEGACY ===" >> /var/log/rollback.log

# Verificar backup existe
if [ ! -f "$BACKUP_FILE" ]; then
    echo "ERROR: Backup no encontrado" >> /var/log/rollback.log
    exit 1
fi

# Restaurar backup
mysql -u $DB_USER -p $DB_NAME < $BACKUP_FILE

if [ $? -eq 0 ]; then
    echo "Restauración exitosa" >> /var/log/rollback.log
else
    echo "ERROR en restauración" >> /var/log/rollback.log
    exit 1
fi

# Validar tablas críticas
mysql -u $DB_USER -p -e "
SELECT 'usuario' as tabla, COUNT(*) as registros FROM $DB_NAME.usuario
UNION ALL
SELECT 'productos', COUNT(*) FROM $DB_NAME.productos
UNION ALL
SELECT 'factura', COUNT(*) FROM $DB_NAME.factura;
" >> /var/log/rollback_validacion.log
```

**Script de Validación:**

```sql
-- Validación de integridad referencial
SELECT 'Usuarios huérfanos' as check_name, COUNT(*) as cantidad
FROM usuario u
LEFT JOIN ciudad c ON u.ciudadid = c.id
WHERE u.ciudadid IS NOT NULL AND c.id IS NULL

UNION ALL

SELECT 'Productos huérfanos', COUNT(*)
FROM productos p
LEFT JOIN marca m ON p.idmarca = m.id
WHERE p.idmarca IS NOT NULL AND m.id IS NULL

UNION ALL

SELECT 'Facturas sin pedido', COUNT(*)
FROM factura f
LEFT JOIN pedido p ON f.Pedidoid = p.id
WHERE f.Pedidoid IS NOT NULL AND p.id IS NULL;
```

---

### FASE 4: RESTAURACIÓN DE APLICACIÓN Y SERVIDOR (1 hora)

| Paso | Tarea | Responsable | Acción |
|------|-------|-------------|--------|
| 4.1 | Restaurar código fuente de versión anterior | IT | `git checkout v0.9-legacy` |
| 4.2 | Restaurar configuraciones del servidor web | IT | Copiar archivos .conf legacy |
| 4.3 | Restaurar certificados SSL y configuraciones | IT | Reinstalar certificados |
| 4.4 | Restaurar archivos de configuración PHP | IT | php.ini, composer.json legacy |
| 4.5 | Reiniciar servicios del sistema legacy | IT | `systemctl start apache2 mysql` |

**Script de Restauración de Aplicación:**

```bash
#!/bin/bash
LEGACY_DIR="/var/www/legacy-backup"
PROD_DIR="/var/www/html"

echo "=== RESTAURACIÓN DE APLICACIÓN LEGACY ===" >> /var/log/rollback.log

# Backup del código fallido
mv $PROD_DIR $PROD_DIR-failed-$(date +%Y%m%d_%H%M%S)

# Restaurar código legacy
cp -r $LEGACY_DIR/* $PROD_DIR/

# Restaurar permisos
chown -R www-data:www-data $PROD_DIR
chmod -R 755 $PROD_DIR

# Restaurar configuraciones
cp /backup/apache2-legacy.conf /etc/apache2/sites-available/000-default.conf
cp /backup/php-legacy.ini /etc/php/8.0/apache2/php.ini

# Reiniciar servicios
systemctl restart apache2
systemctl restart mysql

echo "=== RESTAURACIÓN DE APLICACIÓN COMPLETADA ===" >> /var/log/rollback.log
```

---

### FASE 5: REACTIVACIÓN DE INTEGRACIONES (30 minutos)

| Paso | Tarea | Responsable | Acción |
|------|-------|-------------|--------|
| 5.1 | Reactivar endpoints legacy de pasarelas de pago | IT | Restaurar API keys antiguas |
| 5.2 | Probar transacción de prueba con pasarela | IT | Ejecutar pago de $1 USD |
| 5.3 | Reactivar webhooks de notificaciones | IT | Configurar URLs legacy |
| 5.4 | Validar integraciones con APIs externas | Desarrollo | Pruebas de conectividad |

---

### FASE 6: VALIDACIÓN Y PRUEBAS (1 hora)

| Paso | Tarea | Responsable | Criterio de Éxito |
|------|-------|-------------|-------------------|
| 6.1 | Prueba de login de usuarios | Usuarios Clave | 10 usuarios pueden acceder |
| 6.2 | Prueba de creación de pedido | Usuarios Clave | Pedido de prueba exitoso |
| 6.3 | Prueba de generación de factura | Contabilidad | Factura PDF generada |
| 6.4 | Prueba de pago con pasarela | IT | Transacción procesada |
| 6.5 | Validación de reportes críticos | Finanzas | Reportes coinciden con legacy |
| 6.6 | Monitoreo de logs de error | IT | Cero errores críticos |

**Checklist de Validación:**

```
□ Login de usuarios funciona
□ Catálogo de productos se visualiza correctamente
□ Carrito de compras funciona
□ Proceso de checkout completo funciona
□ Pasarela de pago procesa transacciones
□ Facturas se generan en PDF
□ Reportes de ventas funcionan
□ Panel administrativo accesible
□ Logs sin errores críticos
□ Base de datos con integridad referencial OK
```

---

### FASE 7: REACTIVACIÓN DE SERVICIO (30 minutos)

| Paso | Tarea | Responsable | Acción |
|------|-------|-------------|--------|
| 7.1 | Redirigir DNS al servidor legacy | IT | Modificar registros DNS |
| 7.2 | Quitar página de mantenimiento | IT | Activar sitio normal |
| 7.3 | Comunicar a usuarios que servicio está restaurado | Gerente Proyecto | Email/SMS masivo |
| 7.4 | Monitoreo intensivo por 24 horas | IT | Dashboard de métricas activo |
| 7.5 | Activar soporte técnico 24/7 | Soporte | Canal de atención abierto |

**Plantilla de Comunicación de Reactivación:**

```
COMUNICADO - SERVICIO RESTAURADO

Estimados usuarios,

Informamos que el mantenimiento de emergencia ha finalizado exitosamente.
El sistema E-Commerce Innovatech está nuevamente operativo.

Si experimenta algún inconveniente, por favor contactar:
- Email: soporte@innovatech.com
- Tel: +57 300 123 4567 (24/7)

Agradecemos su comprensión.
- Equipo Innovatech
```

---

## 5. Tiempos Estimados de Rollback

| Fase | Duración Estimada | Crítica |
|------|------------------|---------|
| 1. Preparación y Comunicación | 15 minutos | Sí |
| 2. Suspensión del Sistema Nuevo | 30 minutos | Sí |
| 3. Restauración de Base de Datos | 1-2 horas | Sí |
| 4. Restauración de Aplicación | 1 hora | Sí |
| 5. Reactivación de Integraciones | 30 minutos | Sí |
| 6. Validación y Pruebas | 1 hora | Sí |
| 7. Reactivación de Servicio | 30 minutos | Sí |
| TOTAL | 4-5 horas | |

**Tiempo Máximo de Reversión:** 6 horas  
**Tiempo Objetivo:** 4 horas

---

## 6. Roles y Responsabilidades en Rollback

| Rol | Responsable | Contacto | Responsabilidades |
|-----|-------------|----------|-------------------|
| Líder de Rollback | Gerente de Proyecto | [Email/Tel] | Decisión final, comunicación, coordinación |
| DBA Senior | [Nombre] | [Email/Tel] | Restauración de base de datos |
| Administrador IT | [Nombre] | [Email/Tel] | Restauración de servidores y aplicaciones |
| Desarrollador Backend | [Nombre] | [Email/Tel] | Validación de integraciones |
| Contabilidad/Finanzas | [Nombre] | [Email/Tel] | Validación de datos financieros |
| Soporte Técnico | [Nombre] | [Email/Tel] | Atención a usuarios |

---

## 7. Puntos de No Retorno

**ATENCIÓN:** Después de las siguientes acciones, el rollback puede ser más complejo:

| Hora desde Go-Live | Acción | Complejidad de Rollback |
|--------------------|--------|-------------------------|
| +6 horas | Primeras transacciones reales de clientes | Media |
| +24 horas | Generación de facturas oficiales | Alta |
| +72 horas | Cierre contable del día | Muy Alta |
| +7 días | Integración completa con sistemas externos | Crítica |

**Recomendación:** Ejecutar rollback dentro de las primeras **12 horas** del Go-Live para minimizar impacto.

---

## 8. Checklist Pre-Go-Live de Preparación para Rollback

Antes del Go-Live, VERIFICAR:

```
□ Backup completo de base de datos legacy ejecutado y validado
□ Snapshot del servidor de producción legacy creado
□ Código fuente de versión anterior en repositorio Git taggeado
□ Archivos de configuración legacy respaldados
□ Certificados SSL legacy respaldados
□ Scripts de rollback probados en ambiente QA
□ Equipo de rollback capacitado y disponible 24/7
□ Canal de comunicación de emergencia activado
□ Plantillas de comunicación preparadas
□ Contactos de emergencia actualizados
□ Plan de rollback impreso y disponible físicamente
□ Accesos de emergencia a servidores validados
```

---

## 9. Post-Rollback: Análisis de Causa Raíz

Después de ejecutar el rollback, **OBLIGATORIO**:

**1. Reunión Post-Mortem** (dentro de 24 horas)
- Documentar cronología de eventos
- Identificar causa raíz del fallo
- Responsables del análisis

**2. Informe Ejecutivo** (dentro de 48 horas)
- Resumen para Comité Directivo
- Lecciones aprendidas
- Plan de acción correctivo

**3. Plan de Re-Intento** (dentro de 1 semana)
- Correcciones implementadas
- Nuevo cronograma de Go-Live
- Pruebas adicionales requeridas

---

## 10. Contactos de Emergencia

| Rol | Nombre | Email | Teléfono | Horario |
|-----|--------|-------|----------|---------|
| Gerente de Proyecto | [Nombre] | [Email] | [Tel] | 24/7 |
| DBA Senior | [Nombre] | [Email] | [Tel] | 24/7 |
| Administrador IT | [Nombre] | [Email] | [Tel] | 24/7 |
| Comité Directivo | [Nombre] | [Email] | [Tel] | 8am-10pm |
| Proveedor/Soporte | [Empresa] | [Email] | [Tel] | 24/7 |

---

**Elaborado por:** Gerente de Proyecto TI  
**Revisado por:** DBA Senior, Comité Directivo  
**Aprobado por:** Gerencia General  
**Fecha:** 24/10/2025  
**Versión:** 1.0  
**Próxima Revisión:** Pre-Go-Live (14/04/2026)

---

**NOTA IMPORTANTE:** Este plan debe ser PROBADO en ambiente QA al menos 1 semana antes del Go-Live real. La prueba de rollback es OBLIGATORIA para validar tiempos y procedimientos.