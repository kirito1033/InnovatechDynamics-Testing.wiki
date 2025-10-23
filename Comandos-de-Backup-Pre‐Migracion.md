## A. Comandos de Backup Pre-Migración

Descripción: backups lógicos de esquema y datos con preservación de procedimientos, funciones, triggers y eventos; verificación rápida y restauración de contingencia.[^1][^4]

### Variables de entorno

```bash
# Fuente
export SRC_HOST="ba5y5n8oyxxeexbybziu-mysql.services.clever-cloud.com"
export SRC_PORT=3306
export SRC_DB="ba5y5n8oyxxeexbybziu"
export SRC_USER="user_src"

# Destino (pre-migración: punto de recuperación)
export DST_HOST="servidor-destino.com"
export DST_PORT=3306
export DST_DB="ecommerce_nuevo"
export DST_USER="admin"

# Sello de tiempo para versionado
export STAMP=$(date +"%Y%m%d_%H%M%S")
```


### Backup de solo esquema (estructura)

```bash
mysqldump -h "$SRC_HOST" -P "$SRC_PORT" -u "$SRC_USER" -p \
  --single-transaction --routines --triggers --events \
  --no-data --databases "$SRC_DB" \
  > "backup_${SRC_DB}_schema_${STAMP}.sql"
```


### Backup completo (estructura + datos + objetos)

```bash
mysqldump -h "$SRC_HOST" -P "$SRC_PORT" -u "$SRC_USER" -p \
  --single-transaction --quick --compress \
  --routines --triggers --events \
  --add-drop-database --add-drop-table \
  --default-character-set=utf8mb4 \
  --set-gtid-purged=OFF \
  --hex-blob \
  --databases "$SRC_DB" \
  > "backup_${SRC_DB}_full_${STAMP}.sql"
```


### Backup destino pre-migración (rollback point)

```bash
mysqldump -h "$DST_HOST" -P "$DST_PORT" -u "$DST_USER" -p \
  --single-transaction --quick --compress \
  --routines --triggers --events \
  --add-drop-database --add-drop-table \
  --default-character-set=utf8mb4 \
  --set-gtid-purged=OFF \
  --hex-blob \
  --databases "$DST_DB" \
  > "backup_${DST_DB}_pre_migracion_${STAMP}.sql"
```


### Verificación post-backup

```bash
# Conteo de objetos relevantes
grep -E "^(CREATE TABLE|CREATE TRIGGER|CREATE PROCEDURE|CREATE FUNCTION|CREATE EVENT)" \
  "backup_${SRC_DB}_full_${STAMP}.sql" | wc -l

# Validar charset/collation esperado
grep -E "CHARSET=utf8mb4|CHARACTER SET utf8mb4|COLLATE" \
  "backup_${SRC_DB}_full_${STAMP}.sql" | head -n 20
```


### Restauración de contingencia (rollback)

```bash
mysql -h "$DST_HOST" -P "$DST_PORT" -u "$DST_USER" -p "$DST_DB" \
  < "backup_${DST_DB}_pre_migracion_${STAMP}.sql"
```

Notas:

- Usar usuario con privilegios: SELECT, SHOW VIEW, TRIGGER, EVENT, ROUTINE.
- Incluir --set-gtid-purged=OFF cuando haya GTID habilitado en origen.


