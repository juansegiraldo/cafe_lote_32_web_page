# Café Lote 32 · Página web

Página de Café Lote 32 (Chinchiná, Caldas). El cliente arma su pedido en un carrito y lo envía al WhatsApp de Jorge con el mensaje ya escrito. No hay pagos en línea: Jorge confirma precio, envío y forma de pago por WhatsApp.

Se publica sola con GitHub Pages cada vez que se guarda un cambio en la rama `main` (el robot está en `.github/workflows/deploy.yml`).

## Archivos

| Archivo | Qué es |
|---|---|
| `index.html` | Toda la página (textos, estilos y carrito) |
| `etiquetas/` | Las etiquetas de cada variedad (imágenes) |
| `logo-lote32.png`, `logo-lote32-vertical.png` | El logo |
| `finca.webp` | Foto de la sección de la finca (Unsplash, uso libre) |

Las imágenes se cargan desde el mismo sitio (rutas relativas), así que funcionan igual en `github.io` y en `cafelote32.com`.

## Cambios rápidos

Al comienzo del código de `index.html`, en la parte **CONFIGURACIÓN**:
- `WHATSAPP`: número de Jorge (57 + número, sin espacios).
- `CORREO`: correo para pedidos. Vacío = no aparece el botón de correo.
- `PRECIOS`: en pesos (`45000`). En `null` el pedido sale sin precio.

## Dominio propio (cafelote32.com)

1. GitHub → **Settings → Pages → Custom domain**: escribir `cafelote32.com` y guardar.
2. GoDaddy → DNS de cafelote32.com:
   - Cuatro registros **A** con nombre `@`: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153` (borrar el A anterior).
   - Un registro **CNAME** con nombre `www` y valor `juansegiraldo.github.io`.
   - No tocar los registros MX ni TXT (son del correo).
3. Cuando GitHub muestre el dominio en verde, marcar **Enforce HTTPS**.
