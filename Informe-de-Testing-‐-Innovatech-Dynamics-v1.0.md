<html>
<body>
<!--StartFragment--><h1 data-start="177" data-end="228"><strong data-start="179" data-end="228">Informe de Testing - Innovatech Dynamics v1.0</strong></h1>
<h2 data-start="230" data-end="254"><strong data-start="233" data-end="254">Resumen Ejecutivo</strong></h2>
<ul data-start="255" data-end="434">
<li data-start="255" data-end="304">
<p data-start="257" data-end="304"><strong data-start="257" data-end="277">Período cubierto</strong>: 01/10/2025 - 15/10/2025</p>
</li>
<li data-start="305" data-end="339">
<p data-start="307" data-end="339"><strong data-start="307" data-end="325">Estado general</strong>: ✅ Aprobado</p>
</li>
<li data-start="340" data-end="434">
<p data-start="342" data-end="434"><strong data-start="342" data-end="359">Recomendación</strong>: Implementar el sistema tras corregir los defectos críticos encontrados.</p>
</li>
</ul>
<hr data-start="436" data-end="439">
<h2 data-start="441" data-end="467"><strong data-start="444" data-end="467">Alcance del Testing</strong></h2>
<p data-start="468" data-end="499"><strong data-start="468" data-end="497">Funcionalidades cubiertas</strong></p>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Módulo | Funciones probadas
-- | --
Inventario | Agregar, actualizar, eliminar productos
Ventas | Gestión de pedidos, facturación, seguimiento
PQRS | Recepción y seguimiento de solicitudes
Login | Inicio de sesión, recuperación de contraseña

</div></div>
<hr data-start="1549" data-end="1552">
<h2 data-start="1554" data-end="1582"><strong data-start="1557" data-end="1582">Hallazgos Importantes</strong></h2>
<h3 data-start="1584" data-end="1607"><strong data-start="1588" data-end="1607">Issues Críticos</strong></h3>
<ol data-start="1608" data-end="1923">
<li data-start="1608" data-end="1754">
<p data-start="1611" data-end="1654">Error al eliminar productos en Inventario</p>
<ul data-start="1658" data-end="1754">
<li data-start="1658" data-end="1679">
<p data-start="1660" data-end="1679"><strong data-start="1660" data-end="1671">Impacto</strong>: Alto</p>
</li>
<li data-start="1683" data-end="1754">
<p data-start="1685" data-end="1754"><strong data-start="1685" data-end="1702">Recomendación</strong>: Corregir la función y agregar pruebas unitarias.</p>
</li>
</ul>
</li>
<li data-start="1756" data-end="1923">
<p data-start="1759" data-end="1818">Fallo en autenticación con múltiples intentos incorrectos</p>
<ul data-start="1822" data-end="1923">
<li data-start="1822" data-end="1844">
<p data-start="1824" data-end="1844"><strong data-start="1824" data-end="1835">Impacto</strong>: Medio</p>
</li>
<li data-start="1848" data-end="1923">
<p data-start="1850" data-end="1923"><strong data-start="1850" data-end="1867">Recomendación</strong>: Implementar bloqueo temporal y alertas de seguridad.</p>
</li>
</ul>
</li>
</ol>
<h3 data-start="1925" data-end="1948"><strong data-start="1929" data-end="1948">Recomendaciones</strong></h3>
<ol data-start="1949" data-end="2165">
<li data-start="1949" data-end="2025">
<p data-start="1952" data-end="2025">Optimizar consultas de base de datos para mejorar tiempos de respuesta.</p>
</li>
<li data-start="2026" data-end="2099">
<p data-start="2029" data-end="2099">Aumentar cobertura de pruebas unitarias al 100% en módulos críticos.</p>
</li>
<li data-start="2100" data-end="2165">
<p data-start="2103" data-end="2165">Documentar todos los flujos de usuario para futuras pruebas.</p>
</li>
</ol>
<hr data-start="2167" data-end="2170">
<h2 data-start="2172" data-end="2193"><strong data-start="2175" data-end="2193">Próximos Pasos</strong></h2>
<ul class="contains-task-list" data-start="2194" data-end="2377">
<li class="task-list-item" data-start="2194" data-end="2249">
<p data-start="2200" data-end="2249"><input disabled="" type="checkbox"> Resolver defectos críticos antes del 20/10/2025</p>
</li>
<li class="task-list-item" data-start="2250" data-end="2314">
<p data-start="2256" data-end="2314"><input disabled="" type="checkbox"> Testing de nuevas funcionalidades del módulo de reportes</p>
</li>
<li class="task-list-item" data-start="2315" data-end="2377">
<p data-start="2321" data-end="2377"><input disabled="" type="checkbox"> Revisar métricas de performance y tiempos de respuesta</p>
</li>
</ul>
<hr data-start="2379" data-end="2382">
<h2 data-start="2384" data-end="2397"><strong data-start="2387" data-end="2397">Anexos</strong></h2>
<ul data-start="2398" data-end="2522">
<li data-start="2398" data-end="2435">
<p data-start="2400" data-end="2435"><a data-start="2400" data-end="2433" class="decorated-link" rel="noopener" href="#">Reporte detallado de testing<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
</li>
<li data-start="2436" data-end="2466">
<p data-start="2438" data-end="2466"><a data-start="2438" data-end="2464" class="decorated-link" rel="noopener" href="#">Dashboard de métricas<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
</li>
<li data-start="2467" data-end="2522">
<p data-start="2469" data-end="2522"><a data-start="2469" data-end="2520" class="decorated-link" rel="noopener" href="#">Evidencias de pruebas: capturas, logs y videos</a></p></li></ul><!--EndFragment-->
</body>
</html>Informe de Testing - Innovatech Dynamics v1.0
Resumen Ejecutivo

Período cubierto: 01/10/2025 - 15/10/2025

Estado general: ✅ Aprobado

Recomendación: Implementar el sistema tras corregir los defectos críticos encontrados.

Alcance del Testing

Funcionalidades cubiertas

Módulo	Funciones probadas
Inventario	Agregar, actualizar, eliminar productos
Ventas	Gestión de pedidos, facturación, seguimiento
PQRS	Recepción y seguimiento de solicitudes
Login	Inicio de sesión, recuperación de contraseña

Funcionalidades excluidas

Módulo	Justificación
Integraciones externas	No implementadas en versión 1.0
Reportes históricos	No relevantes para pruebas actuales

Tipos de testing realizados

Unit Testing

Integration Testing

System Testing

Acceptance Testing

Resultados Clave
Métricas Principales
Métrica	Total	Pasados	Fallados	Bloqueados
Casos de prueba	50	45 (90%)	3 (6%)	2 (4%)
Defectos Encontrados
Tipo	Total	Resueltos	Pendientes
Críticos	2	1	1
Mayores	3	3	0
Moderados	2	1	1
Menores	1	0	1
Hallazgos Importantes
Issues Críticos

Error al eliminar productos en Inventario

Impacto: Alto

Recomendación: Corregir la función y agregar pruebas unitarias.

Fallo en autenticación con múltiples intentos incorrectos

Impacto: Medio

Recomendación: Implementar bloqueo temporal y alertas de seguridad.

Recomendaciones

Optimizar consultas de base de datos para mejorar tiempos de respuesta.

Aumentar cobertura de pruebas unitarias al 100% en módulos críticos.

Documentar todos los flujos de usuario para futuras pruebas.

Próximos Pasos

 Resolver defectos críticos antes del 20/10/2025

 Testing de nuevas funcionalidades del módulo de reportes

 Revisar métricas de performance y tiempos de respuesta

Anexos

[Reporte detallado de testing](https://github.com/kirito1033/InnovatechDynamics-Testing/wiki/Informe-de-Testing-%E2%80%90-Innovatech-Dynamics-v1.0/_edit#)

[Dashboard de métricas](https://github.com/kirito1033/InnovatechDynamics-Testing/wiki/Informe-de-Testing-%E2%80%90-Innovatech-Dynamics-v1.0/_edit#)

[Evidencias de pruebas: capturas, logs y videos](https://github.com/kirito1033/InnovatechDynamics-Testing/wiki/Informe-de-Testing-%E2%80%90-Innovatech-Dynamics-v1.0/_edit#)