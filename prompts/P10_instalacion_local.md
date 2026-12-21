Quiero trabajar con mi aplicación en MI portátil, sin Codespaces. Mi sistema es [Windows 11 / Windows 10 / macOS] y tengo [8 / 16 / 32] GB de RAM.

Antes de instalar nada:
1. Comprueba mi equipo (sistema, RAM libre, espacio en disco, si la virtualización está activada) y dime si cumple: Docker Desktop pide 8 GB de RAM y, en Windows, WSL 2. Si no cumple, dímelo claramente y recomiéndame seguir con Codespaces.

Si cumple, guíame paso a paso, comprobando cada paso antes del siguiente:
2. Instalar Git, GitHub CLI y Docker Desktop (en Windows con winget; en Mac con los instaladores oficiales). Las ventanas de permisos, contraseñas e inicios de sesión los hago yo.
3. Iniciar sesión en GitHub con `gh auth login --web` (yo pulso los botones).
4. Traer mi repositorio: `gh repo clone MI_USUARIO/MI_REPOSITORIO` en la carpeta Documentos.
5. Copiar .env.example a .env y arrancar con `docker compose up -d`.
6. Abrir http://localhost:5173 y pasar las pruebas.
7. Comprobar que el MCP «mi_app» y el navegador funcionan desde esta IA.

Si en algún paso algo falla dos veces, para y explícame qué pasa.
