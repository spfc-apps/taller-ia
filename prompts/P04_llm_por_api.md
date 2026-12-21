Quiero que el asistente de mi aplicación funcione con un modelo de IA por API.

Explícame primero, en 6 líneas, cómo funciona: qué es una API, qué es una clave, por qué la clave va como secreto (o en .env) y nunca en el código ni en esta conversación, y qué datos salen hacia el proveedor.

Después guíame paso a paso (la clave ya la creé en openrouter.ai durante la preparación previa; la escribo yo, NO me la pidas):
1. Guardarla como secreto personal de Codespaces: mi foto → Settings → Codespaces → Secrets → New secret, nombre LLM_API_KEY, con acceso a este repositorio; después reiniciar el Codespace. (En mi laptop, en cambio, iría en el archivo .env, que nunca se sube.)
2. Reiniciar la API: `docker compose up -d api`.
3. Comprobar que la variable llega sin enseñarla: `docker compose exec -T api sh -c 'test -n "$LLM_API_KEY" && echo "clave cargada" || echo "falta la clave"'`.
4. Comprobar `curl -s http://localhost:8000/api/asistente/estado`.
5. Hacer una pregunta de prueba desde la pantalla (botón «IA», abajo a la derecha): «¿Qué tablas tengo y cuántas filas tiene cada una?».

Luego enséñame cómo cambiar de modelo o de proveedor sin tocar el código (LLM_BASE_URL, LLM_MODEL), con tres ejemplos: OpenRouter gratis, Ollama local (sólo en mi laptop de 8 GB o más: dentro del Codespace es demasiado lento) y un proveedor de pago. Recuérdame que los modelos gratuitos de OpenRouter no son necesariamente de retención cero, que tengo unas 50 peticiones al día (una pregunta con 3 herramientas gasta unas 4), y que con datos reales esta app no se usa.
