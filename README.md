# blog-content

Artículos del blog de mariovasco.me. La web lee `posts.json` y los `.md` desde GitHub Pages; no hace falta compilar ni subir nada a S3.

- `posts.json`: lista de artículos.
- `posts/<slug>.md`: texto en español. `posts/en/<slug>.md`: texto en inglés.
- `covers/<slug>.svg`: portada 1200x675.
- `.nojekyll`: no borrar; sin él GitHub Pages no sirve los `.md` tal cual.

Entrada de `posts.json`:

```json
{
  "slug": "mi-articulo",
  "title": "Título en español",
  "description": "Resumen en español",
  "en": { "title": "English title", "description": "English summary" },
  "date": "2026-12-29",
  "tags": ["IA", "Desarrollo"],
  "readTime": 3,
  "image": "covers/mi-articulo.svg",
  "category": "Desarrollo"
}
```

Categorías: Industria, Desarrollo, Carrera, Inteligencia Artificial, Herramientas.
El lector de markdown de la web es sencillo: evitar bloques de código de varias líneas, tablas y listas anidadas.
