# PROMPT.md
## Prompt utilizado para generar el portal institucional

**Herramienta:** DeepSeek (deepseek-chat — modelo gratuito vía web)  
**URL:** https://chat.deepseek.com  
**Fecha de generación:** Mayo 2026  
**Iteraciones:** 1 prompt inicial + refinamiento manual posterior

---

## Por qué DeepSeek

Se eligió DeepSeek porque genera código HTML/CSS/JS completo en un único bloque sin fragmentarlo, sigue instrucciones técnicas detalladas (paleta de colores con hex, clases específicas de Tailwind, estructura de secciones), y respeta restricciones como "sin librerías externas". Es adecuado para este tipo de tareas de scaffolding frontend de página única.

---

## Prompt enviado

```
ROL:
Actúa como un desarrollador frontend senior especializado en sitios web
institucionales con alto estándar de diseño editorial y accesibilidad WCAG 2.1 AA.

CONTEXTO:
Estoy construyendo el sitio web de "Diálogo y Desarrollo", una organización peruana
sin fines de lucro dedicada al análisis político y ambiental. El sitio debe transmitir
seriedad académica con un diseño moderno y limpio. La audiencia principal son
profesionales, académicos y ciudadanos interesados en el acontecer político y medio
ambiental del Perú.

REQUISITOS FUNCIONALES:

1. HEADER:
   - Navbar fijo con logo (texto: "Diálogo y Desarrollo")
   - Menú de navegación: Inicio, Actualidad, Podcasts, Reportajes, Sobre Nosotros, Contacto
   - Barra de búsqueda visual (no funcional, solo decorativa)
   - En móvil: menú hamburguesa animado con CSS puro (sin librerías)

2. HERO:
   - Imagen de fondo de los Andes peruanos (placeholder de Unsplash)
   - Título principal: "Análisis para el desarrollo sostenible"
   - Subtítulo: "Artículos, investigaciones y conversaciones sobre política y medio
     ambiente en el Perú."
   - Botón CTA "Explorar contenido" que haga scroll a la sección #actualidad
   - Segundo botón "Quiénes somos" que enlace a #sobre-nosotros

3. SECCIÓN "ÚLTIMAS PUBLICACIONES":
   - Grid de 3 columnas en desktop, 1 columna en móvil
   - Mínimo 6 artículos de ejemplo con datos realistas sobre temas peruanos:
     minería de litio, deforestación en Madre de Dios, reforma política, territorios
     comunales, energías renovables, residuos urbanos
   - Cada tarjeta: imagen (tag <img> con alt text), badge de categoría con color único
     por tema, título, extracto de 2 líneas, nombre del autor, fecha y tiempo de lectura
   - Toda la tarjeta debe ser clicable (envolver en <a>)

4. SECCIÓN "PODCAST":
   - Mínimo 3 episodios con número de episodio, título, descripción, duración
   - Barra de progreso visual animada (CSS + JS)
   - Botón "Escuchar" que cambie a "Pausar" al hacer clic (sin alert())
   - Solo un episodio activo a la vez

5. SECCIÓN "REPORTAJES MULTIMEDIA":
   - Galería de 6 imágenes en grid 2 columnas móvil / 3 columnas desktop
   - Overlay con título del reportaje al hacer hover
   - En dispositivos táctiles (hover:none) el overlay debe ser siempre visible

6. SECCIÓN "SOBRE NOSOTROS":
   - Descripción institucional de la organización
   - Grid de 4 estadísticas: artículos publicados, episodios, años, investigadores
   - Enlace al formulario de contacto

7. SECCIÓN "CONTACTO":
   - Formulario con campos: nombre, email, mensaje
   - Validación HTML5 con atributos required
   - Feedback visual de éxito con role="alert" y aria-live="polite" (sin alert())
   - Sin backend, simulado con JavaScript

8. FOOTER:
   - 4 columnas: logo+misión, links rápidos, categorías, redes sociales + newsletter
   - Iconos de redes sociales como <a> con SVG y aria-label descriptivo (NO emojis)
   - Newsletter con input de email y validación básica en JS
   - Copyright 2026

REQUISITOS TÉCNICOS:
- Stack: HTML5 semántico + Tailwind CSS via CDN + JavaScript vanilla puro
- Un único archivo HTML con <style> y <script> incluidos
- Sin React, Vue, jQuery, Swiper, AOS ni ninguna librería JS externa
- Paleta de colores:
    verde bosque:  #1a472a  (logo, títulos, fondo sección sobre nosotros)
    azul marino:   #0f3460  (hero, footer, badges)
    blanco hueso:  #faf9f6  (fondo general)
    gris oscuro:   #1a1a1a  (texto cuerpo)
    acento terracota: #c75b39 (CTA, hover states, acentos)
- Tipografía: 'Playfair Display' (títulos) e 'Inter' (cuerpo) desde Google Fonts
- Responsive mobile-first: breakpoints sm(640px), md(768px), lg(1024px)
- Accesibilidad WCAG 2.1 AA:
    · Enlace skip-to-content como primer elemento del <body>
    · ARIA en navegación (aria-label en <nav>, aria-expanded en hamburguesa)
    · alt text descriptivo en todas las imágenes de contenido
    · alt="" en imágenes decorativas
    · focus-visible en todos los elementos interactivos
    · Badges de categoría con color diferente por tema para no depender solo del color
- SEO básico: meta description, Open Graph tags, twitter:card, lang="es"
- Performance:
    · fetchpriority="high" en imagen hero (NO loading="lazy")
    · loading="lazy" en todas las imágenes below-the-fold
    · font-display: swap en Google Fonts (parámetro &display=swap)
- Animaciones: CSS puro (transition, transform). Sin librerías de animación

RESTRICCIONES:
- No usar maximum-scale en el viewport (viola WCAG 1.4.4)
- No usar alert() para ningún feedback al usuario
- No usar background-image CSS para imágenes de contenido (usar <img>)
- Los enlaces del menú deben apuntar a secciones reales que existen en el HTML
- El código debe poder abrirse directamente en el navegador sin servidor local

FORMATO DE SALIDA:
Un único bloque de código HTML completo y funcional, listo para guardar como
porins.html y abrir en el navegador.
```

---

## Diferencias entre este prompt y el ejemplo del caso de estudio

El prompt del caso de estudio era un punto de partida. Este prompt fue adaptado con las siguientes mejoras específicas:

| Aspecto | Prompt del caso de estudio | Este prompt |
|---------|---------------------------|-------------|
| Restricciones de accesibilidad | Menciona WCAG AA genéricamente | Especifica `maximum-scale`, `skip-to-content`, `aria-live`, `fetchpriority` |
| Iconos de redes | No especifica | Prohíbe emojis, exige `<a>` con SVG y `aria-label` |
| Feedback de formularios | No especifica | Prohíbe `alert()`, exige `role="alert"` y `aria-live` |
| Imágenes | No especifica tipo de implementación | Prohíbe `background-image` para contenido, exige `<img>` |
| Tarjetas clicables | No especifica | Exige envolver en `<a>` |
| Performance hero | No menciona `fetchpriority` | Especifica `fetchpriority="high"` y prohíbe `loading="lazy"` en hero |
| Secciones faltantes | Solo 5 secciones | Agrega "Sobre Nosotros" y "Contacto" con contenido funcional |
