hojas de verificación para cada fase (QA parcial, Pre-Prod, Go-Live) con criterios de aceptación, consultas y evidencias.

### C.1 Control de calidad previo (QA parcial 10%)

| Ítem | Tabla | Criterio | Consulta/Proceso | Evidencia | Estado |
| :-- | :-- | :-- | :-- | :-- | :-- |
| 1 | usuario | Conteo igual entre origen y destino (muestra) | SELECT COUNT(*) FROM usuario WHERE idusuario IN (...); | Captura SQL |  |
| 2 | productos | Sin precios negativos | SELECT COUNT(*) FROM productos WHERE precio < 0; | Resultado 0 |  |
| 3 | pedidos | FK válidas a usuario | LEFT JOIN usuario; conteo huérfanos=0 | Captura SQL |  |
| 4 | facturas | Últimos 24 meses | fecha BETWEEN corte-24m y corte | Reporte CSV |  |

### C.2 Validación pre-producción (simulacro total)

| Ítem | Regla | Consulta | Umbral | Estado |
| :-- | :-- | :-- | :-- | :-- |
| 1 | Integridad referencial | INFORMATION_SCHEMA.KEY_COLUMN_USAGE | 0 huérfanos |  |
| 2 | Conteos por tabla | COUNT(*) origen vs destino | ±0% |  |
| 3 | Totales financieros | SUM(valortl) por mes | ±0.1% |  |
| 4 | Catálogos | Igualdad exacta | Igualdad |  |

### C.3 Go-Live (post-carga)

| Ítem | Chequeo | Script | Aceptación | Estado |
| :-- | :-- | :-- | :-- | :-- |
| 1 | Usuarios acceden | login sample | OK |  |
| 2 | Órdenes activas | SELECT WHERE estado='EN_PROCESO' | 100% presentes |  |
| 3 | Logs errores | tail -f app.log | 0 críticos |  |

