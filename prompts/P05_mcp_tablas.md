Quiero entender y usar el servidor MCP de mi aplicación.

1. Explícame en 5 líneas qué es un servidor MCP y para qué me sirve a mí, como farmacéutico.
2. Muéstrame dónde está configurado (opencode.json o .mcp.json) y en qué archivo está el servidor (api/app/mcp_servidor.py).
3. Usa SOLO el MCP «mi_app»: dime qué tablas tengo, qué columnas tiene cada una y cuántas filas.
4. Hazme 3 consultas útiles sobre mis datos con consultar_sql y explícame cada consulta en una frase.
5. Comprueba que el MCP es de solo lectura: intenta (con la herramienta, no con psql) un DELETE y enséñame el error.

PARA CASA (no en el taller): siguiendo el ciclo de AGENTS.md, añade una herramienta nueva que me sea útil, por ejemplo «resumen_de_la_semana: cuántos registros nuevos hay en cada tabla en los últimos 7 días». Debe aparecer a la vez en el MCP y en el asistente (api/app/herramientas.py) y llevar su prueba.
