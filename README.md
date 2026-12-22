# TechCareMX

Landing page comercial para **TechCareMX**, orientada a servicios de soporte técnico, mantenimiento express y reparaciones físicas para computadoras y consolas, con cotización directa por WhatsApp y mapas de ubicación.

- **Demo en producción:** [tech-care-mx.vercel.app](https://tech-care-mx.vercel.app)

## Stack Tecnológico

- **Framework:** Astro `^6.1.1` + `@astrojs/react` `^5.0.2`
- **UI:** React `^19.2.4`, TypeScript
- **Estilos:** Tailwind CSS `^4.2.2` (`@tailwindcss/vite`)
- **Animaciones e Iconos:** Framer Motion `^12.38.0`, Lucide React `^1.7.0`
- **Requisito:** Node.js `>=22.12.0` (`package.json`)

## Estructura del Proyecto

```text
TechCareMX/
├── astro.config.mjs               # Integración React + plugin Vite de Tailwind v4
├── package.json
├── public/
│   ├── favicon.ico
│   └── favicon.svg
└── src/
    ├── components/
    │   ├── landing/
    │   │   └── LandingPage.tsx    # Secciones principales de la landing
    │   └── ui/
    │       ├── GlassPanel.tsx
    │       ├── Reveal.tsx
    │       ├── SectionHeading.tsx
    │       └── WhatsAppFloat.tsx  # Botón flotante de contacto por WhatsApp
    ├── layouts/
    │   └── Layout.astro           # Layout base HTML (es-MX, metadatos SEO)
    ├── pages/
    │   └── index.astro            # Página principal
    └── styles/
        └── global.css
```

## Secciones Incluidas

- **Hero con CTA directo** a cotización por WhatsApp y navegación anclada.
- **Paquetes sugeridos** de mantenimiento y rendimiento (`#paquetes`).
- **Servicios Express** con enfoque de entrega rápida en 24 h (`#servicios`).
- **Reparaciones físicas** con tiempos estimados de 3 a 5 días (`#reparaciones`).
- **Transparencia y proceso** de atención (`#transparencia`).
- **Ubicaciones** con mapas embebidos de Google Maps (`#ubicaciones`).
- **Testimonios** y botón flotante de WhatsApp (`WhatsAppFloat`).

## Comandos

```bash
npm install      # Instala dependencias
npm run dev      # Inicia servidor local de desarrollo (Astro)
npm run build    # Genera el sitio estático en ./dist/
npm run preview  # Previsualiza el build de producción localmente
```

## Autor

**Angel Daniel Meneses Castilleja** · [admc.systems](https://admc.systems) · [LinkedIn](https://www.linkedin.com/in/a-d-m-c) · [GitHub](https://github.com/ADanicode)
