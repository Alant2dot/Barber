# NAVAJA — Landing page de barbería

Landing page estática (HTML, CSS y JavaScript puro, sin frameworks ni build step) lista para desplegar en Vercel.

## Estructura

```
navaja-barberia/
├── index.html
├── css/
│   └── style.css
├── js/
│   └── script.js
├── vercel.json
└── README.md
```

## Antes de publicar — datos a personalizar

1. **Número de WhatsApp**: busca `573001234567` en `index.html` (aparece en el botón flotante, el botón del héroe, la barra de navegación y la banda de contacto) y reemplázalo por tu número real en formato internacional sin `+` ni espacios, ej. `573201234567`.
2. **Nombre, dirección y horario**: sección `<footer>` en `index.html`.
3. **Correo y teléfono de contacto**: sección `<footer>`.
4. **Enlace de Google Maps**: reemplaza `https://maps.google.com` por el enlace real de tu ubicación.
5. **Redes sociales**: los íconos de Instagram y Facebook en el footer apuntan a `#`; cámbialos por tus perfiles.
6. **Precios y servicios**: sección `#servicios`, edita textos y precios según tu lista real.
7. **Galería**: actualmente son mosaicos ilustrados (SVG) para no depender de fotos externas. Si tienes fotos reales del local, puedes reemplazar cada `<figure class="gallery-tile">` por una imagen (`<img src="...">`) manteniendo la clase para conservar la animación al pasar el cursor.

## Ejecutar en local

No requiere instalación. Basta con abrir `index.html` en el navegador, o servirlo con cualquier servidor estático:

```bash
npx serve .
```

## Desplegar en Vercel

**Opción A — CLI**
```bash
npm i -g vercel
cd navaja-barberia
vercel
```

**Opción B — Panel web**
1. Sube esta carpeta a un repositorio de GitHub/GitLab/Bitbucket.
2. En [vercel.com](https://vercel.com), elige "Add New Project" → importa el repositorio.
3. Framework Preset: **Other** (proyecto estático). No hace falta build command ni output directory.
4. Deploy.

También puedes arrastrar la carpeta directamente en el panel de Vercel ("Deploy" → subir carpeta) sin usar Git.

## Notas técnicas

- 100% responsive, mobile-first, sin dependencias externas salvo Google Fonts.
- Animaciones respetan `prefers-reduced-motion`.
- Navegación con foco visible para accesibilidad de teclado.
- Botón flotante de WhatsApp con enlace `wa.me` (funciona en móvil y escritorio).
