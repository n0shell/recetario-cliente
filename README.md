# Recetario

Web pública de recetas caseras paso a paso, con ingredientes que se ajustan según los comensales. Es un sitio estático (HTML, CSS y JavaScript sin dependencias) publicado con GitHub Pages en [n0shell.github.io/recetario-cliente](https://n0shell.github.io/recetario-cliente/).

## Cómo funciona

- `data/index.json`: índice de recetas publicadas y categorías.
- `data/recipes/<slug>/receta.json`: datos de cada receta e imágenes.
- `recetas/<slug>/index.html`: página estática de cada receta (enlaces bonitos y SEO).
- `assets/js/config.js`: nombre del sitio y dirección pública. No pongas secretos aquí: todo es público.

Las recetas se publican desde el panel de administración, que actualiza el índice, las páginas y `sitemap.xml`.

## Probar en local

```sh
npx serve .
```

## Licencia

[GPL-3.0](LICENSE)
