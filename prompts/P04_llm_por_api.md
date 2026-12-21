Quiero que el asistente de mi aplicación funcione con un modelo de IA por API.

Explícame primero, en 6 líneas, cómo funciona: qué es una API, qué es una clave, por qué la clave va como secreto (o en .env) y nunca en el código ni en esta conversación, y qué datos salen hacia el proveedor.

Después guíame paso a paso (yo haré lo que haya que hacer en la web y escribiré la clave yo mismo):
1. Crear una cuenta en openrouter.ai y una clave en openrouter.ai/keys (con un tope de gasto de 0 USD si la web lo permite).
2. Guardar la clave donde corresponde. En Codespaces: GitHub → mi repositorio → Settings → Secrets and variables → Codespaces → New repository secret, con el nombre LLM_API_KEY; después reiniciar el Codespace. En mi portátil: pegarla en el fichero .env, en LLM_API_KEY. NO me pidas la clave ni la escribas tú.
3. Reiniciar la API: `docker compose up -d api`, y comprobar que la variable llega sin enseñarla: `docker compose exec -T api sh -c 'test -n "$LLM_API_KEY" && echo "clave cargada" || echo "falta la clave"'`.
4. Comprobar `curl -s http://localhost:8000/api/asistente/estado`.
5. Hacer una pregunta de prueba desde la pantalla (botón «IA», abajo a la derecha): «¿Qué tablas tengo y cuántas filas tiene cada una?».

Luego enséñame cómo cambiar de modelo o de proveedor sin tocar el código (LLM_BASE_URL, LLM_MODEL), con tres ejemplos: OpenRouter gratis, Ollama local y un proveedor de pago. Recuérdame que con datos de pacientes reales no se usa ningún modelo gratuito.
