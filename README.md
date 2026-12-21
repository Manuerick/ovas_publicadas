# ovas_publicadas

Sitio estático (Netlify) donde viven los paquetes de las OVAs aprobadas y migradas.

- Sitio: https://ovasdelectura-materiales.netlify.app/
- Catálogo público: https://ovasdelectura.netlify.app/
- La raíz (`index.html`) redirige al catálogo; no es el catálogo en sí.

## Estructura

Cada OVA se guarda en `ovas/<ova_id>/v<version>/` con:

- `config.json` — configuración de la OVA con URLs reescritas a este dominio.
- `manifiesto.json` — lista de archivos con bytes y SHA-256 para la verificación del panel.
- `imagenes/...` — maestra, miniatura y recortes usados.

Los archivos se suben **extraídos** (no como ZIP). El panel de revisión (`panel-revision.js`) del sitio principal verifica estos archivos y registra la migración en Supabase antes de borrar los archivos de Supabase Storage.
