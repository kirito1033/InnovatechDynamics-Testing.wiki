extracción paginada desde MySQL origen, transformaciones por tabla, carga idempotente en MySQL destino con upsert, transacciones y verificación.

### 1) Conexiones PDO

```php
<?php
function pdo_mysql($host, $port, $db, $user, $pass) {
  $dsn = "mysql:host=$host;port=$port;dbname=$db;charset=utf8mb4";
  $opt = [
    PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
    PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
    PDO::MYSQL_ATTR_INIT_COMMAND => "SET time_zone = '+00:00'"
  ];
  return new PDO($dsn, $user, $pass, $opt);
}

$src = pdo_mysql("ba5y5n8oyxxeexbybziu-mysql.services.clever-cloud.com", 3306, "ba5y5n8oyxxeexbybziu", "user_src", "pass_src");
$dst = pdo_mysql("servidor-destino.com", 3306, "ecommerce_nuevo", "user_dst", "pass_dst");
```


### 2) Extracción paginada genérica

```php
function extract_batch(PDO $pdo, string $table, int $offset, int $limit): array {
  $stmt = $pdo->prepare("SELECT * FROM `$table` ORDER BY 1 LIMIT :lim OFFSET :off");
  $stmt->bindValue(':lim', $limit, PDO::PARAM_INT);
  $stmt->bindValue(':off', $offset, PDO::PARAM_INT);
  $stmt->execute();
  return $stmt->fetchAll();
}
```


### 3) Transformaciones por tabla (ejemplos)

```php
function transform_row(string $table, array $row): array {
  switch ($table) {
    case 'usuario':
      if (isset($row['correo'])) $row['correo'] = strtolower(trim($row['correo']));
      if (empty($row['direccion'])) $row['direccion'] = 'Sin especificar';
      break;
    case 'productos':
      if (isset($row['precio'])) $row['precio'] = max(0, (int)$row['precio']);
      if (isset($row['existencias'])) $row['existencias'] = max(0, (int)$row['existencias']);
      break;
    case 'ofertas':
      if (!empty($row['fechaini'])) $row['fechaini'] = date('Y-m-d H:i:s', strtotime($row['fechaini']));
      if (!empty($row['fechafin'])) $row['fechafin'] = date('Y-m-d H:i:s', strtotime($row['fechafin']));
      break;
  }
  return $row;
}
```


### 4) Carga idempotente (UPSERT)

```php
function upsert(PDO $pdo, string $table, array $row, array $pkCols) {
  $cols = array_keys($row);
  $placeholders = array_map(fn($c) => ":$c", $cols);
  $updates = array_map(fn($c) => "`$c`=VALUES(`$c`)", array_diff($cols, $pkCols));
  $sql = "INSERT INTO `$table` (`".implode('`,`',$cols)."`) VALUES (".implode(',',$placeholders).") ".
         "ON DUPLICATE KEY UPDATE ".implode(',', $updates);
  $stmt = $pdo->prepare($sql);
  foreach ($row as $c=>$v) $stmt->bindValue(":$c", $v);
  $stmt->execute();
}
```


### 5) Orquestación (por lotes y transacciones)

```php
$tables = [
  ['name'=>'usuario','pk'=>['idusuario']],
  ['name'=>'productos','pk'=>['id']],
  ['name'=>'categoria','pk'=>['id']],
  ['name'=>'factura','pk'=>['id']],
  ['name'=>'pedido','pk'=>['id']],
  // agregar el resto de tablas...
];

foreach ($tables as $t) {
  $table = $t['name']; $pk = $t['pk'];
  $offset = 0; $limit = 1000;
  $dst->beginTransaction();
  try {
    while (true) {
      $batch = extract_batch($src, $table, $offset, $limit);
      if (!$batch) break;
      foreach ($batch as $row) {
        $row = transform_row($table, $row);
        upsert($dst, $table, $row, $pk);
      }
      $offset += $limit;
    }
    $dst->commit();
    echo "OK $table\n";
  } catch (Throwable $e) {
    $dst->rollBack();
    error_log("Error en $table: ".$e->getMessage());
    throw $e;
  }
}
```


### 6) Verificación posterior

```php
function count_table(PDO $pdo, string $table): int {
  return (int)$pdo->query("SELECT COUNT(*) FROM `$table`")->fetchColumn();
}
echo "usuarios_origen: ".count_table($src, 'usuario').PHP_EOL;
echo "usuarios_destino: ".count_table($dst, 'usuario').PHP_EOL;
```


