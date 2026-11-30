# Carlitos El Espetaperro · Poemas

Edición digital, en homenaje, de los poemas que Carlitos El Espetaperro publicó entre 2007 y 2016 en
https://www.deviantart.com/el-espetaperro

- `index.html`: la web-libro (portada, índice, lector poema a poema, Carlitos, colofón, libro completo imprimible).
- `poemas.js`: los 133 poemas, ordenados por sus carpetas (Cuentos con humo, Guardabrisa Evo, Pavesa,
  Miranda lucerna, Orian et Jade, Otros) y los poemas sueltos por fecha. Cada uno enlaza a su original.
- `carlitos-el-espetaperro-poemas.pdf`: el libro maquetado en A5 para descargar.
- `img/`: fotos.

Para añadir una presentación, escribe el HTML en `"presentacion":""` al final de `poemas.js`.

Publicar en GitHub Pages: sube estos archivos a un repositorio y activa Settings → Pages → Deploy from branch → main / root.

## Escuchar los poemas
Cada poema tiene un botón "Escuchar" que lo lee con la voz del navegador (en español de México si el dispositivo la tiene).
Para poner grabaciones reales: sube el audio a `audio/` y añádelo en `grabaciones.js`; ese poema mostrará la grabación y el nombre de quien lee.
