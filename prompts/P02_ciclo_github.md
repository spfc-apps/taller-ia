Quiero un cambio pequeño en mi aplicación: [ESCRIBA AQUÍ EL CAMBIO. Ejemplo: «que la tabla de cálculos guardados muestre también la fecha y la hora de cada cálculo»].

Hazlo siguiendo EXACTAMENTE el ciclo de AGENTS.md, y avísame en cada paso de lo que haces:
1. Crea el issue con qué quiero y cómo sabré que está hecho.
2. Crea la rama desde main.
3. Escribe primero la prueba y después el cambio.
4. Pasa las pruebas, comprueba la API y mira la pantalla con el navegador.
5. Haz el commit en español (Conventional Commits) añadiendo los archivos por su nombre.
6. Abre el pull request con «Closes #N» al final.
7. Espera a que GitHub Actions pase (`gh pr checks --watch`). Si falla, arréglalo en la misma rama.
8. PARA antes del merge: yo reviso el pull request en la web («Files changed») y pulso «Squash and merge». Cuando te diga «hecho», vuelve a main y actualiza (`git switch main && git pull`).

Al final dame los enlaces del issue y del pull request.
