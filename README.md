# Tiny Nature Panamá · Sitio web (Opción 1: Navidad y Janucá)

Sitio estático de una sola página: `index.html` y la carpeta `images/`. No necesita instalación ni compilación.

## Publicar con GitHub Pages

1. Crea un repositorio nuevo en GitHub (por ejemplo `tinynature-panama`).
2. Sube todo el contenido de esta carpeta a la raíz del repositorio: `index.html`, `images/`, `CNAME`, `.nojekyll` y este `README.md`.
3. En el repositorio entra a **Settings › Pages**. En "Build and deployment" elige **Deploy from a branch**, rama `main`, carpeta `/ (root)`, y guarda.
4. El archivo `CNAME` ya trae el dominio `tinynature-panama.com`. En el proveedor del dominio crea estos registros DNS:
   - Cuatro registros **A** para `@`: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - Un registro **CNAME** para `www` que apunte a `TU-USUARIO.github.io`
5. Cuando el dominio funcione, activa **Enforce HTTPS** en Settings › Pages.

Si todavía no vas a usar el dominio, borra el archivo `CNAME`; el sitio quedará en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.

## Enlaces del sitio

- WhatsApp: 6411-7558 (`wa.me/50764117558`, con mensaje listo según el botón)
- Instagram: https://www.instagram.com/tinynature_panama/
- Facebook: https://www.facebook.com/tinynature_panama
- Correo: ventas@tinynature-panama.com
- Menú: enlaces internos a cada sección de la página

## Cambiar textos o fotos

- Los textos están directamente en `index.html`.
- Para cambiar una foto, reemplaza el archivo en `images/` con otro del mismo nombre, o cambia la ruta `images/...` en `index.html`.
