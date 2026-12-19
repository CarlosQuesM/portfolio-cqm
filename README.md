# carlosqm.dev · Portfolio de Carlos Quesada

Portfolio personal de **Carlos Quesada Mesonero**, desarrollador web frontend en Sevilla.

🌐 **Web:** [carlosqm.dev](https://carlosqm.dev)
💼 **LinkedIn:** [carlosquesadames](https://www.linkedin.com/in/carlosquesadames/)

![Vista previa del portfolio](public/og-image.png)

## Qué hay dentro

- Presentación, habilidades, proyectos, trayectoria y formulario de contacto en una sola página.
- Página para solicitar el CV, página de privacidad y página 404 propia.
- SEO técnico: meta description, canonical, Open Graph, datos estructurados (JSON-LD), sitemap y `robots.txt`.
- Accesibilidad: un solo `h1` por página, textos alternativos, enlaces con nombre accesible y respeto a `prefers-reduced-motion`.
- Rendimiento: imágenes optimizadas en WebP con `astro:assets` y fuentes servidas desde el propio dominio.
- Sin cookies ni scripts de terceros.

## Tecnologías

- [Astro](https://astro.build)
- [Tailwind CSS](https://tailwindcss.com) y CSS propio
- TypeScript
- [Formspree](https://formspree.io) para los formularios
- Desplegado en [Vercel](https://vercel.com)

## Estructura

```text
/
├── public/                 # favicon, imagen para redes, robots.txt
├── src/
│   ├── assets/             # capturas de proyectos y foto
│   ├── components/
│   │   └── Navbar.astro
│   ├── layouts/
│   │   └── Layout.astro    # <head> común: SEO, fuentes y efectos de fondo
│   ├── pages/
│   │   ├── index.astro
│   │   ├── solicitar-cv.astro
│   │   ├── privacidad.astro
│   │   └── 404.astro
│   └── styles/
│       └── global.css
├── astro.config.mjs
└── package.json
```

## Cómo ejecutarlo

Necesitas Node.js 22.12 o superior.

```bash
npm install       # instala las dependencias
npm run dev       # servidor local en http://localhost:4321
npm run build     # genera la web en ./dist
npm run preview   # previsualiza la versión generada
```

Cada `git push` a `main` se despliega automáticamente en Vercel.

## Contacto

¿Tienes un proyecto o una oferta? Escríbeme desde el [formulario de contacto](https://carlosqm.dev/#contacto) o por [LinkedIn](https://www.linkedin.com/in/carlosquesadames/).
