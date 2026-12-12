# Reglas del Portal de Aviónica (miguek67/avionica)

Siempre que te pida crear, modificar o añadir un nuevo módulo HTML:
1. Guarda el nuevo archivo `.html` en la subcarpeta temática correspondiente (`fta/`, `arquitecturas/` o `radionavegacion/`) usando solo minúsculas, números y guiones bajos (`_`), sin espacios, paréntesis ni tildes.
2. Añade esta línea justo debajo de `<title>` en el `<head>` del nuevo archivo:
   `<link rel="icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><text y='.9em' font-size='90'>✈️</text></svg>">`
3. Actualiza `index.html` añadiendo el objeto correspondiente en el array `PAGES` con la ruta relativa exacta en `file` (ej. `fta/mi_modulo.html`), respetando las categorías (`fta`, `arch` o `radio`) y su `categoryName` exacto.
4. Comprueba que la sintaxis de `PAGES` es válida y que todos los enlaces apuntan a archivos existentes.