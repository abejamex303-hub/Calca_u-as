# Calca Uñas

Aplicación web progresiva (PWA) para acomodar diseños de nail art detrás de una guía de uña y calcarlos sobre tips.

## Publicación automática

El sitio se publica con GitHub Pages mediante el workflow `.github/workflows/pages.yml`.

1. Entrá en **Settings → Pages**.
2. En **Build and deployment → Source**, elegí **GitHub Actions**.
3. El workflow se ejecuta automáticamente cuando se actualiza la rama `main`, o manualmente desde **Actions → Publicar Calca Uñas en GitHub Pages → Run workflow**.

El workflow reconstruye el sitio desde `calca-unas-source.zip.b64`, valida que existan los archivos principales y publica el contenido como sitio estático.

## Funciones incluidas

- Cargar imágenes compatibles con el navegador (hasta 20 MB).
- Mover, escalar y girar el diseño con gestos táctiles.
- Bloquear el diseño para evitar movimientos accidentales.
- Modo Solo trazo con controles de detalle y grosor.
- Guía de uña con medidas en milímetros y distintas formas.
- Calibración física con tarjeta bancaria.
- Espejo, inversión de colores, opacidad, cuadrícula y pantalla encendida cuando el navegador lo permite.
- Instalación como PWA y caché para uso sin conexión después de la primera visita.

## Privacidad y precisión

Las imágenes se procesan localmente en el navegador y no se envían a un servidor. La calibración se guarda en el dispositivo. Las medidas físicas requieren calibrar cada pantalla; el soporte de pantalla encendida depende del navegador.

## Abrir la aplicación

Cuando finalice correctamente la publicación, GitHub Pages mostrará la URL en **Settings → Pages** y en el resumen del workflow.
