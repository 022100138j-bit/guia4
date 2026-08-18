# REFINAMIENTO.md
## Documento de refinamiento manual del código generado por IA

**Proyecto:** Diálogo y Desarrollo — Portal institucional  
**Archivo refinado:** `porins.html`  
**Herramienta de IA usada:** DeepSeek (deepseek-chat)  
**Total de cambios documentados:** 7

---

## Cambio #1 — Eliminación de `maximum-scale=1.5` en el viewport

### Ubicación en el código
- **Línea:** 2 (etiqueta `<meta name="viewport">` en el `<head>`)

### Código original generado por DeepSeek
```html
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.5">
```

### Código después del refinamiento
```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

### Por qué fue necesario
El parámetro `maximum-scale=1.5` restringe el zoom máximo del navegador al 150%. Esto viola directamente el criterio **WCAG 2.1 — 1.4.4 (Resize Text, Nivel AA)**, que exige que el contenido pueda ampliarse hasta un 200% sin pérdida de funcionalidad. Los usuarios con baja visión dependen del zoom del navegador como herramienta de accesibilidad básica. Este es uno de los errores más comunes en código generado por IA porque no tiene impacto visual obvio durante el desarrollo, pero sí afecta a usuarios reales con necesidades especiales.

---

## Cambio #2 — Iconos de redes sociales: de `<span>` con emoji a `<a>` con SVG accesible

### Ubicación en el código
- **Líneas:** 376–388 (sección footer, columna "Síguenos")

### Código original generado por DeepSeek
```html
<div class="flex gap-4 mt-3 text-xl">
  <span aria-label="Twitter">🐦</span>
  <span aria-label="YouTube">▶️</span>
  <span aria-label="Instagram">📸</span>
  <span aria-label="LinkedIn">🔗</span>
</div>
```

### Código después del refinamiento
```html
<a href="#" aria-label="X (Twitter)" class="w-9 h-9 bg-white/10 hover:bg-terracota rounded-lg flex items-center justify-center transition-colors" rel="noopener noreferrer">
  <svg class="w-4 h-4" aria-hidden="true" fill="currentColor" viewBox="0 0 24 24">...</svg>
</a>
<!-- (repetido para YouTube, Instagram, LinkedIn) -->
```

### Por qué fue necesario
Los elementos `<span>` no son interactivos: no reciben foco con Tab, no son activables con teclado, y los lectores de pantalla como NVDA o VoiceOver no los anuncian como elementos accionables. Además, los emojis renderizan diferente según el sistema operativo (pixelados en Windows, planos en Android). El reemplazo por `<a>` con `aria-label` descriptivo y SVG `aria-hidden="true"` cumple con **WCAG 2.4.4 (Link Purpose, Nivel AA)** y garantiza navegación por teclado funcional.

---

## Cambio #3 — Reproductor de podcast: de `alert()` a barra de progreso con estado visual

### Ubicación en el código
- **CSS:** Líneas 61–62 (clases `.progress-fill` y `.btn-escuchar.playing`)
- **HTML:** Líneas 238–241, 253–256, 268–271 (barra de progreso y botón en cada episodio)
- **JavaScript:** Líneas 433–465 (función del reproductor simulado)

### Código original generado por DeepSeek
```js
btn.addEventListener('click', function() {
  alert(`🎧 Reproduciendo: "${episodio}" (simulación)`);
  console.log(`[Podcast] Escuchar: ${episodio}`);
});
```

### Código después del refinamiento
```js
// Barra de progreso animada con setInterval
self._t = setInterval(function(){
  pct = Math.min(pct + 1, 100);
  bar.style.width = pct + '%';
  bar.parentElement.setAttribute('aria-valuenow', pct);
  if(pct >= 100){ clearInterval(self._t); ... }
}, 280);
// Botón cambia de texto: "Escuchar" → "Pausar" y viceversa
this.classList.add('playing');
this.textContent = 'Pausar';
```

### Por qué fue necesario
`alert()` bloquea el hilo principal del navegador, no es dismissable con Escape en todos los navegadores, interrumpe la navegación por teclado y es una práctica inaceptable en producción. Además no da retroalimentación de estado. La solución implementada: (1) barra de progreso visual que se anima con `setInterval`, (2) botón que cambia de estado "Escuchar/Pausar" con cambio de color a `.bg-bosque`, (3) solo un episodio puede reproducirse a la vez, (4) el atributo `aria-valuenow` se actualiza dinámicamente para lectores de pantalla.

---

## Cambio #4 — Imagen hero: eliminación de `loading="lazy"` y adición de `fetchpriority="high"`

### Ubicación en el código
- **Línea:** 119 (etiqueta `<img>` dentro de la sección hero)

### Código original generado por DeepSeek
```html
<img src="https://images.unsplash.com/..." alt="Paisaje andino..." class="w-full h-full object-cover opacity-30" loading="lazy">
```

### Código después del refinamiento
```html
<img src="https://images.unsplash.com/..." alt="" class="w-full h-full object-cover opacity-35" fetchpriority="high">
```

### Por qué fue necesario
`loading="lazy"` en imágenes above-the-fold es un error crítico de performance. La imagen del hero es el **LCP (Largest Contentful Paint)**, la métrica de rendimiento más importante de Core Web Vitals según Google. Aplicar lazy loading a esta imagen retrasa deliberadamente su carga, penalizando el LCP y el SEO. El atributo `fetchpriority="high"` le indica al navegador que descargue este recurso con máxima prioridad, antes que cualquier imagen below-the-fold. También se cambió el `alt` a vacío (`alt=""`) porque la imagen es decorativa (el texto encima la describe).

---

## Cambio #5 — Adición del enlace "Saltar al contenido principal" (skip-to-content)

### Ubicación en el código
- **CSS:** Líneas 68–69 (clases `.skip-link` y `.skip-link:focus`)
- **HTML:** Línea 74 (primer elemento dentro de `<body>`, antes del header)
- **HTML:** Línea 113 (atributo `id="main-content"` en el `<main>`)

### Código original generado por DeepSeek
```html
<!-- No existía ningún mecanismo para omitir la navegación -->
<header ...>
  <nav>...</nav>
</header>
<main>...</main>
```

### Código después del refinamiento
```html
<a href="#main-content" class="skip-link">Saltar al contenido principal</a>
<header>...</header>
<main id="main-content">...</main>
```
```css
.skip-link { position:absolute; top:-100%; ... }
.skip-link:focus { top:0; }
```

### Por qué fue necesario
El criterio **WCAG 2.4.1 (Bypass Blocks, Nivel A)** exige que los usuarios puedan omitir bloques de contenido repetitivo. Sin este enlace, un usuario que navega solo con teclado debe presionar Tab 6 veces (por los 6 enlaces del navbar) en cada carga de página antes de llegar al contenido. El enlace es invisible en pantalla pero aparece al recibir foco (`:focus`), siendo el primer elemento Tab-accessible de la página.

---

## Cambio #6 — Tarjetas de artículos: de `div` con `background-image` a `<img>` semántico + tarjeta clicable

### Ubicación en el código
- **CSS:** Líneas 63–65 (clases `.card-img`, `.card-img img`, `.card-hover:hover .card-img img`)
- **CSS:** Línea 66 (clase `.article-link`)
- **HTML:** Líneas 144–215 (las 6 tarjetas de artículos)

### Código original generado por DeepSeek
```html
<article class="bg-white rounded-xl ...">
  <div class="img-placeholder" 
       style="background-image: url('https://...');"
       role="img" 
       aria-label="Minería en los Andes peruanos">
  </div>
  <div class="p-4">
    <h3>Litio y agua: el dilema andino</h3>
    ...
  </div>
</article>
```

### Código después del refinamiento
```html
<article class="bg-white rounded-xl ...">
  <a href="#" class="article-link" aria-label="Leer: Litio y agua: el dilema andino">
    <div class="card-img">
      <img src="https://..." 
           alt="Laguna altoandina de la puna peruana" 
           loading="lazy">
    </div>
    <div class="p-4">
      <h3>Litio y agua: el dilema andino</h3>
      ...
    </div>
  </a>
</article>
```

### Por qué fue necesario
Tres problemas en el código original: (1) `background-image` en CSS no tiene equivalente semántico real — el `role="img"` con `aria-label` en un `div` es un workaround que no todos los lectores de pantalla interpretan de forma consistente; un `<img>` con `alt` es el estándar. (2) Las imágenes CSS no son indexadas por Google Images ni Bing, perdiendo visibilidad SEO. (3) La tarjeta no tenía ningún `<a>`, por lo que el usuario no podía hacer clic en ella para leer el artículo — una falla grave de UX en cualquier portal de contenidos.

---

## Cambio #7 — Secciones "Sobre Nosotros" y "Contacto": creación desde cero con contenido real

### Ubicación en el código
- **HTML:** Líneas 296–315 (sección `#sobre-nosotros`)
- **HTML:** Líneas 317–349 (sección `#contacto` con formulario)
- **HTML:** Líneas 88, 107, 360 (enlaces del menú actualizados de `#` a `#sobre-nosotros` y `#contacto`)
- **JavaScript:** Líneas 467–477 (función `handleForm` para el formulario)

### Código original generado por DeepSeek
```html
<!-- En el menú, ambos enlazaban a # sin destino -->
<a href="#">Sobre Nosotros</a>
<a href="#">Contacto</a>
<!-- No existía ninguna sección correspondiente en el HTML -->
```

### Código después del refinamiento
```html
<!-- Menú actualizado -->
<a href="#sobre-nosotros">Sobre Nosotros</a>
<a href="#contacto">Contacto</a>

<!-- Sección Sobre Nosotros (línea 296) -->
<section id="sobre-nosotros" ...>
  <h2>Investigación independiente para el Perú que queremos</h2>
  <p>Diálogo y Desarrollo es una organización peruana sin fines de lucro...</p>
  <div class="grid grid-cols-2 gap-4">
    <div class="sobre-stat ..."><p>+200</p><p>Artículos publicados</p></div>
    ...
  </div>
</section>

<!-- Sección Contacto (línea 317) -->
<section id="contacto" ...>
  <form onsubmit="handleForm(event)" novalidate>
    <input type="text" id="nombre" required ...>
    <input type="email" id="email" required ...>
    <textarea id="mensaje" required ...></textarea>
    <div id="form-msg" role="alert" aria-live="polite" ...></div>
    <button type="submit">Enviar mensaje</button>
  </form>
</section>
```

### Por qué fue necesario
Enlazar a `#` sin destino viola **WCAG 2.4.4 (Link Purpose)**: el enlace promete llevar al usuario a un destino pero no hace nada. Además, una organización institucional sin página de presentación ni formulario de contacto pierde completamente su credibilidad. El formulario implementado incluye: validación HTML5 con `required`, feedback visual con `role="alert"` y `aria-live="polite"` (para lectores de pantalla), y la respuesta simulada sin `alert()`. El contenido de "Sobre Nosotros" es coherente con la identidad de la organización descrita en el prompt.

---

## Tabla resumen

| # | Líneas afectadas | Categoría | Impacto principal |
|---|-----------------|-----------|-------------------|
| 1 | Línea 2 | Accesibilidad (WCAG 1.4.4) | Zoom libre para usuarios con baja visión |
| 2 | Líneas 376–388 | Accesibilidad (WCAG 2.4.4) + UX | Redes sociales navegables por teclado |
| 3 | Líneas 61–62, 238–271, 433–465 | UX + Funcionalidad | Feedback visual real en reproductor |
| 4 | Línea 119 | Performance (LCP / Core Web Vitals) | Imagen hero carga con máxima prioridad |
| 5 | Líneas 68–69, 74, 113 | Accesibilidad (WCAG 2.4.1) | Navegación por teclado sin fricción |
| 6 | Líneas 63–66, 144–215 | Accesibilidad + SEO + UX | Imágenes semánticas, tarjetas clicables |
| 7 | Líneas 88, 107, 296–349, 360, 467–477 | Funcionalidad + UX | Navegación completa, formulario funcional |
