# Invitación digital — Cumple de Amy 🎉

Invitación web responsive con apertura de sobre animada, cuenta regresiva y formulario de confirmación de asistencia (RSVP).

## Antes de publicarla

1. **Correo de confirmaciones**: abre `js/script.js` y en la línea 6 cambia:
   ```js
   const CORREO_DESTINO = "AQUI_TU_CORREO@ejemplo.com";
   ```
   por el correo real. **La primera vez** que alguien envíe el formulario, FormSubmit le enviará un correo de verificación a ese email — solo hay que hacer clic en "activar" una vez y luego todo llega automático.

2. **Imágenes**: en `index.html` busca los bloques marcados `AQUÍ PONER IMAGEN` (hay 1 en el hero + 3 en la galería). Reemplázalos por una etiqueta `<img>`, por ejemplo:
   ```html
   <img src="images/amy-hero.png" alt="Amy">
   ```
   Coloca tus imágenes dentro de la carpeta `images/`.
   - Imagen del hero: cuadrada, ideal 800×800px, fondo transparente si es un personaje/silueta.
   - Imágenes de la galería: proporción vertical 3:4.

3. **Música de fondo (opcional)**: coloca un archivo `.mp3` en una carpeta `audio/` con el nombre `musica.mp3` (o cambia la ruta en el `<source>` dentro de `index.html`). Si no agregas nada, el botón de música simplemente no sonará, pero no dará error.

## Cómo publicarla gratis (GitHub Pages)

1. Crea un repositorio nuevo en GitHub y sube todos estos archivos (`index.html`, carpeta `css/`, carpeta `js/`, carpeta `images/`).
2. Ve a **Settings → Pages**.
3. En "Source" elige la rama `main` y la carpeta `/root`.
4. Guarda. En un par de minutos tu invitación estará disponible en una URL como:
   `https://tu-usuario.github.io/nombre-del-repositorio/`

## Estructura

```
invitacion-amy/
├── index.html
├── css/
│   └── style.css
├── js/
│   └── script.js
└── images/   (coloca aquí tus fotos)
```
