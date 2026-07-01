# Cumple Web

Pagina de cumpleanos interactiva en un solo archivo HTML, con animaciones, musica, efectos visuales y una escena tipo pixel-art.

## Demo

[Ver pagina publicada](https://jorgemountain.github.io/cumple-web/)

## Caracteristicas

- Experiencia interactiva con canvas y animaciones.
- Imagenes, audios, fuentes y librerias embebidas en `index.html`.
- Funcionamiento como archivo autocontenido.
- Publicacion automatica con GitHub Pages.

## Estructura

```text
.
|-- index.html
|-- README.md
`-- .github/workflows/deploy-pages.yml
```

## Notas

Los navegadores modernos pueden bloquear la reproduccion automatica de audio hasta que el usuario interactue con la pagina. El sitio intenta iniciar la musica y mantiene compatibilidad con el primer toque o clic del usuario.

## Tecnologias

- HTML
- CSS
- JavaScript
- p5.js
- GitHub Pages
