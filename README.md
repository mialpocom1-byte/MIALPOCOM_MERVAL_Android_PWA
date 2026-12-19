# MIALPOCOM MERVAL — Versión Android (PWA)

Esta es la versión optimizada para instalar en Android como aplicación.

## Cómo instalar en el celular

1. Subí toda esta carpeta (`android-pwa`) a un hosting estático (GitHub Pages, Netlify, Vercel, o un servidor propio).
2. Abrí la URL en **Chrome** de Android.
3. Tocá el menú (tres puntos) → **Agregar a la pantalla de inicio** (o "Instalar aplicación").
4. Listo. Se abre en pantalla completa como app nativa.

## Archivos

- `index.html` → La aplicación completa (basada en la versión reparada)
- `manifest.json` → Configuración de la PWA
- `service-worker.js` → Caché básica para funcionar mejor offline
- `icon-*.png` → Íconos de la app

## Notas

- Funciona mejor con conexión (consulta precios en vivo).
- Los datos de "Mi Cartera" se guardan en el almacenamiento del navegador/dispositivo.
- Si querés una APK real, podés usar [PWABuilder](https://www.pwabuilder.com/) con la URL una vez publicada.

## Mejoras incluidas

- Manifest y Service Worker
- Meta tags para Android / iOS
- Íconos personalizados
- Modo standalone (sin barra del navegador)
