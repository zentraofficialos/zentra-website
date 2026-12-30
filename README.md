# Zentra — Official Website

Web estática responsive para GitHub Pages. No requiere frameworks, compilación ni dependencias.

## Estructura
- `index.html`: web principal
- `admin.html`: editor local de contenido
- `styles.css`: diseño, responsive y animaciones
- `app.js`: renderizado y selector de idioma
- `data/content.json`: contenido editable
- `assets/`: imágenes y recursos

## Publicar en GitHub Pages
1. Crea un repositorio público en GitHub.
2. Sube el contenido de esta carpeta a la raíz del repositorio.
3. En `data/content.json`, cambia `links.github` por la URL de tu repositorio.
4. Abre Settings → Pages.
5. En Build and deployment, selecciona Deploy from a branch, `main` y `/ (root)`.
6. Guarda y espera a que GitHub Pages publique la web.

## Cómo publicar archivos y enlaces
- Sube tus archivos (ISO, ZIP, PNG, etc.) al repositorio, por ejemplo a `downloads/` o `assets/`.
- Edita `data/content.json` desde la página `admin.html`.
- En cada descarga, rellena el campo `file` con la ruta relativa (por ejemplo `downloads/zentraos.iso`) o con una URL HTTPS.
- Para fondos, rellena `image` y `download`.
- Descarga el nuevo `content.json` desde el panel y reemplaza `data/content.json` en GitHub.

## Seguridad
El panel no contiene login ni escribe directamente en GitHub. Genera un JSON para que lo publiques tú. Nunca pongas tokens, contraseñas ni claves privadas en el sitio.
