Hola. Soy farmacéutico clínico de la SPFC y no sé programar: explícame cada paso con palabras sencillas y en español.

Estamos en un GitHub Codespace de MI repositorio privado, creado desde la plantilla del taller.

1. Lee AGENTS.md y README.md y resúmeme en 5 líneas qué hay en este repositorio y qué normas vas a seguir.
2. Comprueba que la aplicación está arrancada: `docker compose ps`. Si no lo está, arráncala con `docker compose up -d` y espera a que los tres servicios estén «healthy».
3. Comprueba la API con `curl -s http://localhost:8000/api/salud` y pasa las pruebas: `docker compose exec -T api pytest -q` y `docker compose exec -T web npm test`.
4. Dime cómo abro la pantalla (pestaña «Puertos», puerto 5173) y qué debería ver.
5. Comprueba que GitHub CLI funciona en este repositorio con `gh repo view` y crea el primer issue: título «Bienvenida: mi aplicación arranca», con el resultado de las pruebas en el cuerpo. (Lo cerrará el primer pull request del bloque 3, con «Closes #1».)

No cambies ningún archivo todavía. Al terminar, dime en 3 líneas qué ha funcionado y qué no.
