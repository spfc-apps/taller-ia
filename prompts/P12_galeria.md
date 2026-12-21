(Alternativa a la vía web del bloque 9, para hacerla en casa.) Quiero registrar mi aplicación en la galería de la Sociedad Peruana de Farmacia Clínica (repositorio spfc-apps/galeria-apps), siguiendo el ciclo issue → rama → pull request.

0. El token de Codespaces no puede crear repositorios: primero inicio sesión yo con `env -u GH_TOKEN -u GITHUB_TOKEN gh auth login --web` (los botones los pulso yo).
1. Haz un fork de spfc-apps/galeria-apps en mi cuenta y clónalo en una carpeta aparte (no dentro de mi aplicación): `gh repo fork spfc-apps/galeria-apps --clone`.
2. Lee su README y su plantilla de ficha (apps/_plantilla.md).
3. Crea mi ficha en apps/MI_USUARIO-MI_APLICACION.md con: nombre, problema que resuelve, para quién, qué tablas tiene, qué fuentes públicas usa, enlace a mi repositorio, estado («empezada», «en pruebas», «en uso docente») y mi nombre como autor. Pregúntame lo que no sepas. Nada de datos de pacientes.
4. Abre el pull request contra spfc-apps/galeria-apps con el título «Nueva app: [nombre]» y dame el enlace.

Recuérdame: si mi repositorio es privado, los demás verán la ficha pero no el código. Si quiero compartir el código, puedo hacerlo público (sólo si no tiene ningún dato real ni ninguna clave) o invitar a los compañeros como colaboradores.
