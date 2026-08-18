# Diálogo y Desarrollo — Portal Institucional

Portal web institucional para **Diálogo y Desarrollo**, organización peruana dedicada al análisis político y ambiental del país.

Desarrollado como práctica de laboratorio de la unidad Frontend — Clase 3: IA Generativa.  
Curso: Desarrollo de Aplicaciones · Ingeniería de Sistemas · Semestre 2026-II.

---

## Tecnologías utilizadas

| Tecnología | Versión / Fuente | Uso |
|-----------|-----------------|-----|
| HTML5 | Estándar W3C | Estructura semántica del sitio |
| Tailwind CSS | CDN (play.tailwindcss.com) | Estilos utilitarios y responsive |
| JavaScript | Vanilla ES5+ | Menú hamburguesa, reproductor podcast, formularios |
| Google Fonts | CDN | Playfair Display (títulos) + Inter (cuerpo) |

Sin frameworks JS. Sin librerías externas.

---

## Estructura del proyecto

```
proyecto/
├── porins.html         # Sitio web completo (HTML + CSS + JS en un archivo)
├── img/                # Carpeta para imágenes propias (locales)
├── PROMPT.md           # Prompt exacto usado para generar el código con DeepSeek
├── REFINAMIENTO.md     # 7 cambios manuales documentados con líneas exactas
└── README.md           # Este archivo
```

---

## Secciones del sitio

| Sección | ID | Descripción |
|---------|-----|-------------|
| Header | — | Navbar fijo, logo, menú desktop, hamburguesa móvil, buscador |
| Hero | — | Imagen Andes, título institucional, 2 botones CTA |
| Últimas publicaciones | `#actualidad` | Grid 6 artículos con imagen, badge de categoría, autor, fecha |
| Podcasts | `#podcast` | 3 episodios con reproductor simulado (barra de progreso + play/pause) |
| Reportajes multimedia | `#reportajes` | Galería 6 imágenes con overlay al hover |
| Sobre Nosotros | `#sobre-nosotros` | Descripción institucional + 4 estadísticas |
| Contacto | `#contacto` | Formulario con validación y feedback visual |
| Footer | — | 4 columnas: misión, links, temas, redes SVG + newsletter |

---

## Proceso de desarrollo

### 1. Generación con IA
Se usó **DeepSeek** (deepseek-chat) con un prompt técnico detallado que especificaba stack, paleta de colores, tipografías, requisitos de accesibilidad y restricciones explícitas. Ver `PROMPT.md` para el prompt completo.

### 2. Refinamiento manual
El código generado fue revisado y corregido en **7 puntos críticos** relacionados con accesibilidad, performance, SEO y UX. Ver `REFINAMIENTO.md` para la documentación completa con líneas exactas de cada cambio.

---

## Responsive

| Dispositivo | Ancho | Comportamiento |
|------------|-------|----------------|
| Móvil | 320px–639px | 1 columna, menú hamburguesa, galería 2 columnas |
| Tablet | 640px–1023px | 2 columnas artículos, menú visible |
| Desktop | 1024px+ | 3 columnas artículos, 3 columnas podcast, 4 col footer |

---

## Accesibilidad implementada

- Skip-to-content (WCAG 2.4.1)
- `aria-label` en todos los `<nav>`, botones e iconos de redes sociales
- `alt` text descriptivo en imágenes de contenido; `alt=""` en decorativas
- `focus-visible` con outline de 3px en todos los elementos interactivos
- `role="alert"` + `aria-live="polite"` en el formulario de contacto
- `role="progressbar"` con `aria-valuenow` dinámico en reproductor podcast
- Sin `maximum-scale` en viewport (WCAG 1.4.4)
- Contraste de texto sobre fondos cumple ratio mínimo AA

---

## SEO básico

```html
<meta name="description" content="Artículos, investigaciones y conversaciones...">
<meta property="og:title" content="Diálogo y Desarrollo · Análisis político y ambiental">
<meta property="og:description" content="...">
<meta property="og:image" content="...">
<meta name="twitter:card" content="summary_large_image">
<html lang="es">
```

---

## Sitio publicado

🔗 [Ver en GitHub Pages](https://TU-USUARIO.github.io/TU-REPO)

> Reemplaza el enlace después de publicar en GitHub Pages (Settings → Pages → rama main → raíz).  
> Renombra `porins.html` a `index.html` antes de publicar.

---

## Capturas de pantalla

*(Agregar capturas de desktop, tablet y móvil antes de entregar)*

---

*Práctica desarrollada para el curso Desarrollo de Aplicaciones · Semestre 2026-II*
