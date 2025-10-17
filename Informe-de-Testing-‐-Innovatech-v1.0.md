<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
</head>
<body>

<div class="section">
<h1>Informe de Testing - Plataforma Web v1.0</h1>

<h2>Resumen Ejecutivo</h2>
<ul>
  <li><strong>Período cubierto:</strong> 28/09/2025 - 03/01/2025</li>
  <li><strong>Estado general:</strong> ⚠️ Condicional</li>
  <li><strong>Recomendación:</strong> Implementar correcciones antes del despliegue completo</li>
</ul>
</div>

<div class="section">
<h2>Alcance del Testing</h2>
<ul>
  <li><strong>Funcionalidades cubiertas:</strong> Inicio de sesión, registro de usuarios, recuperación de contraseña, gestión de perfil, CRUD de productos, PQRS, seguridad y validaciones</li>
  <li><strong>Funcionalidades excluidas:</strong> Integración con sistemas externos de pago</li>
  <li><strong>Tipos de testing realizados:</strong> Unit, Integration, System, Acceptance, Seguridad</li>
</ul>
</div>

<div class="section">
<h2>Resultados Clave</h2>
<h3>Métricas Principales</h3>
<ul>
  <li><strong>Total casos de prueba:</strong> 33</li>
  <li><strong>Casos pasados:</strong> 23 (≈70%)</li>
  <li><strong>Casos fallados:</strong> 10 (≈30%)</li>
  <li><strong>Casos bloqueados:</strong> 0</li>
</ul>

<h3>Defectos Encontrados</h3>
<ul>
  <li><strong>Total defectos:</strong> 10</li>
  <li><strong>Defectos críticos:</strong> 5</li>
  <li><strong>Defectos resueltos:</strong> 0</li>
  <li><strong>Defectos pendientes:</strong> 10</li>
</ul>
</div>

<div class="section">
<h2>Hallazgos Importantes</h2>
<h3>Issues Críticos</h3>
<ol>
  <li>Recuperación de contraseña falla al enviar correo
    <ul>
      <li>Impacto: Alto</li>
      <li>Recomendación: Revisar configuración de envío de correo y validación de token</li>
    </ul>
  </li>
  <li>Registro de usuario con correo duplicado no muestra error
    <ul>
      <li>Impacto: Alto</li>
      <li>Recomendación: Implementar mensaje de error al detectar correo repetido</li>
    </ul>
  </li>
</ol>

<h3>Recomendaciones</h3>
<ol>
  <li>Corregir defectos críticos antes del despliegue</li>
  <li>Agregar validaciones de seguridad y campos obligatorios</li>
  <li>Revisar funcionalidades de correo y notificaciones</li>
</ol>
</div>

<div class="section">
<h2>Próximos Pasos</h2>
<ul>
  <li class="checkbox">☐ Resolver defectos críticos antes de 10/10/2025</li>
  <li class="checkbox">☐ Plan de testing para próximas funcionalidades</li>
  <li class="checkbox">☐ Revisar métricas de performance</li>
</ul>
</div>

<div class="section">
<h2>Anexos</h2>
<ul>
  <li><a href="https://github.com/kirito1033/InnovatechDynamics-Testing/wiki/Reporte-detallado-de-testing-Plataforma-Web-v1.0">Reporte detallado de testing</a></li>
  <li><a href="https://github.com/kirito1033/InnovatechDynamics-Testing/wiki/Dashboard-de-M%C3%A9tricas-de-Calidad">Dashboard de métricas</a></li>
  <li><a href="https://docs.google.com/spreadsheets/d/1dix3__aJ0P9GfUeQQltv-KM4-3Al2-NxKeHDmZHbgZY/edit?gid=0#gid=0">Evidencia de testing (capturas, logs, videos)</a></li>
<li><a href="https://github.com/kirito1033/InnovatechDynamics-Testing/wiki/Retrospectiva-de-Calidad-%E2%80%90-Sprint-1-Innovatech-Dynamics">Retrospectiva de Calidad</a></li>
</ul>
</div>

</body>
</html>
