# tugerente-newsletter-img

Repo público que solo aloja las imágenes de cada edición de "Gerente al día" (GitHub Pages), para que se vean en los correos de Kit. Lo llena `scripts/kit.py` del repo privado `~/GitHub/tugerente-newsletter`.

## Layout

- `e/AAAA-MM-DD/`: imágenes comprimidas de esa edición. URL pública: `https://fredai123.github.io/tugerente-newsletter-img/e/AAAA-MM-DD/<archivo>`.
- `.nojekyll`: GitHub Pages sirve los archivos tal cual.

## Non-goals

- Nada más que imágenes ya publicadas en un correo: ni textos, ni datos de contactos, ni `edicion.json`, ni claves.
- No se borra una edición de menos de 6 meses: un correo viejo perdería sus imágenes.

## Git

Modo main automático (Freddy, 2026-12-06): cada edición sube sus imágenes con commit y push directo a main, sin PR, porque el envío diario no puede esperar una revisión y lo que se publica ya va en un correo aprobado. Cualquier otro cambio se commitea solo cuando Freddy lo pide. Límites de GitHub Pages: 1 GB de sitio y 100 GB al mes de tráfico; antes de llegar a 1 GB se borran las ediciones de más de 6 meses.
