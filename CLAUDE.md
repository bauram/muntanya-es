# Muntanya.es — clon web (versión inglés)

## Ubicación local
Esta carpeta (`muntanya-es/`) es la raíz del repo.

## Repositorio
- https://github.com/bauram/muntanya-es (público)
- rama: `master`

## Despliegue actual
- Sitio Netlify: **https://muntanya-es.netlify.app** (team `manuelbramis's team`, site id `1d8eaf6d-7c86-4802-a745-efd4fec80174`)
- Creado y desplegado desde la CLI de Netlify, publicando el contenido directamente (no hay build step, es HTML estático).
- **El repo de GitHub todavía NO está enlazado al site de Netlify** — por ahora cada actualización hay que desplegarla a mano (ver más abajo). Para activar el auto-deploy en cada `git push`, hay que entrar a **Site settings → Build & deploy → Link repository** en https://app.netlify.com/projects/muntanya-es y seleccionar `bauram/muntanya-es`. Es un paso manual de un clic en el dashboard — el intento de hacerlo por CLI (`netlify init`) falla porque el asistente es interactivo (arrow-keys) y no puede correr en un entorno no interactivo.

## Cómo desplegar manualmente (mientras no esté enlazado el repo)
```
cd muntanya-es
netlify deploy --dir=. --prod
```
Si `--prod` da `JSONHTTPError: Forbidden` (ha pasado con el plan de este team), hacer un deploy draft y promoverlo a producción vía API:
```
netlify deploy --dir=.                     # deploy draft, apunta un deploy_id
netlify api restoreSiteDeploy --data '{"site_id": "1d8eaf6d-7c86-4802-a745-efd4fec80174", "deploy_id": "<el deploy_id del paso anterior>"}'
```

## Netlify CLI en este Mac
El Node global del sistema es v18 (`netlify-cli` requiere Node 20+). Se instaló `netlify-cli` vía Homebrew (`brew install netlify-cli`), que trae su propio Node aislado (v26) sin tocar el Node global — usar siempre el binario de brew (`netlify --version` debe decir `node-v26...`), no `npx netlify-cli`.

Login ya hecho una vez con `netlify login` (cuenta `manuelbramis@gmail.com`); las credenciales quedan guardadas localmente, no debería hacer falta repetirlo en esta máquina.

## gh CLI (GitHub)
También se instaló `gh` vía Homebrew y se autenticó (`gh auth login --web`, cuenta `bauram`) para poder crear el repo remoto desde la terminal. Igual que Netlify, el login requiere el flujo de dispositivo (código + URL que el usuario confirma en el navegador) — no se puede automatizar sin que el usuario apruebe ese paso.

## Estructura
- `index.html`, `about.html`, `rooms.html`, `experience.html`, `gallery-muntanya.html`, `contact.html`
- `css/styles.css` — CSS real compilado de Webflow
- `js/` — jQuery 3.5.1 + 7 chunks reales de `webflow.js`
- `images/` — 200 imágenes reales descargadas a local, sin dependencia del CDN de Webflow

## Notas importantes
- Clonado en versión desktop (1920px); responsive mobile/tablet no verificado.
- Formularios (contacto, newsletter) sin backend real.
- Solo se clonó la versión en inglés; catalán (`/cat/home`) y castellano (`/es/home`, `/es/gallery`) no están incluidos y sus enlaces apuntan al sitio real.

## Flujo de trabajo recomendado
1. Editar HTML/CSS/JS en esta carpeta.
2. `git add` + `git commit` + `git push origin master`.
3. Una vez enlazado el repo en Netlify (ver arriba), el deploy será automático. Hasta entonces, desplegar a mano con los comandos de la sección "Cómo desplegar manualmente".
