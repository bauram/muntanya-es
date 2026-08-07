# Muntanya.es — clon web (versión inglés)

Clon en código real (HTML/CSS/JS) de [muntanya.es](https://muntanya.es), versión en inglés, generado con el pipeline `clone-master`.

- **Origen:** https://www.muntanya.es
- **Idioma clonado:** inglés (versión que carga por defecto en la raíz del dominio, sin prefijo de idioma)
- **Fecha de clonado:** 2026-08-07
- **Generado con:** skill `clone-master` (orquesta clonar-web-pixel-perfect + descarga de imágenes a local)

## Contenido

- `index.html`, `about.html`, `rooms.html`, `experience.html`, `gallery-muntanya.html`, `contact.html`
- `css/styles.css` — CSS real compilado de Webflow (sin reescribir)
- `js/` — jQuery 3.5.1 + los 7 chunks reales de `webflow.js` que usan las distintas páginas (interacciones de navbar, menú y lightbox de la galería)
- `images/` — las 200 imágenes reales del sitio (fotos, iconos, capturas, favicons) descargadas a local; ninguna depende ya del CDN de Webflow

## Dependencias externas que sí se mantienen (intencionadamente)

- Google Fonts (Cormorant, Outfit) vía `fonts.googleapis.com` / `fonts.gstatic.com`
- `ajax.googleapis.com/.../webfont.js` (cargador de Google Fonts)

Todo lo demás (CSS, JS de Webflow/jQuery, imágenes, iconos, capturas, incluso los dos assets estáticos genéricos de Webflow como el icono del checkbox) está descargado y servido en local.

## Idiomas no incluidos

El sitio original tiene también catalán (`/cat/home`) y castellano (`/es/home`, `/es/gallery`). Por alcance explícito de este clonado (solo inglés), esos enlaces del selector de idioma y algún CTA que en el original apunta a `/es/gallery` quedan apuntando al sitio real (`https://muntanya.es/...`), no a una copia local — no se clonaron esas versiones.

## Cómo previsualizarlo en local

Abre `index.html` directamente en el navegador (doble clic, o `open index.html` en macOS) — todas las rutas son relativas, así que funciona sin servidor.

## Despliegue

Sube toda esta carpeta tal cual a cualquier hosting estático (Netlify, GitHub Pages, etc.). No hay build step ni framework.

**Estado actual:** repo en https://github.com/bauram/muntanya-es (público) y sitio publicado en **https://muntanya-es.netlify.app**. El repo aún no está enlazado al site de Netlify para auto-deploy en cada push — ver `CLAUDE.md` para el paso pendiente y los comandos de despliegue manual.

## Verificación

Se comprobó de forma exhaustiva que las 6 páginas y el CSS no tienen ninguna referencia rota ni dependencia restante del CDN original (`cdn.prod.website-files.com`, `d3e54v103j8qbb.cloudfront.net`): 265 referencias de imagen/CSS/JS en el HTML + 12 en el CSS, todas resueltas a archivos locales reales. La comparación visual pixel-a-pixel contra capturas del sitio original no se pudo automatizar en este entorno (el navegador controlado no puede abrir rutas `file://` locales ni acceder a un servidor local del sandbox) — se recomienda una revisión visual manual abriendo `index.html` y comparando con https://muntanya.es antes de publicar.

## Limitaciones conocidas

- Clonado en versión desktop (1920px); el responsive mobile/tablet no está verificado.
- Los formularios (contacto, newsletter) reproducen la estructura real de Webflow pero no tienen backend propio — habría que conectarlos a un servicio de envío (Formspree, backend propio, etc.).
- Las interacciones nativas de Webflow ligadas a `data-w-id` deberían funcionar (los `data-w-id` reales se conservaron, a diferencia de sitios donde hay que reconstruir nodo a nodo), ya que el HTML se extrajo completo vía descarga real del DOM, no por reconstrucción.
