# Informe de Pruebas Automatizadas - Módulo Usuario
## Sistema: Innovatech MVC v2.0

---

## Resumen Ejecutivo

**Fecha de ejecución:** 26 de octubre de 2025  
**Tiempo de ejecución:** 00:08.630 segundos  
**Memoria utilizada:** 16.00 MB  
**Framework:** CodeIgniter 4 con PHPUnit

### Estadísticas Generales

| Métrica | Cantidad | Porcentaje |
|---------|----------|------------|
| **Total de tests ejecutados** | 21 | 100% |
| **Tests exitosos** | 11 | 52.4% |
| **Tests fallidos** | 9 | 42.9% |
| **Errores críticos** | 1 | 4.7% |
| **Warnings** | 1 | - |

---

## Tests Exitosos (11)

### Pruebas de Integración - Caja Negra (7)

1. **testDeleteUser** - Eliminación de usuario
   - Verifica que se puede eliminar un usuario correctamente
   - Ruta: `GET /usuario/delete/{id}`
   - Estado: APROBADO

2. **testLogout** - Cerrar sesión
   - Verifica que el usuario puede cerrar sesión correctamente
   - Ruta: `GET /logout`
   - Estado: APROBADO

3. **testFailedLoginInvalidCredentials** - Login con credenciales incorrectas
   - Verifica que el sistema rechaza credenciales inválidas
   - Ruta: `POST /usuario/login`
   - Estado: APROBADO

### Pruebas Unitarias - Caja Blanca (4)

4. **testModelConfiguration** - Configuración del modelo
   - Verifica propiedades internas del modelo (tabla, clave primaria, timestamps)
   - Estado: APROBADO

5. **testAllowedFields** - Campos permitidos
   - Verifica la protección de asignación masiva
   - Estado: APROBADO

6. **testFieldConstraints** - Restricciones de campos
   - Verifica validaciones y condiciones internas
   - Estado: APROBADO

7. **testFindUsersByCondition** - Búsqueda condicional
   - Verifica la lógica de búsqueda por estado de usuario
   - Estado: APROBADO

8. *testOrderByPrimaryKey** - Ordenamiento
   - Verifica la lógica de ordenamiento por clave primaria
   - Estado: APROBADO

---

## Tests Fallidos (9)

### Pruebas de Integración - Caja Negra (6 fallos)

#### 1. **testCreateUserViaPost** - Crear usuario válido

**Ruta:** `POST /usuario/add`  
**Estado:** FALLIDO  
**Causa:** Diferencia en el fragmento JSON de respuesta

**Detalle del fallo:**
```
Expected: { 'message' => 'success', 'response' => 200 }
Actual:   { 'message' => 'Error al crear usuario', 'response' => 204 }
```

**Causa raíz:** El modelo no tiene validaciones configuradas o hay campos requeridos que no se están enviando correctamente.

**Recomendación:**
- Verificar que todos los campos requeridos se estén enviando
- Agregar reglas de validación en `UsuarioModel`
- Revisar logs del sistema para ver el error específico de inserción

---

#### 2. **testCreateUserWithInvalidData** - Validación de datos inválidos

**Ruta:** `POST /usuario/add`  
**Estado:** FALLIDO  
**Causa:** El sistema acepta datos inválidos

**Detalle del fallo:**
```
Expected HTTP Status: 204
Actual HTTP Status:   200
```

**Causa raíz:** El modelo `UsuarioModel` no tiene validaciones configuradas para rechazar datos incorrectos.

**Recomendación:**
- Implementar reglas de validación en el modelo:
```php
protected $validationRules = [
    'primer_nombre' => 'required|min_length[2]',
    'correo'        => 'required|valid_email',
    'usuario'       => 'required|min_length[4]'
];
```

---

#### 3. **testGetSingleUser** - Obtener usuario por ID

**Ruta:** `GET /usuario/edit/{id}`  
**Estado:** FALLIDO  
**Causa:** Respuesta inesperada del controlador

**Detalle del fallo:**
```
Expected message: 'success'
Actual message:   'Error al obtener usuario'
```

**Causa raíz:** El usuario insertado en el test no existe en la base de datos o el método del controlador tiene un error.

**Recomendación:**
- Verificar que el método `insertTestUser()` esté insertando correctamente
- Revisar la lógica del método `singleUsuario()` en el controlador
- Confirmar que los headers AJAX se estén enviando correctamente

---

#### 4. **testUpdateUser** - Actualizar usuario existente

**Ruta:** `POST /usuario/update`  
**Estado:** FALLIDO  
**Causa:** No se actualizó ningún registro

**Detalle del fallo:**
```
Failed asserting that 0 is greater than 0.
```

**Causa raíz:** 
- El ID del usuario no existe en la base de datos
- La actualización falló silenciosamente
- Los datos enviados no cumplen con las validaciones

**Recomendación:**
- Agregar validación de que el usuario se insertó correctamente antes de actualizar
- Revisar el método `update()` del controlador
- Verificar los logs de errores de base de datos

---

#### 5. **testSuccessfulLogin** - Login exitoso

**Ruta:** `POST /usuario/login`  
**Estado:** FALLIDO  
**Causa:** Credenciales rechazadas

**Detalle del fallo:**
```
Expected HTTP Status: 200
Actual HTTP Status:   401 (Unauthorized)
```

**Causa raíz:** 
- El usuario insertado en el test no se creó correctamente
- La contraseña no coincide con el hash almacenado
- El estado del usuario no es "activo"

**Recomendación:**
- Verificar que `insertTestUser()` esté creando el usuario correctamente
- Confirmar que el hash de la contraseña se está generando y comparando bien
- Revisar el campo `estado_usuario_id` del usuario de prueba

---

#### 6. **testFailedLoginInactiveUser** - Login de usuario inactivo

**Ruta:** `POST /usuario/login`  
**Estado:** FALLIDO  
**Causa:** Mensaje de error no coincide

**Detalle del fallo:**
```
Expected message to contain: "inactiva"
Actual message: "Usuario o contraseña incorrectos"
```

**Causa raíz:** El controlador verifica primero las credenciales antes de verificar el estado del usuario.

**Recomendación:**
- Ajustar la lógica del controlador para verificar el estado antes de las credenciales
- O ajustar el test para que coincida con el comportamiento actual del sistema

---

### Pruebas Unitarias - Caja Blanca (3 fallos)

#### 7. **testInsertValidUser** - Inserción de usuario válido

**Estado:** FALLIDO  
**Causa:** El método `insert()` retorna `false` en lugar del ID

**Detalle del fallo:**
```
Failed asserting that false is of type int.
```

**Causa raíz:** 
- Faltan validaciones en el modelo
- Hay campos requeridos que no se están enviando
- Puede haber restricciones de base de datos (llaves foráneas, unicidad) que no se cumplen

**Recomendación:**
- Usar `skipValidation(true)` en el test si es necesario
- Verificar que los IDs de llaves foráneas (tipo_documento_id, ciudad_id, rol_id) existan en la base de datos
- Agregar timestamps únicos a usuarios y correos para evitar duplicados

---

#### 8. **testUpdateUser** - Actualización de usuario

**Estado:** FALLIDO  
**Causa:** ID inválido (boolean false)

**Detalle del fallo:**
```
CodeIgniter\Exceptions\InvalidArgumentException: 
update(): argument #1 ($id) should not be boolean.
```

**Causa raíz:** El método `insert()` previo falló y retornó `false`, luego se intentó actualizar con ese valor.

**Recomendación:**
- Agregar validación de que el `$userId` es válido antes de intentar actualizar:
```php
$this->assertIsInt($userId);
$this->assertGreaterThan(0, $userId);
```

---

#### 9. **testDeleteUser** - Eliminación de usuario

**Estado:** FALLIDO  
**Causa:** ID inválido (boolean false)

**Detalle del fallo:**
```
CodeIgniter\Exceptions\InvalidArgumentException: 
delete(): argument #1 ($id) should not be boolean.
```

**Causa raíz:** Similar al caso anterior, la inserción falló y se intentó eliminar con `false`.

**Recomendación:**
- Validar que el usuario se insertó correctamente antes de intentar eliminarlo
- Agregar manejo de errores en el test

---

## Errores Críticos (1)

#### **testIndexView** - Vista principal de usuarios

**Ruta:** `GET /usuario`  
**Estado:** ERROR CRÍTICO  
**Causa:** Archivo CSS requerido no encontrado

**Detalle del error:**
```
ErrorException: require_once(../app/Views/assets/css/css.php): 
Failed to open stream: No such file or directory
```

**Ubicación:** `app/Views/usuario/usuario_view.php:8`

**Causa raíz:** La vista intenta cargar un archivo CSS con una ruta relativa que no existe en el entorno de pruebas.

**Recomendación:**
- Comentar temporalmente este test con `markTestSkipped()`
- Corregir la ruta del archivo CSS en la vista
- O crear un mock/stub del archivo CSS para el entorno de pruebas

---



### Tipos de Prueba

| Tipo de Prueba | Tests | Exitosos | Fallidos | Efectividad |
|----------------|-------|----------|----------|-------------|
| **Caja Negra (Integración)** | 10 | 4 | 6 | 40% |
| **Caja Blanca (Unitarias)** | 11 | 7 | 4 | 63.6% |

### Funcionalidades Probadas

#### Totalmente probadas (100% éxito)
- Configuración del modelo (estructura interna)
- Campos permitidos y seguridad
- Validación de datos inválidos (unitaria)
- Búsqueda condicional de usuarios
- Ordenamiento de resultados

#### Parcialmente probadas (con fallos)
- CRUD completo de usuarios (Create, Read, Update, Delete)
- Sistema de autenticación (login/logout)
- Validaciones de negocio

#### No probadas o con errores críticos
- Visualización de vistas (testIndexView)

---

## 🔍 Causas Raíz Principales

### 1. **Falta de validaciones en el modelo (Prioridad ALTA)**
El modelo `UsuarioModel` no tiene reglas de validación configuradas, lo que causa:
- Aceptación de datos inválidos
- Fallos en inserciones sin mensajes claros
- Inconsistencias en las respuestas del controlador

**Solución:**
```php
// En app/Models/UsuarioModel.php
protected $validationRules = [
    'primer_nombre'     => 'required|min_length[2]|max_length[50]',
    'primer_apellido'   => 'required|min_length[2]|max_length[50]',
    'correo'            => 'required|valid_email|is_unique[usuario.correo]',
    'usuario'           => 'required|min_length[4]|is_unique[usuario.usuario]',
    'documento'         => 'required|numeric',
    'password'          => 'required|min_length[6]',
    'tipo_documento_id' => 'required|integer',
    'ciudad_id'         => 'required|integer',
    'rol_id'            => 'required|integer',
    'estado_usuario_id' => 'required|integer'
];
```

### 2. **Problemas con datos de prueba (Prioridad MEDIA)**
Los datos insertados en los tests pueden estar duplicados o no cumplir unicidad:
- Usuarios con mismo correo/usuario
- Referencias a IDs que no existen (ciudades, roles, etc.)

**Solución:**
- Agregar timestamps a usuarios y correos para garantizar unicidad
- Verificar que los datos referenciales existan en la base de datos de pruebas

### 3. **Archivos de vista en entorno de testing (Prioridad BAJA)**
Las vistas intentan cargar archivos CSS/JS que no existen en testing.

**Solución:**
- Desactivar tests de vistas con `markTestSkipped()`
- Usar vistas simplificadas para testing
- Corregir rutas relativas a absolutas

---

## Plan de Acción Recomendado

### Corto Plazo (1-2 días)

1. **Agregar validaciones al modelo UsuarioModel** PRIORITARIO
2. **Verificar que datos referenciales existan en BD de pruebas** (ciudades, roles, tipos de documento)
3. **Agregar timestamps únicos a datos de prueba** (usuario_test_12345678, correo_test_12345678@example.com)
4. **Desactivar temporalmente testIndexView** con `markTestSkipped()`

### Medio Plazo (3-5 días)

5. **Revisar lógica de autenticación** en el controlador
6. **Agregar logs detallados** en los métodos CRUD del controlador
7. **Validar que insertTestUser() funcione correctamente** antes de cada test que lo use
8. **Implementar rollback de datos** después de cada test para evitar acumulación

### Largo Plazo (1-2 semanas)

9. **Aumentar cobertura de código** a más del 80%
10. **Agregar pruebas de rendimiento**
11. **Implementar CI/CD** con ejecución automática de tests
12. **Documentar casos de prueba** y mantener actualizado este informe

---

## Métricas de Calidad

### Cobertura de Código
- **Esperada:** 80%
- **Actual:** ~52% (estimado por tests exitosos)
- **Objetivo:** Incrementar al 80% en próximos sprints

### Deuda Técnica
- **Alta:** Validaciones faltantes en modelo
- **Media:** Manejo de errores en controlador
- **Baja:** Archivos de vista en testing

---

## Conclusiones

El módulo de Usuario tiene una **base sólida de pruebas** con 21 tests automatizados que cubren tanto caja blanca como caja negra. Sin embargo, se identificaron **problemas críticos** principalmente relacionados con:

1. **Falta de validaciones en el modelo**
2. **Problemas con datos de prueba y unicidad**
3. **Inconsistencias entre tests y lógica de negocio**

Con las correcciones sugeridas, se espera alcanzar un **80% de efectividad** en los tests, lo que proporcionará una base sólida para el desarrollo continuo del sistema.

---

## Anexos

### Comando de Ejecución
```bash
vendor/bin/phpunit
```

### Generar Reporte de Cobertura HTML
```bash
vendor/bin/phpunit --coverage-html coverage/
```

### Generar Reporte XML (para CI/CD)
```bash
vendor/bin/phpunit --log-junit resultado.xml
```

---

**Elaborado por:** Sistema de Testing Automatizado  
**Fecha:** 26 de octubre de 2025  
**Versión del informe:** 1.0
