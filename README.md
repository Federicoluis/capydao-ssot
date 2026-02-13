# CapyDAO — Single Source of Truth

Sitio estatico MVP para CapyDAO. Contiene la pagina SSOT con links oficiales, roadmap, tokenomics y FAQ.

## Estructura
- `public/index.html`
- `public/assets/styles.css`
- `public/favicon.svg`
- `public/robots.txt`
- `public/sitemap.xml`
- `public/404.html`

## Como editar
1. Edita `public/index.html` para contenido.
2. Ajusta estilos en `public/assets/styles.css`.
3. Mantene los placeholders como `TBD` cuando no haya definiciones oficiales.

## Deploy en Cloudflare Pages (sin build)
1. Crear un nuevo proyecto y conectar el repo.
2. Configurar:
   - `Build command`: dejar vacio
   - `Build output directory`: `public`
3. Deploy.

## Preview local
Usa cualquier servidor estatico. Ejemplo:
```bash
python -m http.server --directory public 8080
```
