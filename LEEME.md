# Economía Hoy

Agregador y publicador automático de noticias. Cada 30 minutos lee los feeds de
`config/sources.json`, guarda cada nota como XML en `content/` y publica el sitio en GitHub Pages.

## Puesta en marcha

1. Crear el repositorio en GitHub (por ejemplo `economia-hoy`) y subir **el contenido** de esta carpeta
   (incluida la carpeta oculta `.github`).
2. **Settings → Actions → General → Workflow permissions:** elegir *Read and write permissions*.
3. **Settings → Pages → Source:** elegir *GitHub Actions*.
4. **Actions → Recolectar y publicar → Run workflow.**
5. **Dominio:** en Settings → Pages escribir `economiahoy.com.ar`, y en el DNS (Cloudflare) cargar:
   - 4 registros `A` en `@`: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
   - 1 `CNAME` en `www` apuntando a `TU_USUARIO.github.io`
   - todos en "Solo DNS" (nube gris). Cuando valide, activar *Enforce HTTPS*.

## Archivos importantes

- `config/sources.json`: fuentes. Opciones por fuente: `enabled`, `fetch_full`, `content_selector`,
  `remove_selectors`, `show_images`, `card_summary`, `uppercase_titles`, `category_from_url`, `category_map`.
- `config/sites/economia-hoy.json`: nombre, eslogan, dominio, colores y opciones del diario.
- `themes/clasico/`: plantillas y estilos.
- `core/collector.py` y `core/builder.py`: recolector y generador (no hace falta tocarlos).

## Regla para editar los JSON

Cada línea termina en coma salvo la última de cada bloque (la que está antes de `}` o `]`).
