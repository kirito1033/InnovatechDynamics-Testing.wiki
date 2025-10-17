<body>
    <h2>Métricas del Sprint</h2>
    <ul>
        <li>Velocidad del equipo: 45 story points</li>
        <li>Casos de prueba ejecutados: 33</li>
        <li>Casos aprobados: 23 (70%)</li>
        <li>Casos fallidos: 10 (30%)</li>
        <li>Defectos críticos detectados: 5</li>
        <li>Cobertura de requisitos (RE): 100%</li>
        <li>Cobertura de pruebas automatizadas: 60%</li>
        <li>Deuda técnica estimada: 3 días</li>
    </ul>

    <h2>Qué salió bien</h2>
    <ul>
        <li>Ejecución completa del 100% de los casos planificados dentro del periodo del sprint.</li>
        <li>Comunicación constante con desarrollo para priorizar defectos críticos.</li>
        <li>Correcta validación de módulos Home, Productos y Carrito, con resultados estables y sin defectos bloqueantes.</li>
        <li>Cobertura total de los 22 requisitos del RFP, logrando trazabilidad completa.</li>
    </ul>

    <h2>Qué mejorar</h2>
    <ul>
        <li>Aumentar el porcentaje de automatización de pruebas a más del 80%.</li>
        <li>Mejorar las pruebas de seguridad en validaciones de entrada y archivos.</li>
        <li>Revisar la estrategia de pruebas de integración, especialmente en módulos interdependientes (Login → Roles → Productos → Pedidos).</li>
        <li>Optimizar la configuración de SMTP en QA para evitar bloqueos de pruebas funcionales.</li>
    </ul>

    <h2>Problemas identificados</h2>
    <ul>
        <li>BUG-001 – Recuperación de contraseña no envía correo → Impacto: Crítico</li>
        <li>BUG-002 – Registro permite correos duplicados → Impacto: Alto</li>
        <li>BUG-003 – Stock negativo permitido en inventario → Impacto: Crítico</li>
        <li>BUG-004 – Contraseñas débiles aceptadas sin validación → Impacto: Alto</li>
        <li>BUG-005 – Subida de archivos sin validación (riesgo de malware) → Impacto: Crítico</li>
    </ul>

    <h2>Plan de Acción</h2>
    <table border="1">
        <thead>
            <tr>
                <th>Acción</th>
                <th>Responsable</th>
                <th>Fecha Límite</th>
                <th>Estado</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>Corregir configuración SMTP y validar envío de correos de recuperación</td>
                <td>Dev Backend</td>
                <td>10/10/2025</td>
                <td>Pendiente</td>
            </tr>
            <tr>
                <td>Aplicar validación única en registro de usuarios</td>
                <td>Dev Backend</td>
                <td>10/10/2025</td>
                <td>Pendiente</td>
            </tr>
            <tr>
                <td>Implementar control de stock negativo en inventarios</td>
                <td>Dev Backend</td>
                <td>10/10/2025</td>
                <td>En progreso</td>
            </tr>
            <tr>
                <td>Fortalecer reglas de validación de contraseñas (mínimo 8 caracteres, símbolos, mayúsculas)</td>
                <td>Dev Frontend</td>
                <td>12/10/2025</td>
                <td>Pendiente</td>
            </tr>
            <tr>
                <td>Agregar filtro de archivos y validación MIME para subida segura</td>
                <td>Dev Backend</td>
                <td>12/10/2025</td>
                <td>Pendiente</td>
            </tr>
            <tr>
                <td>Ejecutar regresión post-fixes críticos antes del 15/10</td>
                <td>QA Team</td>
                <td>15/10/2025</td>
                <td>Planificado</td>
            </tr>
        </tbody>
    </table>

    <h2>Compromisos para el próximo sprint</h2>
    <ul>
        <li>Aumentar cobertura automatizada al 80% (módulos críticos).</li>
        <li>Reducir defectos críticos a máximo 2 por sprint.</li>
        <li>Implementar validaciones OWASP Top 10 en autenticación y archivos.</li>
        <li>Ejecutar testing post-fixes y validación UAT antes del 20/10/2025.</li>
    </ul>

    <h2>Participantes</h2>
    <ul>
        <li>Cristian Osorio – QA Lead</li>
        <li>Andrea Cifuentes – QA Analyst</li>
        <li>Patric Patterson – Dev Backend</li>
        <li>Venesha Taylor – Product Owner</li>
        <li>Anthony Saupe – DevOps Engineer</li>
    </ul>

    <h2>Conclusión</h2>
    <p>El sprint logró cumplir con la ejecución total del plan de pruebas, pero los defectos críticos en autenticación, inventarios y seguridad impiden el despliegue a producción.</p>
    <p>El sistema se mantiene en estado “Con Observaciones”, pendiente de resolución de los 5 defectos reportados en JIRA (INNO-TEST-001).</p>

</body>
</html>