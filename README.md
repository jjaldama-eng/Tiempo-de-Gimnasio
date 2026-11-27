# Tiempo de Gimnasio

Temporizador de intervalos (Inicio, Actividad y Descanso) para el gimnasio. Es una app web instalable (PWA): sin servidor, sin dependencias y sin paso de compilación. Los ejercicios se guardan en el propio móvil (localStorage) y funciona sin conexión después de la primera carga.

## Publicarla con GitHub Pages

1. Crea un repositorio nuevo en GitHub (por ejemplo `tiempo-de-gimnasio`) y sube **todo el contenido de este zip** a la raíz de la rama `main`.
   - Por terminal:
     ```bash
     git init -b main
     git add .
     git commit -m "Tiempo de Gimnasio"
     git remote add origin https://github.com/TU_USUARIO/tiempo-de-gimnasio.git
     git push -u origin main
     ```
2. En GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, rama `main`, carpeta `/ (root)`, y pulsa Save.
3. Tras uno o dos minutos la app estará en `https://TU_USUARIO.github.io/tiempo-de-gimnasio/`.

## Instalarla en el móvil

Abre esa dirección en el navegador del móvil y usa **Añadir a pantalla de inicio** (o **Instalar aplicación**).

## Archivos

- `index.html`: toda la app (HTML, CSS y JavaScript).
- `manifest.webmanifest` e iconos: para instalarla como app.
- `sw.js`: service worker para que funcione sin conexión.

## Actualizar la app

Cambia `index.html`, sube los cambios y cambia el número de versión `V` en `sw.js` (por ejemplo `v2`) para que los móviles descarguen la nueva versión.

## Notas

- Los datos son por navegador y por dispositivo: no se sincronizan entre móviles.
- Las fuentes (Archivo) se cargan desde Google Fonts; sin conexión, la primera vez se usa una fuente del sistema.
