# Lubricentro Burg

Sitio institucional estático para Lubricentro Burg, en Leandro N. Alem, Misiones. Desarrollado con Astro y CSS nativo.

## Desarrollo

Requiere Node.js 22.12 o posterior y npm.

```powershell
npm install
npm run dev
```

## Compilación y vista previa

```powershell
npm run build
npm run preview
```

La compilación estática se genera en `dist/`.

## Publicación

El sitio está publicado en [lubricentro-burg.pages.dev](https://lubricentro-burg.pages.dev) en Cloudflare Pages. El proyecto de Pages se creó desde Wrangler y la primera versión se desplegó desde `dist/`.

Para habilitar compilaciones automáticas en cada push, conectar el repositorio GitHub [`thiagoburg/lubricentro-burg`](https://github.com/thiagoburg/lubricentro-burg) desde **Cloudflare Pages → Settings → Builds & deployments → Connect to Git**. Usar `main` como rama de producción, `npm run build` como comando de compilación y `dist` como directorio de salida. No se requieren variables secretas.

## Imágenes

Las fotografías locales son ilustrativas. Su procedencia y licencia están documentadas en [`IMAGE-SOURCES.md`](IMAGE-SOURCES.md); no representan el local, a sus clientes ni a trabajos reales del negocio.
