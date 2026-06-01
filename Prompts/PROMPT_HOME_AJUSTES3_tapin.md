# Ajustes al HOME de tapin.cl — Tercera pasada

## Contexto

Soy Agustín, diseñador de Tap In. Ya ejecutaste el primer refactor del HOME post-reunión Diego (`PROMPT_HOME_tapin.md`) y la segunda pasada de ajustes (`PROMPT_HOME_AJUSTES_tapin.md`). Esta es la **tercera pasada** con ajustes específicos sobre 4 zonas del home.

Los cambios son quirúrgicos, no un refactor desde cero. **No vuelvas a tocar estructuras ya armadas** salvo las que se mencionan explícitamente acá.

---

## Archivos involucrados

- `index.html` (cambios mayores en 4 secciones)
- `styles.css` (ajustes CSS de trust-strip, moments carousel, ecosistema)
- `prodv6.css` (ajustes mayores en sección Productos + nuevos mockups animados)
- `main.js` (lógica del nuevo carrusel de Comunidad + animaciones de mockups + interactividad ecosistema)

---

## Reglas generales

1. **No rompas lo que funciona.** Toda lógica de auto-rotación, dropdowns y formularios debe seguir operativa.
2. **Vanilla HTML/CSS/JS, sin frameworks.**
3. **Mobile responsive siempre.** Cada cambio se verifica en ≤ 480px.
4. **Mantén el sistema de diseño:** paleta morada (`#9B8EF0`, `#6B5CE7`, `#4A3CAE`), Poppins, sombras y radios actuales.
5. **CSS huérfano:** márcalo con `/* HUÉRFANO 3RA PASADA — revisar */`. No borres todavía.
6. **Cada cambio importante** debe llevar un comentario HTML breve explicando qué hace.
7. **Actualiza las query strings** de los CSS a `?v=20260521a`.
8. **Vocabulario aprobado para todo el copy:** *registra, notifica, valida, descuenta, recarga, acompañar, simplificar, sistema, herramienta*.
   **NO usar jamás:** *bloqueo, biométrico, pasarela de pago, morosidad, control, auditoría, fiscalización, centralización, optimización, plataforma* (preferir *sistema* o *herramienta*).

---

## SECCIÓN 1 · Trust-strip title (rediseño visual)

**Estado actual:**

```css
.trust-strip-title {
  text-align: center;
  font-size: 12px;
  font-weight: 500;
  letter-spacing: .04em;
  color: #6B6A7D;
  margin: 0 0 28px;
}
```

Texto: `Operando hoy en algunos colegios de Chile y Perú`.

**Problema:** demasiado plano, no comunica jerarquía ni invita a leer.

**No tocar:** el carrusel de logos (`.trust-strip-carousel`, `.trust-strip-track`, `.trust-strip-item`) **se mantiene tal cual**. Solo cambia el título de arriba.

### 1.1 · Nuevo HTML del título

Reemplaza la línea actual:

```html
<p class="trust-strip-title">Operando hoy en algunos colegios de Chile y Perú</p>
```

Por una estructura con pill + dot animado:

```html
<div class="trust-strip-title-wrap">
  <span class="trust-strip-title-pill">
    <span class="trust-strip-title-dot" aria-hidden="true"></span>
    <span class="trust-strip-title-text">Operando hoy en algunos colegios de Chile y Perú</span>
  </span>
</div>
```

### 1.2 · CSS del nuevo título

Reemplaza el CSS actual de `.trust-strip-title` por:

```css
/* Wrapper que centra horizontalmente el pill */
.trust-strip-title-wrap {
  display: flex;
  justify-content: center;
  margin: 0 0 18px;  /* Antes 28px: pegar más al carrusel */
}

/* Pill con borde sutil, conecta visualmente con la paleta morada */
.trust-strip-title-pill {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  padding: 8px 16px;
  background: rgba(155, 142, 240, 0.08);
  border: 1px solid rgba(155, 142, 240, 0.18);
  border-radius: 999px;
  white-space: nowrap;
}

/* Dot animado (pulse), mismo patrón que .hl-trust-dot del hero */
.trust-strip-title-dot {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: #6B5CE7;
  box-shadow: 0 0 0 4px rgba(107, 92, 231, 0.12);
  animation: trustStripDotPulse 2.6s ease-in-out infinite;
  flex-shrink: 0;
}
@keyframes trustStripDotPulse {
  0%, 100% { box-shadow: 0 0 0 4px rgba(107, 92, 231, 0.12); }
  50%      { box-shadow: 0 0 0 6px rgba(107, 92, 231, 0.04); }
}

/* Texto con tipografía más institucional */
.trust-strip-title-text {
  font-size: 13.5px;
  font-weight: 600;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: rgba(74, 60, 174, 0.72);
}

/* Mobile: que no se rompa si el texto es largo */
@media (max-width: 540px) {
  .trust-strip-title-pill {
    white-space: normal;
    text-align: center;
    padding: 8px 14px;
  }
  .trust-strip-title-text {
    font-size: 12px;
    letter-spacing: 0.08em;
  }
}
```

### 1.3 · Eliminar la regla CSS antigua

Marca como huérfana la regla anterior `.trust-strip-title` (no la borres todavía).

---

## SECCIÓN 2 · Comunidad — carrusel deslizante con destacada al centro

**Estado actual:** grid de 4 cards (`.moments--carousel` con `grid-template-columns: repeat(4, 1fr)`), la activa con opacity 1 + scale, las inactivas con opacity 0.5 + grayscale. Auto-rotación cada 5s detiene la sesión al hacer click manual.

**Problemas a resolver:**

- Hoy se ven 4 cards al mismo tiempo, apretadas. Tu pedido es **3 visibles, con la del centro destacada**.
- Las cards deben tener el tamaño original de `.moments` (3 columnas), no las achicadas que tiene `--carousel`.
- El carrusel debe deslizarse continuamente: la card del centro siempre tiene full opacity, las laterales atenuadas.
- Click en una card lateral debe **mover esa card al centro** y **abrir automáticamente el panel "Ver más"**.
- Auto-rotación se detiene en click manual, pero **se reanuda cuando el usuario hace scroll fuera del carrusel y vuelve a entrar al viewport** (al re-entrar, mantiene la card que el usuario clickeó como punto de partida).

### 2.1 · Estructura HTML del carrusel

Mantén los 4 `<article class="moment">` que ya existen. Pero envuélvelos en un track desplazable. La estructura final es:

```html
<div class="moments moments--carousel">
  <div class="moments-viewport">
    <div class="moments-track">
      <!-- 4 .moment ya existentes, sin tocar contenido interno -->
      <article class="moment" data-moment="0">...</article>
      <article class="moment" data-moment="1">...</article>
      <article class="moment" data-moment="2">...</article>
      <article class="moment" data-moment="3">...</article>
    </div>
  </div>
  <!-- Los .moments-dots se eliminan: el carrusel deslizante no los necesita -->
</div>
```

**Importante:** elimina del HTML el bloque `<div class="moments-dots">...</div>` y todos sus botones `.moments-dot`. Marca como huérfanas sus reglas CSS.

### 2.2 · CSS del nuevo carrusel

Reemplaza por completo el bloque actual `.moments--carousel` (líneas 5997-6076 aprox del `styles.css`) por:

```css
/* ─── CARRUSEL DESLIZANTE DE COMUNIDAD ──────────────────────────────
   3 cards visibles. La del centro es la destacada (opacity 1, scale 1).
   Laterales atenuadas (opacity 0.55, scale 0.92).
   Track se desplaza horizontalmente cada 5s. Click en lateral → esa
   card se mueve al centro Y se abre su panel "Ver más" automáticamente. */
.moments--carousel {
  display: block;
  position: relative;
  max-width: 1200px;
  margin: 0 auto 36px;
  padding: 0;
}
.moments-viewport {
  position: relative;
  overflow: hidden;
  padding: 30px 0;  /* deja aire para el scale de las cards */
  /* Mask para que las cards laterales se difuminen hacia el borde */
  mask-image: linear-gradient(90deg, transparent 0%, #000 12%, #000 88%, transparent 100%);
  -webkit-mask-image: linear-gradient(90deg, transparent 0%, #000 12%, #000 88%, transparent 100%);
}
.moments-track {
  display: flex;
  align-items: center;
  gap: 32px;
  /* Posición horizontal del track la maneja JS via transform.
     Valor inicial centra la primera card visible. */
  transform: translateX(var(--track-x, 0));
  transition: transform 0.6s cubic-bezier(0.4, 0, 0.2, 1);
  will-change: transform;
}
.moments-track .moment {
  /* Ancho fijo · misma proporción que la versión original de 3 columnas */
  flex: 0 0 calc((100% - 64px) / 3);
  /* Las cards no destacadas: atenuadas */
  opacity: 0.55;
  transform: scale(0.92);
  filter: grayscale(30%);
  transition:
    opacity 0.55s cubic-bezier(0.4, 0, 0.2, 1),
    transform 0.55s cubic-bezier(0.4, 0, 0.2, 1),
    filter 0.55s ease;
  cursor: pointer;
}
.moments-track .moment.is-centered {
  opacity: 1;
  transform: scale(1);
  filter: grayscale(0%);
  z-index: 2;
}
.moments-track .moment:hover:not(.is-centered) {
  opacity: 0.85;
  filter: grayscale(10%);
}

/* Mobile (≤ 900px): scroll-snap horizontal con 1 card por viewport */
@media (max-width: 900px) {
  .moments-viewport {
    overflow-x: auto;
    scroll-snap-type: x mandatory;
    padding: 14px 12px;
    scrollbar-width: none;
    mask-image: none;
    -webkit-mask-image: none;
  }
  .moments-viewport::-webkit-scrollbar { display: none; }
  .moments-track {
    transform: none !important;
    gap: 14px;
  }
  .moments-track .moment {
    flex: 0 0 84%;
    scroll-snap-align: center;
    opacity: 1;
    transform: none;
    filter: none;
  }
}
```

### 2.3 · Lógica JS del nuevo carrusel

En `main.js`, sustituye la lógica actual de `moments--carousel`. La nueva tiene 4 responsabilidades:

1. **Centrar una card** (la marca con `.is-centered` y desplaza el track horizontalmente para que esa card quede en el centro del viewport).
2. **Auto-rotación cada 5 segundos** avanzando al siguiente índice.
3. **Click en card lateral** → centra esa card + abre automáticamente su `.moment-extra` (agrega clase `.is-open` a la `.moment`).
4. **Re-entrada al viewport** después de scroll: si el usuario interrumpió antes, mantiene su card centrada actual y reanuda la auto-rotación desde ahí.

Pseudocódigo guía:

```js
(function momentsCarousel() {
  const carousel = document.querySelector('.moments--carousel');
  if (!carousel) return;
  const viewport = carousel.querySelector('.moments-viewport');
  const track = carousel.querySelector('.moments-track');
  const moments = Array.from(track.querySelectorAll('.moment'));
  if (!moments.length) return;

  let centeredIdx = 0;
  let autoTimer = null;
  let userInterrupted = false;

  // Mobile: no aplicar lógica de track desplazable
  const isMobile = () => window.matchMedia('(max-width: 900px)').matches;

  const centerCard = (idx, openExtra = false) => {
    centeredIdx = (idx + moments.length) % moments.length;

    moments.forEach((m, i) => {
      m.classList.toggle('is-centered', i === centeredIdx);
      // Cierra el "Ver más" de las que no son la centrada
      if (i !== centeredIdx) m.classList.remove('is-open');
    });

    if (openExtra) {
      moments[centeredIdx].classList.add('is-open');
    } else {
      moments[centeredIdx].classList.remove('is-open');
    }

    if (isMobile()) return;

    // Calcular translateX para que la card centrada quede al medio del viewport
    const card = moments[centeredIdx];
    const viewportWidth = viewport.offsetWidth;
    const cardLeft = card.offsetLeft;
    const cardWidth = card.offsetWidth;
    const targetX = (viewportWidth / 2) - (cardLeft + cardWidth / 2);
    track.style.setProperty('--track-x', `${targetX}px`);
    track.style.transform = `translateX(${targetX}px)`;
  };

  const startAuto = () => {
    stopAuto();
    autoTimer = setInterval(() => centerCard(centeredIdx + 1), 5000);
  };
  const stopAuto = () => {
    if (autoTimer) { clearInterval(autoTimer); autoTimer = null; }
  };

  // Click en card: centra + abre "Ver más" + detiene auto-rotación
  moments.forEach((m, i) => {
    m.addEventListener('click', (e) => {
      // Si el click viene del botón "Ver más", el handler propio lo maneja
      if (e.target.closest('.moment-toggle')) return;
      userInterrupted = true;
      stopAuto();
      centerCard(i, true);
    });
  });

  // Botón "Ver más": misma lógica
  carousel.querySelectorAll('.moment-toggle').forEach(btn => {
    btn.addEventListener('click', (e) => {
      e.stopPropagation();
      const mom = btn.closest('.moment');
      const i = moments.indexOf(mom);
      userInterrupted = true;
      stopAuto();
      centerCard(i, true);
    });
  });

  // Intersection Observer: pausa auto-rotación al salir del viewport.
  // Al re-entrar: si el usuario había interrumpido, reseteamos esa flag
  // y reanudamos auto-rotación desde la card centrada actual (no desde 0).
  if ('IntersectionObserver' in window) {
    const io = new IntersectionObserver(entries => {
      entries.forEach(e => {
        if (e.isIntersecting) {
          if (userInterrupted) userInterrupted = false;
          startAuto();
        } else {
          stopAuto();
        }
      });
    }, { threshold: 0.3 });
    io.observe(carousel);
  } else {
    startAuto();
  }

  // Recalcular el centrado en resize
  window.addEventListener('resize', () => centerCard(centeredIdx));

  // Estado inicial: primera card centrada, sin "Ver más" abierto
  requestAnimationFrame(() => centerCard(0, false));
})();
```

### 2.4 · Comportamiento del panel "Ver más" en cards centradas

Hoy la clase `.is-open` en `.moment` abre el panel `.moment-extra`. Verifica que la regla CSS actual:

```css
.moment.is-open .moment-extra { ... }
```

siga funcionando exactamente igual. El JS de arriba se encarga de poner/sacar `.is-open` según corresponda. El CSS no cambia.

### 2.5 · Eliminar funcionalidad obsoleta

- Elimina del HTML el bloque `<div class="moments-dots">` con sus 4 `.moments-dot`.
- Marca como huérfanas las reglas CSS: `.moments-dots`, `.moments-dot`, `.moments-dot::after`, `.moments-dot:hover`, `.moments-dot.is-active`.
- Elimina del JS cualquier listener viejo de `.moments-dot`.

---

## SECCIÓN 3 · Sección Productos — auditoría profunda

Esta sección tiene 7 problemas. Los resuelvo todos juntos.

### 3.1 · Eliminar la auto-rotación de tabs

**Problema:** los tabs hoy auto-rotan cada 6 segundos. Esto interrumpe la lectura del visitante cuando está procesando un panel denso. Tabs deben ser navegación, no carrusel.

En `main.js`, dentro de la función `prodv7Tabs()`, elimina:
- La variable `autoTimer`.
- La función `startAuto()` y todas sus llamadas.
- La función `stopAuto()`.
- El `IntersectionObserver` que arranca la auto-rotación.

Deja solo: la lógica de click en tab + movimiento del indicador + cambio de `.is-active` entre las cards.

### 3.2 · Reducir cada panel a 2 mockups (eliminar el tercero)

Hoy cada panel tiene 3 mockups: uno hero grande + 2 acc (acc1 y acc2). **Elimina el tercer mockup (acc2) de los 4 paneles.** Solo quedan 2 por panel.

En el HTML, dentro de cada `<div class="prodv6-card-mocks">`:

- Mantén el `<article class="prodv6-mock--hero">` (el principal).
- Mantén el `<article class="prodv6-mock--acc1">`.
- **Elimina el `<article class="prodv6-mock--acc2">`** completo.

Marca como huérfanas las reglas CSS específicas de `.prodv6-mock--acc2`.

### 3.3 · Eliminar el layout `--reverse` (siempre texto a la izquierda)

Hoy los paneles 2 y 4 (CPA y Talleres) tienen `.prodv6-card-inner--reverse`: el texto se alinea a la derecha y los mockups a la izquierda. Esto rompe el flujo de lectura cuando el usuario cambia de tab.

**Acciones:**

- En el HTML, en los `<div class="prodv6-card-inner prodv6-card-inner--reverse">` de los paneles CPA y Talleres, **elimina la clase `--reverse`**.
- Marca como huérfanas las reglas CSS de `.prodv6-card-inner--reverse` y sus variantes.

Todos los paneles ahora tienen: texto a la izquierda, mockups a la derecha. Consistente.

### 3.4 · Mover el outcome arriba de los bullets

Hoy el orden vertical del texto es: tag → título → bullets → outcome → CTA. El outcome (la "promesa con número grande") queda enterrado.

**Reordena al siguiente orden en los 4 paneles:**

1. `<span class="prodv6-card-tag">` (tag con ícono)
2. `<h3 class="prodv6-card-name">` (título)
3. `<div class="prodv6-card-outcome">` (**movido arriba**: el número grande funciona como promesa)
4. `<ul class="prodv7-card-bullets">` (bullets que justifican la promesa)
5. `<a class="prodv6-card-cta">` (CTA)

### 3.5 · Eliminar las rotaciones agresivas de los mockups

Hoy los mockups tienen rotaciones (`transform: rotate(-2deg)`, `rotate(5deg)`, etc.) y se solapan visualmente. Para audiencia no técnica (foco de Diego), eso cuesta leer.

En `prodv6.css`, busca:

```css
.prodv6-card-mocks--hero .prodv6-mock--hero { ... transform: rotate(-2deg); }
.prodv6-card-mocks--hero .prodv6-mock--acc1 { ... transform: rotate(5deg); }
.prodv6-card-mocks--balanced > .prodv6-mock:nth-child(1) { transform: translateY(20px) rotate(-2deg); }
.prodv6-card-mocks--balanced > .prodv6-mock:nth-child(2) { transform: translateY(-10px); }
.prodv6-card-mocks--balanced > .prodv6-mock:nth-child(3) { transform: translateY(20px) rotate(2deg); }
```

Reemplaza las rotaciones por una variante mucho más leve (máx 1°):

```css
.prodv6-card-mocks--hero .prodv6-mock--hero { transform: rotate(-1deg); }
.prodv6-card-mocks--hero .prodv6-mock--acc1 { transform: rotate(1deg); top: 12px; right: -12px; }
/* --acc2 ya eliminado en sección 3.2 */
.prodv6-card-mocks--balanced > .prodv6-mock:nth-child(1) { transform: translateY(8px); }
.prodv6-card-mocks--balanced > .prodv6-mock:nth-child(2) { transform: translateY(-4px); }
/* --balanced solo tiene 2 hijos ahora (acc2 eliminado) */
.prodv6-card-mocks--balanced {
  grid-template-columns: repeat(2, 1fr) !important;
}
```

### 3.6 · Reforzar el indicador del tab activo

Hoy el `.prodv7-tab-indicator` es de 2.5px de alto, gradiente morado. Sobre fondo blanco con un border-bottom de 1px gris claro, se ve discreto.

Cambia a:

```css
.prodv7-tab-indicator {
  position: absolute;
  bottom: -1px;
  left: 0;
  width: var(--tab-w, 25%);
  height: 3px;
  background: linear-gradient(90deg, #9B8EF0, #6B5CE7);
  border-radius: 2px;
  transform: translateX(var(--tab-x, 0));
  transition:
    transform 0.35s cubic-bezier(0.22, 1, 0.36, 1),
    width 0.35s cubic-bezier(0.22, 1, 0.36, 1);
  pointer-events: none;
  box-shadow: 0 4px 12px rgba(107, 92, 231, 0.25);
}
```

### 3.7 · Agregar mini-strip "Otros módulos" debajo del CTA del panel activo

En cada panel `prodv6-card`, después del CTA pero dentro del `.prodv6-card-text`, agrega un mini-strip de navegación a los **3 módulos que no son el activo**.

Estructura HTML (ejemplo para el panel del Comedor — los otros 3 análogos):

```html
<div class="prodv7-others">
  <span class="prodv7-others-lab">Otros módulos:</span>
  <button type="button" class="prodv7-others-chip" data-jump-tab="cpa">
    <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
      <!-- Ícono nuevo de CPA (ver sección 3.8) -->
    </svg>
    <span>Centro de Padres</span>
  </button>
  <button type="button" class="prodv7-others-chip" data-jump-tab="gestion">
    <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
      <!-- Ícono nuevo de Gestión (ver sección 3.8) -->
    </svg>
    <span>Gestión de Proveedores</span>
  </button>
  <button type="button" class="prodv7-others-chip" data-jump-tab="ligas">
    <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
      <path d="M8 4h8v4a4 4 0 0 1-8 0V4Z"/><path d="M5 5H3v1.5a3 3 0 0 0 3 3"/><path d="M19 5h2v1.5a3 3 0 0 1-3 3"/><path d="M12 12v4"/><path d="M9.5 20h5l-.5-4h-4l-.5 4Z"/>
    </svg>
    <span>Talleres y Ligas</span>
  </button>
</div>
```

**CSS del mini-strip:**

```css
.prodv7-others {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-top: 18px;
  flex-wrap: wrap;
}
.prodv7-others-lab {
  font-size: 11px;
  font-weight: 600;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: rgba(45, 37, 96, 0.45);
  margin-right: 4px;
}
.prodv7-others-chip {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 6px 12px;
  background: transparent;
  border: 1px solid rgba(155, 142, 240, 0.30);
  border-radius: 999px;
  font-family: var(--font, 'Poppins', sans-serif);
  font-size: 12px;
  font-weight: 500;
  color: rgba(45, 37, 96, 0.72);
  cursor: pointer;
  transition: all 0.25s ease;
}
.prodv7-others-chip:hover {
  background: rgba(155, 142, 240, 0.10);
  border-color: rgba(107, 92, 231, 0.55);
  color: var(--c-main);
  transform: translateY(-1px);
}
.prodv7-others-chip svg {
  opacity: 0.75;
}
.prodv7-others-chip:hover svg {
  opacity: 1;
}
```

**Lógica JS:** al hacer click en un `.prodv7-others-chip`, se activa el tab correspondiente (mismo efecto que clickear un tab arriba). Agrega esto dentro de la función `prodv7Tabs()` en `main.js`:

```js
// Mini-strip "Otros módulos": click navega al tab indicado
section.querySelectorAll('.prodv7-others-chip').forEach(chip => {
  chip.addEventListener('click', () => {
    const target = chip.dataset.jumpTab;
    const idx = tabs.findIndex(t => t.dataset.tab === target);
    if (idx >= 0) setActive(idx);
  });
});
```

**Importante:** dentro de cada panel, el mini-strip muestra los **3 módulos que no son el actual**. No incluyas el módulo del panel donde estás.

### 3.8 · Nuevos íconos para CPA y Gestión

**Centro de Padres — ícono nuevo: hucha con moneda**

Reemplaza el SVG actual del CPA (3 figuras humanas) por una hucha estilizada con una moneda entrando. Usa este SVG (mismo stroke-width 1.8, mismo tamaño 16×16 o 20×20 según contexto):

```html
<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
  <!-- Cuerpo de la hucha -->
  <path d="M4 14c0-3.3 3.6-6 8-6s8 2.7 8 6c0 1.3-.5 2.5-1.5 3.5L19 20h-3l-.5-1.5c-1 .3-2.3.5-3.5.5s-2.5-.2-3.5-.5L8 20H5l.5-2.5C4.5 16.5 4 15.3 4 14Z"/>
  <!-- Oreja/asa pequeña arriba -->
  <path d="M9 8.5c.5-1 1.5-1.5 2.5-1.5"/>
  <!-- Ojo -->
  <circle cx="16" cy="13" r="0.8" fill="currentColor"/>
  <!-- Ranura para la moneda -->
  <path d="M10 11h4"/>
  <!-- Moneda cayendo -->
  <circle cx="12" cy="5" r="2"/>
  <path d="M12 5h.01"/>
</svg>
```

**Gestión de Proveedores — ícono nuevo: clipboard con checklist**

Reemplaza el SVG actual de Gestión (3 barras de chart) por un clipboard con líneas y un check. SVG:

```html
<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
  <!-- Tabla del clipboard -->
  <rect x="5" y="4" width="14" height="17" rx="2"/>
  <!-- Pinza superior -->
  <path d="M9 4V3a1 1 0 0 1 1-1h4a1 1 0 0 1 1 1v1"/>
  <!-- Línea 1 con check -->
  <path d="M8.5 10l1.5 1.5L13 8.5"/>
  <!-- Línea 2 -->
  <path d="M9 14h7"/>
  <!-- Línea 3 -->
  <path d="M9 17h5"/>
</svg>
```

**Aplica los nuevos íconos en TODOS los lugares donde aparezcan:**

- Tabs de Productos (`.prodv7-tab-icon`).
- Tag del panel respectivo (`.prodv6-card-tag svg`).
- Mini-strip "Otros módulos" (`.prodv7-others-chip svg`).
- Sección Ecosistema (`.prodv6-closing-cell .prodv6-closing-icon svg`).
- Cualquier otra mención de Centro de Padres o Gestión en el `index.html` que use los íconos viejos.

**No cambies los íconos del Comedor ni de Talleres y Ligas.**

### 3.9 · Mockups animados — Comedor Escolar (2 mockups)

Cada mockup debe ser una mini-animación que demuestre un beneficio sin necesidad de texto explicativo. Los 8 mockups (2 por módulo × 4 módulos) están detallados aquí y en las secciones 3.10, 3.11, 3.12.

**Tono y vocabulario:** sigue las reglas del PDF de Beneficios. Nombres chilenos (Sofía, Diego, Martina, Pedro, Camila), pesos chilenos ($2.500, $80.000, $450.000), tono profesional sin frialdad. No usar palabras prohibidas (bloqueo, biométrico, morosidad, fiscalización, plataforma, optimización).

#### Mockup 1 (hero · dashboard del operador) — Conciliación + Predicción

**Función:** demostrar que el dinero entra solo y se concilia automáticamente, Y que el casino sabe cuántos almuerzos preparar antes del día.

**Layout (mockup desktop horizontal):**

```html
<article class="prodv6-mock prodv6-mock--hero" data-mock="cas-1">
  <div class="mock-window mock-window--bare">
    <div class="mock-body">
      <div class="prodv6-mock-bar">
        <strong>Hoy en el comedor escolar</strong>
        <span class="prodv6-mock-live"><span></span> en vivo</span>
      </div>
      <!-- 3 KPIs arriba -->
      <div class="prodv6-cas-kpis">
        <div class="prodv6-cas-kpi">
          <strong class="prodv6-cas-kpi-num" data-counter-target="184">0</strong>
          <span>consumos hoy</span>
        </div>
        <div class="prodv6-cas-kpi">
          <strong class="prodv6-cas-kpi-num" data-counter-target="247">0</strong>
          <span>suscripciones</span>
        </div>
        <div class="prodv6-cas-kpi">
          <strong class="prodv6-cas-kpi-num prodv6-cas-kpi-num--money" data-counter-target="612000">$0</strong>
          <span>recaudado hoy</span>
        </div>
      </div>
      <!-- Feed de pagos entrando con CONCILIADO ✓ -->
      <div class="prodv6-cas-feed" id="prodv6CasFeed">
        <!-- Items inyectados dinámicamente por JS desde un pool de 6 -->
      </div>
      <!-- Footer intercambiable: 5s "tickets hoy" ↔ 3s "demanda semanal" -->
      <div class="prodv6-cas-foot-swap">
        <div class="prodv6-cas-foot-pane prodv6-cas-foot-pane--a is-active">
          <span class="prodv6-cas-dot"></span> 728 tickets pagados hoy · cero estimación
        </div>
        <div class="prodv6-cas-foot-pane prodv6-cas-foot-pane--b">
          <div class="prodv6-cas-foot-pane-head">
            <strong>Próxima semana · demanda confirmada</strong>
          </div>
          <div class="prodv6-cas-days-mini">
            <div class="prodv6-cas-day-mini"><span style="--h:78%"></span><em>lun</em><b>156</b></div>
            <div class="prodv6-cas-day-mini"><span style="--h:45%"></span><em>mar</em><b>89</b></div>
            <div class="prodv6-cas-day-mini prodv6-cas-day-mini--peak"><span style="--h:89%"></span><em>mié</em><b>178</b></div>
            <div class="prodv6-cas-day-mini"><span style="--h:71%"></span><em>jue</em><b>142</b></div>
            <div class="prodv6-cas-day-mini"><span style="--h:82%"></span><em>vie</em><b>163</b></div>
          </div>
          <span class="prodv6-cas-foot-pane-note">Insumos calculados · cero desperdicio</span>
        </div>
      </div>
    </div>
  </div>
</article>
```

**CSS clave:**

```css
.prodv6-cas-kpis {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 12px;
  margin: 12px 0;
}
.prodv6-cas-kpi {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  padding: 10px 12px;
  background: rgba(155, 142, 240, 0.06);
  border-radius: 10px;
}
.prodv6-cas-kpi-num {
  font-size: 22px;
  font-weight: 800;
  color: var(--c-main);
  line-height: 1;
  font-variant-numeric: tabular-nums;
}
.prodv6-cas-kpi span {
  font-size: 10px;
  color: rgba(45, 37, 96, 0.55);
  margin-top: 4px;
}

.prodv6-cas-feed {
  display: flex;
  flex-direction: column;
  gap: 6px;
  margin: 14px 0;
}
.prodv6-cas-feed-item {
  display: grid;
  grid-template-columns: 1fr auto auto;
  align-items: center;
  gap: 10px;
  padding: 8px 10px;
  background: #fff;
  border: 1px solid rgba(155, 142, 240, 0.16);
  border-radius: 8px;
  font-size: 11px;
}
.prodv6-cas-feed-item--new {
  animation: prodv6CasFeedIn 0.4s ease-out;
}
@keyframes prodv6CasFeedIn {
  from { opacity: 0; transform: translateY(-6px); }
  to   { opacity: 1; transform: translateY(0); }
}
.prodv6-cas-feed-conciliado {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  padding: 3px 8px;
  background: rgba(46, 123, 74, 0.10);
  color: #2E7B4A;
  font-size: 9px;
  font-weight: 700;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  border-radius: 999px;
  animation: prodv6CasConciliadoPulse 1.4s ease-out;
}
@keyframes prodv6CasConciliadoPulse {
  0%   { box-shadow: 0 0 0 0 rgba(46, 123, 74, 0.40); }
  60%  { box-shadow: 0 0 0 8px rgba(46, 123, 74, 0); }
  100% { box-shadow: 0 0 0 0 rgba(46, 123, 74, 0); }
}

/* Footer intercambiable */
.prodv6-cas-foot-swap {
  position: relative;
  min-height: 44px;
}
.prodv6-cas-foot-pane {
  position: absolute;
  inset: 0;
  opacity: 0;
  visibility: hidden;
  transition: opacity 0.4s ease, visibility 0s linear 0.4s;
}
.prodv6-cas-foot-pane.is-active {
  opacity: 1;
  visibility: visible;
  transition: opacity 0.4s ease, visibility 0s linear 0s;
}

/* Pane B (predicción semanal) */
.prodv6-cas-foot-pane--b {
  display: flex;
  flex-direction: column;
  gap: 6px;
}
.prodv6-cas-days-mini {
  display: grid;
  grid-template-columns: repeat(5, 1fr);
  gap: 6px;
  align-items: end;
  height: 38px;
}
.prodv6-cas-day-mini {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 2px;
  position: relative;
  height: 100%;
  justify-content: flex-end;
}
.prodv6-cas-day-mini span {
  width: 100%;
  background: linear-gradient(180deg, #9B8EF0, #6B5CE7);
  border-radius: 3px 3px 0 0;
  height: var(--h, 50%);
  /* Sweep animado izquierda → derecha cuando el pane B se activa */
  transform-origin: bottom;
  animation: prodv6CasBarRise 0.5s cubic-bezier(0.4, 0, 0.2, 1);
}
@keyframes prodv6CasBarRise {
  from { transform: scaleY(0); }
  to   { transform: scaleY(1); }
}
.prodv6-cas-day-mini--peak span {
  background: linear-gradient(180deg, #6B5CE7, #4A3CAE);
}
.prodv6-cas-day-mini em {
  font-size: 8px;
  font-style: normal;
  color: rgba(45, 37, 96, 0.55);
}
.prodv6-cas-day-mini b {
  position: absolute;
  top: -10px;
  font-size: 8px;
  font-weight: 700;
  color: var(--c-main);
}
.prodv6-cas-foot-pane-note {
  font-size: 9px;
  color: rgba(46, 123, 74, 0.85);
  font-weight: 600;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  text-align: center;
}
```

**Lógica JS (agregar dentro de `main.js`, dentro o cerca del bloque de productos):**

```js
(function prodv6CasinoMockup() {
  const mock = document.querySelector('[data-mock="cas-1"]');
  if (!mock) return;

  // Pool de pagos del comedor (siempre nombres chilenos)
  const pagoPool = [
    { nombre: 'Familia García',  monto: '$2.500' },
    { nombre: 'Familia Pérez',   monto: '$2.500' },
    { nombre: 'Familia Soto',    monto: '$5.000' },
    { nombre: 'Familia López',   monto: '$2.500' },
    { nombre: 'Familia Rojas',   monto: '$7.500' },
    { nombre: 'Familia Muñoz',   monto: '$2.500' }
  ];
  let poolIdx = 0;

  const feed = mock.querySelector('#prodv6CasFeed');
  const kpisNums = mock.querySelectorAll('.prodv6-cas-kpi-num');
  const paneA = mock.querySelector('.prodv6-cas-foot-pane--a');
  const paneB = mock.querySelector('.prodv6-cas-foot-pane--b');

  // Inicializar feed con 3 items estáticos
  const seedFeed = () => {
    feed.innerHTML = '';
    for (let i = 0; i < 3; i++) {
      const p = pagoPool[i];
      const item = document.createElement('div');
      item.className = 'prodv6-cas-feed-item';
      item.innerHTML = `
        <span>${p.nombre} pagó ${p.monto}</span>
        <span class="prodv6-cas-feed-conciliado">conciliado ✓</span>
        <span class="prodv6-cas-feed-time">hace ${i * 12 + 4}s</span>
      `;
      feed.appendChild(item);
    }
    poolIdx = 3;
  };

  // Inyectar nuevo pago cada 3s
  const pushPago = () => {
    if (!feed) return;
    const p = pagoPool[poolIdx % pagoPool.length];
    poolIdx++;
    const item = document.createElement('div');
    item.className = 'prodv6-cas-feed-item prodv6-cas-feed-item--new';
    item.innerHTML = `
      <span>${p.nombre} pagó ${p.monto}</span>
      <span class="prodv6-cas-feed-conciliado">conciliado ✓</span>
      <span class="prodv6-cas-feed-time">hace 1s</span>
    `;
    feed.insertBefore(item, feed.firstChild);
    // Mantener máximo 3 items visibles
    while (feed.children.length > 3) feed.removeChild(feed.lastChild);
    // Subir KPI "recaudado hoy"
    const moneyKpi = mock.querySelector('.prodv6-cas-kpi-num--money');
    if (moneyKpi) {
      const target = parseInt(moneyKpi.dataset.counterTarget) + Math.floor(Math.random() * 2500 + 1000);
      moneyKpi.dataset.counterTarget = target;
      moneyKpi.textContent = `$${(target / 1000).toFixed(0)}K`;
    }
  };

  // Counter animado de los KPIs (de 0 al target en 1.5s) — solo primera vez al entrar al viewport
  const animateCounters = () => {
    kpisNums.forEach(num => {
      const target = parseInt(num.dataset.counterTarget);
      if (isNaN(target)) return;
      const isMoney = num.classList.contains('prodv6-cas-kpi-num--money');
      const duration = 1500;
      const startTime = performance.now();
      const step = (now) => {
        const elapsed = now - startTime;
        const progress = Math.min(elapsed / duration, 1);
        const eased = 1 - Math.pow(1 - progress, 3);
        const val = Math.round(target * eased);
        num.textContent = isMoney ? `$${(val / 1000).toFixed(0)}K` : val.toString();
        if (progress < 1) requestAnimationFrame(step);
      };
      requestAnimationFrame(step);
    });
  };

  // Footer intercambiable: 5s pane A ↔ 3s pane B con crossfade
  const swapFooter = () => {
    if (paneA.classList.contains('is-active')) {
      paneA.classList.remove('is-active');
      paneB.classList.add('is-active');
      // Re-trigger animación de barras
      paneB.querySelectorAll('.prodv6-cas-day-mini span').forEach((bar, i) => {
        bar.style.animation = 'none';
        // eslint-disable-next-line no-unused-expressions
        bar.offsetHeight;
        bar.style.animation = `prodv6CasBarRise 0.5s cubic-bezier(0.4, 0, 0.2, 1) ${i * 0.08}s both`;
      });
      setTimeout(swapFooter, 3000);
    } else {
      paneB.classList.remove('is-active');
      paneA.classList.add('is-active');
      setTimeout(swapFooter, 5000);
    }
  };

  // Activar todo cuando el panel del Comedor entra al viewport
  if ('IntersectionObserver' in window) {
    let started = false;
    const card = mock.closest('.prodv6-card');
    if (!card) return;
    const io = new IntersectionObserver(entries => {
      entries.forEach(e => {
        if (e.isIntersecting && card.classList.contains('is-active') && !started) {
          started = true;
          seedFeed();
          animateCounters();
          setInterval(pushPago, 3000);
          setTimeout(swapFooter, 5000);
        }
      });
    }, { threshold: 0.3 });
    io.observe(card);
  }
})();
```

#### Mockup 2 (mobile · validación con respaldo) — Validación + Notificación al apoderado

**Función:** demostrar que solo los estudiantes con saldo válido pasan al comedor, sin que esto genere conflicto entre operador y apoderado, porque hay registro y notificación automática.

**Layout (mockup mobile / phone vertical):**

```html
<article class="prodv6-mock prodv6-mock--acc prodv6-mock--acc1" data-mock="cas-2">
  <div class="mock-phone">
    <div class="mock-phone-body">
      <div class="prodv6-cas-valid-head">
        <strong>Validación al comedor</strong>
        <span>Hoy · 12:38</span>
      </div>
      <!-- Lista de últimas validaciones (mayoría OK + el caso de Juan al final) -->
      <div class="prodv6-cas-valid-list">
        <div class="prodv6-cas-valid-row prodv6-cas-valid-row--ok">
          <span class="prodv6-cas-valid-check">✓</span>
          <span class="prodv6-cas-valid-name">Sofía Martínez · 5°B</span>
          <span class="prodv6-cas-valid-saldo">$7.500</span>
        </div>
        <div class="prodv6-cas-valid-row prodv6-cas-valid-row--ok">
          <span class="prodv6-cas-valid-check">✓</span>
          <span class="prodv6-cas-valid-name">Diego Soto · 7°A</span>
          <span class="prodv6-cas-valid-saldo">$12.000</span>
        </div>
        <div class="prodv6-cas-valid-row prodv6-cas-valid-row--ok">
          <span class="prodv6-cas-valid-check">✓</span>
          <span class="prodv6-cas-valid-name">Camila Pérez · 3°A</span>
          <span class="prodv6-cas-valid-saldo">$5.000</span>
        </div>
        <!-- Fila de Juan: sin saldo, con notificación automática enviada -->
        <div class="prodv6-cas-valid-row prodv6-cas-valid-row--alert">
          <span class="prodv6-cas-valid-alert-dot"></span>
          <span class="prodv6-cas-valid-name">Juan Rojas · 6°B</span>
          <span class="prodv6-cas-valid-saldo prodv6-cas-valid-saldo--zero">$0</span>
        </div>
      </div>
      <!-- Push notification al apoderado: aparece automáticamente -->
      <div class="prodv6-cas-valid-push">
        <div class="prodv6-cas-valid-push-head">
          <span>Tap In · al apoderado</span>
          <span>ahora</span>
        </div>
        <strong>Saldo agotado · Juan Rojas</strong>
        <p>Recarga para que pueda almorzar mañana →</p>
      </div>
      <span class="prodv6-cas-valid-foot">Cada consumo, con saldo verificado y registro</span>
    </div>
  </div>
</article>
```

**CSS clave:**

```css
.prodv6-cas-valid-head {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 8px 4px 6px;
  border-bottom: 1px solid rgba(155, 142, 240, 0.16);
  margin-bottom: 8px;
}
.prodv6-cas-valid-head strong {
  font-size: 12px;
  color: var(--c-text);
}
.prodv6-cas-valid-head span {
  font-size: 10px;
  color: rgba(45, 37, 96, 0.55);
}
.prodv6-cas-valid-list {
  display: flex;
  flex-direction: column;
  gap: 5px;
  margin-bottom: 10px;
}
.prodv6-cas-valid-row {
  display: grid;
  grid-template-columns: 16px 1fr auto;
  align-items: center;
  gap: 8px;
  padding: 6px 8px;
  background: #fff;
  border: 1px solid rgba(155, 142, 240, 0.14);
  border-radius: 7px;
  font-size: 10.5px;
}
.prodv6-cas-valid-row--ok {
  animation: prodv6CasValidRowIn 0.4s ease-out backwards;
}
.prodv6-cas-valid-row--ok:nth-child(1) { animation-delay: 0.1s; }
.prodv6-cas-valid-row--ok:nth-child(2) { animation-delay: 0.3s; }
.prodv6-cas-valid-row--ok:nth-child(3) { animation-delay: 0.5s; }
.prodv6-cas-valid-row--alert {
  background: rgba(255, 168, 80, 0.08);
  border-color: rgba(255, 168, 80, 0.32);
  animation: prodv6CasValidRowIn 0.4s ease-out 0.7s backwards;
}
@keyframes prodv6CasValidRowIn {
  from { opacity: 0; transform: translateX(-8px); }
  to   { opacity: 1; transform: translateX(0); }
}
.prodv6-cas-valid-check {
  color: #2E7B4A;
  font-weight: 800;
}
.prodv6-cas-valid-alert-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: #C97A22;
  animation: prodv6CasValidAlertPulse 1.4s ease-in-out infinite;
}
@keyframes prodv6CasValidAlertPulse {
  0%, 100% { opacity: 0.5; transform: scale(0.85); }
  50%      { opacity: 1; transform: scale(1.1); }
}
.prodv6-cas-valid-name {
  color: var(--c-text);
  font-weight: 500;
}
.prodv6-cas-valid-saldo {
  font-size: 10px;
  font-weight: 700;
  color: var(--c-main);
  font-variant-numeric: tabular-nums;
}
.prodv6-cas-valid-saldo--zero {
  color: #C97A22;
}

/* Push notification del apoderado */
.prodv6-cas-valid-push {
  padding: 10px;
  background: linear-gradient(135deg, #2D2560, #4A3CAE);
  color: #fff;
  border-radius: 10px;
  margin-bottom: 8px;
  animation: prodv6CasValidPushIn 0.5s ease-out 1.4s backwards;
  box-shadow: 0 8px 20px -8px rgba(74, 60, 174, 0.5);
}
@keyframes prodv6CasValidPushIn {
  from { opacity: 0; transform: scale(0.9) translateY(8px); }
  to   { opacity: 1; transform: scale(1) translateY(0); }
}
.prodv6-cas-valid-push-head {
  display: flex;
  justify-content: space-between;
  font-size: 9px;
  opacity: 0.7;
  margin-bottom: 4px;
}
.prodv6-cas-valid-push strong {
  display: block;
  font-size: 11px;
  margin-bottom: 2px;
}
.prodv6-cas-valid-push p {
  font-size: 10px;
  margin: 0;
  opacity: 0.85;
  line-height: 1.4;
}
.prodv6-cas-valid-foot {
  display: block;
  text-align: center;
  font-size: 9px;
  font-weight: 600;
  letter-spacing: 0.05em;
  color: rgba(45, 37, 96, 0.55);
  padding-top: 4px;
}
```

**Lógica JS (mismo archivo, dentro o cerca del mockup anterior):**

```js
(function prodv6CasinoValidMockup() {
  const mock = document.querySelector('[data-mock="cas-2"]');
  if (!mock) return;

  // Loop: cada 9s reinicia las animaciones (las 3 filas OK + la alerta + el push)
  const loop = () => {
    const rows = mock.querySelectorAll('.prodv6-cas-valid-row, .prodv6-cas-valid-push');
    rows.forEach(r => {
      r.style.animation = 'none';
      // eslint-disable-next-line no-unused-expressions
      r.offsetHeight;
      r.style.animation = '';
    });
  };

  if ('IntersectionObserver' in window) {
    const card = mock.closest('.prodv6-card');
    if (!card) return;
    const io = new IntersectionObserver(entries => {
      entries.forEach(e => {
        if (e.isIntersecting && card.classList.contains('is-active')) {
          loop();
          setInterval(loop, 9000);
        }
      });
    }, { threshold: 0.3 });
    io.observe(card);
  }
})();
```

### 3.10 · Mockups animados — Centro de Padres (2 mockups)

#### Mockup 1 (hero · mobile · flujo de aprobación 3 pasos)

**Función:** demostrar trazabilidad completa de cada gasto del CPA. Cada paso queda registrado con nombre y hora.

**Layout:** phone vertical con cabecera del gasto + 3 steps que se van completando uno a uno con check verde y timestamp.

**Animación clave:**

- Step 1 ("Sofía · Delegada") aparece con check ✓ y "09:12" en typewriter.
- Pausa 1.2s.
- Step 2 ("Daniela · Tesorera") aparece con check ✓ y "10:24" en typewriter.
- Pausa 1.2s.
- Step 3 ("Pagar · boleta · Secretaria") aparece con check ✓ y "11:30" en typewriter.
- Pausa 2.5s.
- Reset y loop.

Reutiliza la estructura HTML existente del mockup actual del CPA flow (`<div class="prodv6-cpa-flow-head">` + `<div class="prodv6-cpa-steps">`). Ya está. Solo necesita el JS de animación de aparición y timestamps animados.

JS:

```js
(function prodv6CpaFlowMockup() {
  const mock = document.querySelector('[data-mock="cpa-1"]');
  if (!mock) return;

  const steps = mock.querySelectorAll('.prodv6-cpa-step');
  if (!steps.length) return;

  const reset = () => {
    steps.forEach(s => {
      s.classList.remove('is-revealed');
    });
  };

  const reveal = (idx) => {
    if (idx >= steps.length) return;
    steps[idx].classList.add('is-revealed');
    setTimeout(() => reveal(idx + 1), 1200);
  };

  const loop = () => {
    reset();
    setTimeout(() => reveal(0), 400);
  };

  if ('IntersectionObserver' in window) {
    const card = mock.closest('.prodv6-card');
    if (!card) return;
    const io = new IntersectionObserver(entries => {
      entries.forEach(e => {
        if (e.isIntersecting && card.classList.contains('is-active')) {
          loop();
          setInterval(loop, 6500);
        }
      });
    }, { threshold: 0.3 });
    io.observe(card);
  }
})();
```

CSS adicional para la animación:

```css
.prodv6-cpa-step {
  opacity: 0.3;
  transition: opacity 0.4s ease;
}
.prodv6-cpa-step.is-revealed {
  opacity: 1;
  animation: prodv6CpaStepReveal 0.4s ease-out;
}
@keyframes prodv6CpaStepReveal {
  from { transform: translateX(-6px); }
  to   { transform: translateX(0); }
}
```

#### Mockup 2 (acc · mobile · colecta del bingo)

**Función:** demostrar que las colectas avanzan solas, los apoderados pagan desde el celular y se ve en tiempo real quién pagó y quién no.

**Layout:** phone vertical con card del bingo (monto recaudado / meta / barra de progreso) + feed corto de pagos que entran.

**Animación clave:**

- La barra de progreso sube de 70% → 74% → 78% cada 3 segundos.
- El monto recaudado arriba ($1.840.000 → $1.860.000 → $1.890.000) sube en sincronía.
- Cada vez que sube la barra, entra una nueva fila al feed: "Familia [X] aportó $20.000".
- El feed tiene máximo 3 filas visibles; la más vieja sale por abajo.
- Loop reseteando cada 12 segundos.

Reutiliza la estructura existente del mockup `[data-mock="cpa-2"]` (`<div class="prodv6-cpa-colecta">`). Agrega un feed nuevo abajo del progress.

HTML actualizado:

```html
<article class="prodv6-mock" data-mock="cpa-2">
  <div class="mock-phone">
    <div class="mock-phone-body">
      <div class="prodv6-cpa-colecta">
        <span class="prodv6-col-lab">Bingo fin de año</span>
        <strong class="prodv6-col-amt" id="cpaColAmt">$1.840.000</strong>
        <span class="prodv6-col-goal">de $2.500.000 · <span id="cpaColFamilias">42</span> de 56 familias</span>
        <div class="prodv6-col-progress">
          <div class="prodv6-col-progress-fill" id="cpaColFill" style="--w: 73.6%"></div>
        </div>
      </div>
      <div class="prodv6-cpa-col-feed" id="cpaColFeed">
        <!-- Inyectado por JS -->
      </div>
    </div>
  </div>
</article>
```

JS:

```js
(function prodv6CpaColectaMockup() {
  const mock = document.querySelector('[data-mock="cpa-2"]');
  if (!mock) return;

  const amt = mock.querySelector('#cpaColAmt');
  const fam = mock.querySelector('#cpaColFamilias');
  const fill = mock.querySelector('#cpaColFill');
  const feed = mock.querySelector('#cpaColFeed');

  const pool = [
    { nombre: 'Familia Vargas',    monto: 25000 },
    { nombre: 'Familia Castillo',  monto: 20000 },
    { nombre: 'Familia Espinoza',  monto: 25000 },
    { nombre: 'Familia Riveros',   monto: 20000 },
    { nombre: 'Familia Tapia',     monto: 25000 }
  ];

  let total = 1840000;
  let familias = 42;
  let idx = 0;

  const fmt = n => '$' + n.toLocaleString('es-CL');

  const tick = () => {
    if (idx >= pool.length) {
      // Reset
      total = 1840000;
      familias = 42;
      idx = 0;
      feed.innerHTML = '';
      amt.textContent = fmt(total);
      fam.textContent = familias;
      fill.style.setProperty('--w', '73.6%');
      return;
    }

    const p = pool[idx];
    total += p.monto;
    familias += 1;
    idx++;

    amt.textContent = fmt(total);
    fam.textContent = familias;
    const pct = Math.min((total / 2500000) * 100, 100);
    fill.style.setProperty('--w', `${pct}%`);

    const item = document.createElement('div');
    item.className = 'prodv6-cpa-col-feed-item';
    item.innerHTML = `
      <span class="prodv6-cpa-col-feed-dot"></span>
      <span class="prodv6-cpa-col-feed-name">${p.nombre} aportó</span>
      <span class="prodv6-cpa-col-feed-amt">${fmt(p.monto)}</span>
    `;
    feed.insertBefore(item, feed.firstChild);
    while (feed.children.length > 3) feed.removeChild(feed.lastChild);
  };

  if ('IntersectionObserver' in window) {
    const card = mock.closest('.prodv6-card');
    if (!card) return;
    const io = new IntersectionObserver(entries => {
      entries.forEach(e => {
        if (e.isIntersecting && card.classList.contains('is-active')) {
          setInterval(tick, 3000);
        }
      });
    }, { threshold: 0.3 });
    io.observe(card);
  }
})();
```

CSS adicional:

```css
.prodv6-col-progress-fill {
  width: var(--w, 0%) !important;
  transition: width 0.6s cubic-bezier(0.4, 0, 0.2, 1);
}
.prodv6-cpa-col-feed {
  display: flex;
  flex-direction: column;
  gap: 4px;
  margin-top: 10px;
}
.prodv6-cpa-col-feed-item {
  display: grid;
  grid-template-columns: 8px 1fr auto;
  gap: 6px;
  align-items: center;
  padding: 5px 8px;
  background: rgba(46, 123, 74, 0.06);
  border-radius: 6px;
  font-size: 10px;
  animation: prodv6CpaColFeedIn 0.4s ease-out;
}
@keyframes prodv6CpaColFeedIn {
  from { opacity: 0; transform: translateX(-6px); }
  to   { opacity: 1; transform: translateX(0); }
}
.prodv6-cpa-col-feed-dot {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: #2E7B4A;
}
.prodv6-cpa-col-feed-name {
  color: var(--c-text);
  font-weight: 500;
}
.prodv6-cpa-col-feed-amt {
  color: #2E7B4A;
  font-weight: 700;
  font-variant-numeric: tabular-nums;
}
```

### 3.11 · Mockups animados — Gestión de Proveedores (2 mockups)

#### Mockup 1 (hero · desktop · panel de aseo)

**Función:** demostrar que el director ve el avance del trabajo del proveedor en vivo, sin caminar el colegio.

**Layout:** panel desktop con lista de sectores. Cada cierto tiempo un sector cambia de "pendiente" a "completado ✓" con timestamp.

**Animación clave:**

- Estado inicial: 3 sectores completados, 1 en curso (spinner), 1 pendiente.
- Cada 2.5s, un sector "pendiente" se mueve a "en curso" y otro "en curso" pasa a "completado".
- Cuando los 5 están completados, aparece un pulse verde "TURNO CERRADO · 9 de 9 sectores · 11:38".
- Pausa 3s y reset.

Reutiliza la estructura HTML del mockup `[data-mock="gest-1"]` (`<div class="prodv6-gest-sectors">`). Agrega lógica JS:

```js
(function prodv6GestSectorsMockup() {
  const mock = document.querySelector('[data-mock="gest-1"]');
  if (!mock) return;

  const sectors = mock.querySelectorAll('.prodv6-gest-sector');
  const pct = mock.querySelector('.prodv6-gest-pct');
  let step = 0;

  const reset = () => {
    sectors.forEach((s, i) => {
      s.classList.remove('prodv6-gest-sector--ok', 'prodv6-gest-sector--active');
      if (i < 3) s.classList.add('prodv6-gest-sector--ok');
      else if (i === 3) s.classList.add('prodv6-gest-sector--active');
    });
    if (pct) pct.textContent = '3 de 9 sectores';
    step = 0;
  };

  const advance = () => {
    step++;
    if (step > sectors.length) {
      setTimeout(reset, 3000);
      return;
    }
    sectors.forEach((s, i) => {
      s.classList.remove('prodv6-gest-sector--ok', 'prodv6-gest-sector--active');
      if (i < 3 + step) s.classList.add('prodv6-gest-sector--ok');
      else if (i === 3 + step) s.classList.add('prodv6-gest-sector--active');
    });
    if (pct) {
      const done = 3 + step;
      pct.textContent = done >= 5 ? `9 de 9 sectores ✓` : `${done} de 9 sectores`;
    }
  };

  if ('IntersectionObserver' in window) {
    const card = mock.closest('.prodv6-card');
    if (!card) return;
    const io = new IntersectionObserver(entries => {
      entries.forEach(e => {
        if (e.isIntersecting && card.classList.contains('is-active')) {
          reset();
          setInterval(advance, 2500);
        }
      });
    }, { threshold: 0.3 });
    io.observe(card);
  }
})();
```

#### Mockup 2 (acc · mobile · reclamo con foto y resolución)

**Función:** demostrar que los reclamos quedan registrados, se asignan, se atienden y cierran con evidencia.

**Layout:** phone vertical con card del reclamo.

**Animación clave:**

- Estado 1 (2s): "Reportado · Pendiente" con dot naranja.
- Estado 2 (2s): "En revisión" con spinner azul.
- Estado 3 (2.5s): "Resuelto ✓ · 18hrs" con check verde grande con pulse.
- Pausa 1.5s.
- Reset y loop.

Reutiliza estructura del mockup `[data-mock="gest-2"]`. Agrega 3 estados en el HTML:

```html
<article class="prodv6-mock prodv6-mock--acc prodv6-mock--acc1" data-mock="gest-2">
  <div class="mock-phone">
    <div class="mock-phone-body">
      <div class="prodv6-gest-claim">
        <span class="prodv6-claim-tag" id="gestClaimTag">Reclamo · Pendiente</span>
        <strong>Ventana aula 12 rota</strong>
        <span class="prodv6-claim-reporter">Reportado por Carla · 09:40</span>
        <div class="prodv6-claim-photo" aria-hidden="true"></div>
        <span class="prodv6-claim-time" id="gestClaimTime">Esperando asignación</span>
        <div class="prodv6-claim-status" id="gestClaimStatus">
          <span class="prodv6-claim-status-dot prodv6-claim-status-dot--pending"></span>
          <span class="prodv6-claim-status-text">Pendiente</span>
        </div>
      </div>
    </div>
  </div>
</article>
```

JS:

```js
(function prodv6GestClaimMockup() {
  const mock = document.querySelector('[data-mock="gest-2"]');
  if (!mock) return;

  const tag = mock.querySelector('#gestClaimTag');
  const time = mock.querySelector('#gestClaimTime');
  const status = mock.querySelector('#gestClaimStatus');

  const states = [
    { tag: 'Reclamo · Pendiente',    time: 'Esperando asignación',  dotClass: 'prodv6-claim-status-dot--pending',  text: 'Pendiente' },
    { tag: 'Reclamo · En revisión',  time: 'Asignado a mantención · 09:55', dotClass: 'prodv6-claim-status-dot--review',   text: 'En revisión' },
    { tag: 'Reclamo · Resuelto',     time: 'Resuelto en 18 hrs · foto adjunta', dotClass: 'prodv6-claim-status-dot--done',  text: 'Resuelto ✓' }
  ];

  let idx = 0;

  const apply = () => {
    const s = states[idx];
    tag.textContent = s.tag;
    time.textContent = s.time;
    const dot = status.querySelector('.prodv6-claim-status-dot');
    const text = status.querySelector('.prodv6-claim-status-text');
    dot.className = 'prodv6-claim-status-dot ' + s.dotClass;
    text.textContent = s.text;
    idx = (idx + 1) % states.length;
  };

  if ('IntersectionObserver' in window) {
    const card = mock.closest('.prodv6-card');
    if (!card) return;
    const io = new IntersectionObserver(entries => {
      entries.forEach(e => {
        if (e.isIntersecting && card.classList.contains('is-active')) {
          apply();
          setInterval(apply, 2200);
        }
      });
    }, { threshold: 0.3 });
    io.observe(card);
  }
})();
```

CSS adicional:

```css
.prodv6-claim-status {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 4px 10px;
  background: #fff;
  border-radius: 999px;
  border: 1px solid rgba(155, 142, 240, 0.18);
  margin-top: 6px;
}
.prodv6-claim-status-dot {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  transition: background 0.4s ease;
}
.prodv6-claim-status-dot--pending { background: #C97A22; animation: gestPendingPulse 1.4s infinite; }
.prodv6-claim-status-dot--review  { background: #5C7BD9; animation: gestReviewSpin 1s linear infinite; }
.prodv6-claim-status-dot--done    { background: #2E7B4A; box-shadow: 0 0 0 4px rgba(46, 123, 74, 0.18); }
@keyframes gestPendingPulse {
  0%, 100% { opacity: 0.5; }
  50% { opacity: 1; }
}
@keyframes gestReviewSpin {
  /* Visual spin via box-shadow trick */
  0% { box-shadow: 0 0 0 0 rgba(92, 123, 217, 0.4); }
  50% { box-shadow: 0 0 0 4px rgba(92, 123, 217, 0); }
}
.prodv6-claim-status-text {
  font-size: 10px;
  font-weight: 600;
  color: var(--c-text);
}
```

### 3.12 · Mockups animados — Talleres y Ligas (2 mockups)

#### Mockup 1 (hero · mobile · inscripción con cupos)

**Función:** demostrar que las inscripciones se gestionan solas, cierran automáticamente al llenar cupo.

**Layout:** phone vertical con detalle del taller + contador de cupos + barra de progreso.

**Animación clave:**

- "Tenis · jueves 16:30 · 18/20 cupos" — barra al 90%.
- Pausa 2s. Sube a 19/20 (95%).
- Pausa 2s. Sube a 20/20 (100%).
- Aparece overlay "CUPO COMPLETO ✓" con verde + pulse.
- Botón cambia de "Inscribir · $45.000" a "Lista de espera".
- Pausa 3s.
- Reset.

Reutiliza estructura `[data-mock="lig-1"]`. Cambia el HTML para agregar elementos animables:

```html
<article class="prodv6-mock" data-mock="lig-1">
  <div class="mock-phone">
    <div class="mock-phone-body">
      <div class="prodv6-lig-taller">
        <span class="prodv6-lig-cat">Taller deportivo</span>
        <strong>Tenis · jueves 16:30</strong>
        <span class="prodv6-lig-fee">$45.000 / mes</span>
      </div>
      <div class="prodv6-lig-cupos">
        <div class="prodv6-lig-cupos-head">
          <span>Cupos</span>
          <strong id="ligCuposNum">18 de 20</strong>
        </div>
        <div class="prodv6-lig-cupos-bar">
          <div class="prodv6-lig-cupos-bar-fill" id="ligCuposFill" style="--w: 90%"></div>
        </div>
      </div>
      <div class="prodv6-lig-cupos-overlay" id="ligCuposOverlay">
        <span class="prodv6-lig-cupos-overlay-check">✓</span>
        <strong>Cupo completo</strong>
      </div>
      <div class="mock-app-cta" id="ligCuposCta">Inscribir · $45.000</div>
    </div>
  </div>
</article>
```

JS:

```js
(function prodv6LigInscMockup() {
  const mock = document.querySelector('[data-mock="lig-1"]');
  if (!mock) return;

  const num = mock.querySelector('#ligCuposNum');
  const fill = mock.querySelector('#ligCuposFill');
  const overlay = mock.querySelector('#ligCuposOverlay');
  const cta = mock.querySelector('#ligCuposCta');

  const states = [
    { num: '18 de 20', pct: 90,  overlay: false, cta: 'Inscribir · $45.000' },
    { num: '19 de 20', pct: 95,  overlay: false, cta: 'Inscribir · $45.000' },
    { num: '20 de 20', pct: 100, overlay: true,  cta: 'Lista de espera' }
  ];

  let idx = 0;

  const apply = () => {
    const s = states[idx];
    num.textContent = s.num;
    fill.style.setProperty('--w', `${s.pct}%`);
    overlay.classList.toggle('is-visible', s.overlay);
    cta.textContent = s.cta;
    if (s.overlay) cta.classList.add('is-full');
    else cta.classList.remove('is-full');
    idx = (idx + 1) % states.length;
  };

  if ('IntersectionObserver' in window) {
    const card = mock.closest('.prodv6-card');
    if (!card) return;
    const io = new IntersectionObserver(entries => {
      entries.forEach(e => {
        if (e.isIntersecting && card.classList.contains('is-active')) {
          apply();
          setInterval(apply, 2200);
        }
      });
    }, { threshold: 0.3 });
    io.observe(card);
  }
})();
```

CSS:

```css
.prodv6-lig-cupos-bar-fill {
  width: var(--w, 0%) !important;
  transition: width 0.5s cubic-bezier(0.4, 0, 0.2, 1);
}
.prodv6-lig-cupos-overlay {
  display: none;
  align-items: center;
  gap: 8px;
  padding: 8px 12px;
  background: rgba(46, 123, 74, 0.12);
  border: 1px solid rgba(46, 123, 74, 0.32);
  border-radius: 8px;
  margin: 8px 0;
  animation: ligCuposPulse 1.4s ease-out;
}
.prodv6-lig-cupos-overlay.is-visible { display: flex; }
@keyframes ligCuposPulse {
  0%   { box-shadow: 0 0 0 0 rgba(46, 123, 74, 0.40); }
  60%  { box-shadow: 0 0 0 10px rgba(46, 123, 74, 0); }
  100% { box-shadow: 0 0 0 0 rgba(46, 123, 74, 0); }
}
.prodv6-lig-cupos-overlay-check {
  width: 18px;
  height: 18px;
  border-radius: 50%;
  background: #2E7B4A;
  color: #fff;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  font-weight: 800;
  font-size: 11px;
}
.prodv6-lig-cupos-overlay strong {
  font-size: 11px;
  font-weight: 700;
  color: #2E7B4A;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}
.mock-app-cta.is-full {
  background: rgba(155, 142, 240, 0.15);
  color: var(--c-main);
}
```

#### Mockup 2 (acc · mobile · planilla en vivo del partido)

**Función:** demostrar que la planilla del partido se llena desde el celular, en vivo, sin papel.

**Layout:** phone vertical con marcador del partido + feed de eventos.

**Animación clave:**

- Marcador inicial: "5°B vs 6°A · 0–0 · min 0'".
- Cada 2s entra un evento al feed: "min 8' · Gol · Pedro S." y el marcador se actualiza.
- Tras el último evento, el feed tiene 4 entradas y marcador "2–1".
- Pausa 3s.
- Reset.

Reutiliza estructura `[data-mock="lig-2"]`. JS análogo a los anteriores. Saltar detalles porque el patrón ya quedó claro en los anteriores. **Tu tarea:** implementarlo siguiendo el mismo patrón (Intersection Observer + setInterval con array de estados + DOM update).

### 3.13 · CSS de altura del stack de productos (verificación)

Después de eliminar el tercer mockup, los paneles serán más bajos. Verifica que el `min-height` del `.prodv7-stack` siga siendo coherente (no debe ser excesivo, pero tampoco debe causar reflow al cambiar de panel).

Si los paneles ahora respiran en menos altura, baja el `min-height` a:

```css
.section-productos.prodv7 .prodv7-stack {
  min-height: clamp(400px, 50vh, 520px);
}
.section-productos.prodv7 .prodv6-card {
  min-height: clamp(400px, 50vh, 520px);
}
```

---

## SECCIÓN 4 · Ecosistema — vivir el "diorama del día escolar"

**Estado actual:** sección `.prodv6-closing-wrap` con título "Una sola Sofía Martínez / en los 4 módulos" + párrafo + grid 2×2 estático con 4 celdas (íconos + título + micro-status estático). Un puntito decorativo orbita las 4 celdas.

**Problemas:**

- Título personifica a Sofía (acordamos sacarlo).
- Las celdas son estáticas y no demuestran actividad real.
- La órbita no comunica nada claro.
- No hay interacción.

### 4.1 · Nuevo título y body

Reemplaza:

```html
<span class="section-kicker"><span class="kicker-dot"></span> El ecosistema</span>
<h3 class="prodv6-closing-title">Una sola Sofía Martínez<br /><span class="hl">en los 4 módulos</span></h3>
<p class="prodv6-closing-body">Sofía almuerza en el casino, su mamá ve el aporte al bingo del Centro de Padres, su papá aprueba la inscripción al taller de tenis, el director ve que el aseo de su sala se completó en tiempo. Cuatro módulos, una misma alumna, una sola plataforma que los conecta</p>
```

Por:

```html
<span class="section-kicker"><span class="kicker-dot"></span> El ecosistema</span>
<h3 class="prodv6-closing-title">La operación completa<br /><span class="hl">en tiempo real</span></h3>
<p class="prodv6-closing-body">Cada módulo opera solo. Juntos, son la operación completa de tu colegio.</p>
```

### 4.2 · Live tiles con micro-animaciones cíclicas

Cada celda del grid 2×2 deja de ser estática. Se convierte en un **mini-mockup en miniatura** que cicla una animación que demuestra el beneficio principal del módulo.

Reemplaza las 4 celdas estáticas por estas 4 nuevas:

```html
<div class="prodv6-closing-grid" aria-hidden="true">
  <!-- Celda 1 · Comedor: contador de consumos sube + avatar de Sofía aparece -->
  <a href="comedor-escolar.html" class="prodv6-closing-cell prodv6-closing-cell--live" data-eco-cell="comedor">
    <div class="prodv6-closing-cell-head">
      <span class="prodv6-closing-icon">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" width="18" height="18"><path d="M4 17.5c0-3.6 3.6-6.5 8-6.5s8 2.9 8 6.5"/><path d="M3 17.5h18"/><path d="M9 10.5V4M15 10.5V4"/><path d="M12 4v6.5"/></svg>
      </span>
      <strong>Comedor</strong>
    </div>
    <div class="prodv6-closing-cell-body">
      <div class="prodv6-closing-live-counter">
        <span class="prodv6-closing-live-num" data-eco-counter="184">0</span>
        <span class="prodv6-closing-live-lab">consumos hoy</span>
      </div>
      <div class="prodv6-closing-live-feed">
        <span class="prodv6-closing-live-feed-item">Sofía Martínez · 12:38</span>
      </div>
    </div>
    <span class="prodv6-closing-cell-link">Ver módulo →</span>
  </a>

  <!-- Celda 2 · CPA: barra de bingo subiendo + avatares aportando -->
  <a href="centro-de-padres.html" class="prodv6-closing-cell prodv6-closing-cell--live" data-eco-cell="cpa">
    <div class="prodv6-closing-cell-head">
      <span class="prodv6-closing-icon">
        <!-- Nuevo ícono: hucha con moneda (sección 3.8) -->
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" width="18" height="18">
          <path d="M4 14c0-3.3 3.6-6 8-6s8 2.7 8 6c0 1.3-.5 2.5-1.5 3.5L19 20h-3l-.5-1.5c-1 .3-2.3.5-3.5.5s-2.5-.2-3.5-.5L8 20H5l.5-2.5C4.5 16.5 4 15.3 4 14Z"/>
          <path d="M9 8.5c.5-1 1.5-1.5 2.5-1.5"/>
          <circle cx="16" cy="13" r="0.8" fill="currentColor"/>
          <path d="M10 11h4"/>
          <circle cx="12" cy="5" r="2"/>
        </svg>
      </span>
      <strong>Centro de Padres</strong>
    </div>
    <div class="prodv6-closing-cell-body">
      <div class="prodv6-closing-live-bingo">
        <span class="prodv6-closing-live-bingo-lab">Bingo solidario</span>
        <strong class="prodv6-closing-live-bingo-pct" data-eco-bingo="74">74%</strong>
        <div class="prodv6-closing-live-bingo-bar">
          <div class="prodv6-closing-live-bingo-fill" style="--w:74%"></div>
        </div>
      </div>
    </div>
    <span class="prodv6-closing-cell-link">Ver módulo →</span>
  </a>

  <!-- Celda 3 · Gestión: checklist con sectores que se marcan -->
  <a href="gestion-de-proveedores.html" class="prodv6-closing-cell prodv6-closing-cell--live" data-eco-cell="gestion">
    <div class="prodv6-closing-cell-head">
      <span class="prodv6-closing-icon">
        <!-- Nuevo ícono: clipboard checklist (sección 3.8) -->
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" width="18" height="18">
          <rect x="5" y="4" width="14" height="17" rx="2"/>
          <path d="M9 4V3a1 1 0 0 1 1-1h4a1 1 0 0 1 1 1v1"/>
          <path d="M8.5 10l1.5 1.5L13 8.5"/>
          <path d="M9 14h7"/>
          <path d="M9 17h5"/>
        </svg>
      </span>
      <strong>Gestión</strong>
    </div>
    <div class="prodv6-closing-cell-body">
      <ul class="prodv6-closing-live-check">
        <li data-eco-sector="0">Sala profesores</li>
        <li data-eco-sector="1">Patio principal</li>
        <li data-eco-sector="2">Biblioteca</li>
        <li data-eco-sector="3">Laboratorio</li>
      </ul>
    </div>
    <span class="prodv6-closing-cell-link">Ver módulo →</span>
  </a>

  <!-- Celda 4 · Talleres: contador de cupos sube -->
  <a href="ligas-y-talleres.html" class="prodv6-closing-cell prodv6-closing-cell--live" data-eco-cell="ligas">
    <div class="prodv6-closing-cell-head">
      <span class="prodv6-closing-icon">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" width="18" height="18"><path d="M8 4h8v4a4 4 0 0 1-8 0V4Z"/><path d="M5 5H3v1.5a3 3 0 0 0 3 3"/><path d="M19 5h2v1.5a3 3 0 0 1-3 3"/><path d="M12 12v4"/><path d="M9.5 20h5l-.5-4h-4l-.5 4Z"/></svg>
      </span>
      <strong>Talleres</strong>
    </div>
    <div class="prodv6-closing-cell-body">
      <div class="prodv6-closing-live-cupos">
        <span class="prodv6-closing-live-cupos-taller">Tenis · jueves</span>
        <strong class="prodv6-closing-live-cupos-num" data-eco-cupos="18">18 / 20</strong>
        <span class="prodv6-closing-live-cupos-status">cupos · inscripciones abiertas</span>
      </div>
    </div>
    <span class="prodv6-closing-cell-link">Ver módulo →</span>
  </a>

  <!-- Líneas SVG conectoras entre las 4 celdas (reemplazan la órbita) -->
  <svg class="prodv6-closing-connectors" viewBox="0 0 100 100" preserveAspectRatio="none" aria-hidden="true">
    <defs>
      <linearGradient id="closeConn" x1="0" y1="0" x2="1" y2="0">
        <stop offset="0%" stop-color="#9B8EF0" stop-opacity="0"/>
        <stop offset="50%" stop-color="#6B5CE7" stop-opacity=".55"/>
        <stop offset="100%" stop-color="#9B8EF0" stop-opacity="0"/>
      </linearGradient>
    </defs>
    <!-- Horizontal: Comedor (top-left) → CPA (top-right) -->
    <line x1="25" y1="25" x2="75" y2="25" stroke="url(#closeConn)" stroke-width="0.4" stroke-dasharray="2 2" class="prodv6-closing-conn"/>
    <!-- Horizontal: Gestión (bottom-left) → Talleres (bottom-right) -->
    <line x1="25" y1="75" x2="75" y2="75" stroke="url(#closeConn)" stroke-width="0.4" stroke-dasharray="2 2" class="prodv6-closing-conn"/>
    <!-- Vertical: Comedor → Gestión -->
    <line x1="25" y1="25" x2="25" y2="75" stroke="url(#closeConn)" stroke-width="0.4" stroke-dasharray="2 2" class="prodv6-closing-conn"/>
    <!-- Vertical: CPA → Talleres -->
    <line x1="75" y1="25" x2="75" y2="75" stroke="url(#closeConn)" stroke-width="0.4" stroke-dasharray="2 2" class="prodv6-closing-conn"/>
  </svg>
</div>
```

**Importante:** elimina del HTML el bloque `<span class="prodv6-closing-orbit"><span class="prodv6-orbit-dot"></span></span>`. Marca como huérfanas sus reglas CSS (`.prodv6-closing-orbit`, `.prodv6-orbit-dot`, `@keyframes prodv6Orbit`).

### 4.3 · CSS de las live tiles + conectores

```css
/* Las cells ahora son <a> clickeables (link al módulo) */
.prodv6-closing-cell {
  display: flex;
  flex-direction: column;
  gap: 8px;
  padding: 16px;
  background: #fff;
  border: 1px solid rgba(155, 142, 240, 0.18);
  border-radius: 18px;
  position: relative;
  z-index: 1;
  box-shadow: 0 8px 20px -10px rgba(74, 60, 174, 0.18);
  text-decoration: none;
  color: inherit;
  transition: transform 0.35s cubic-bezier(0.4, 0, 0.2, 1), box-shadow 0.35s ease;
  overflow: hidden;
}
.prodv6-closing-cell:hover {
  transform: translateY(-4px);
  box-shadow: 0 16px 36px -10px rgba(74, 60, 174, 0.30);
}
/* Cuando se hace hover en una cell, las otras 3 se atenúan ligeramente */
.prodv6-closing-grid:hover .prodv6-closing-cell {
  opacity: 0.7;
  transition: opacity 0.25s ease;
}
.prodv6-closing-grid:hover .prodv6-closing-cell:hover {
  opacity: 1;
}
.prodv6-closing-cell-head {
  display: flex;
  align-items: center;
  gap: 8px;
}
.prodv6-closing-cell-head strong {
  font-size: 13px;
  color: var(--c-text);
  font-weight: 700;
}
.prodv6-closing-cell-body {
  flex: 1;
  display: flex;
  flex-direction: column;
  justify-content: center;
  min-height: 70px;
}
.prodv6-closing-cell-link {
  font-size: 10px;
  font-weight: 600;
  color: rgba(107, 92, 231, 0.65);
  letter-spacing: 0.04em;
  text-transform: uppercase;
  opacity: 0;
  transform: translateY(4px);
  transition: opacity 0.25s ease, transform 0.25s ease;
}
.prodv6-closing-cell:hover .prodv6-closing-cell-link {
  opacity: 1;
  transform: translateY(0);
}

/* Live counter del Comedor */
.prodv6-closing-live-counter {
  display: flex;
  align-items: baseline;
  gap: 6px;
}
.prodv6-closing-live-num {
  font-size: 24px;
  font-weight: 800;
  color: var(--c-main);
  line-height: 1;
  font-variant-numeric: tabular-nums;
}
.prodv6-closing-live-lab {
  font-size: 10px;
  color: rgba(45, 37, 96, 0.55);
}
.prodv6-closing-live-feed {
  margin-top: 6px;
  min-height: 14px;
}
.prodv6-closing-live-feed-item {
  font-size: 9px;
  color: rgba(45, 37, 96, 0.65);
  animation: prodv6CloseFeedFlash 4s ease-in-out infinite;
}
@keyframes prodv6CloseFeedFlash {
  0%, 100% { opacity: 0.3; }
  20%, 80% { opacity: 1; }
}

/* Live bingo del CPA */
.prodv6-closing-live-bingo {
  display: flex;
  flex-direction: column;
  gap: 4px;
}
.prodv6-closing-live-bingo-lab {
  font-size: 10px;
  color: rgba(45, 37, 96, 0.55);
}
.prodv6-closing-live-bingo-pct {
  font-size: 20px;
  font-weight: 800;
  color: var(--c-main);
  line-height: 1;
  font-variant-numeric: tabular-nums;
}
.prodv6-closing-live-bingo-bar {
  height: 4px;
  background: rgba(155, 142, 240, 0.18);
  border-radius: 2px;
  overflow: hidden;
}
.prodv6-closing-live-bingo-fill {
  height: 100%;
  width: var(--w, 0%);
  background: linear-gradient(90deg, #9B8EF0, #6B5CE7);
  border-radius: 2px;
  transition: width 0.8s cubic-bezier(0.4, 0, 0.2, 1);
}

/* Live checklist de Gestión */
.prodv6-closing-live-check {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  flex-direction: column;
  gap: 3px;
}
.prodv6-closing-live-check li {
  font-size: 10px;
  color: rgba(45, 37, 96, 0.55);
  padding-left: 16px;
  position: relative;
  transition: color 0.3s ease;
}
.prodv6-closing-live-check li::before {
  content: '';
  position: absolute;
  left: 0;
  top: 4px;
  width: 10px;
  height: 10px;
  border-radius: 50%;
  border: 1.5px solid rgba(155, 142, 240, 0.30);
  background: transparent;
  transition: background 0.3s ease, border-color 0.3s ease;
}
.prodv6-closing-live-check li.is-done {
  color: var(--c-text);
}
.prodv6-closing-live-check li.is-done::before {
  background: #2E7B4A;
  border-color: #2E7B4A;
}
.prodv6-closing-live-check li.is-done::after {
  content: '✓';
  position: absolute;
  left: 1px;
  top: 1px;
  color: #fff;
  font-size: 8px;
  font-weight: 800;
}

/* Live cupos de Talleres */
.prodv6-closing-live-cupos {
  display: flex;
  flex-direction: column;
  gap: 3px;
}
.prodv6-closing-live-cupos-taller {
  font-size: 10px;
  color: rgba(45, 37, 96, 0.55);
}
.prodv6-closing-live-cupos-num {
  font-size: 22px;
  font-weight: 800;
  color: var(--c-main);
  line-height: 1;
  font-variant-numeric: tabular-nums;
}
.prodv6-closing-live-cupos-status {
  font-size: 9px;
  color: rgba(46, 123, 74, 0.85);
  font-weight: 600;
}

/* Líneas conectoras SVG entre las 4 celdas */
.prodv6-closing-connectors {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
  z-index: 0;
  opacity: 0.55;
}
.prodv6-closing-conn {
  stroke-dashoffset: 0;
  animation: prodv6CloseConnFlow 3s linear infinite;
}
@keyframes prodv6CloseConnFlow {
  to { stroke-dashoffset: -16; }
}
```

### 4.4 · Lógica JS de las micro-animaciones

```js
(function ecosistemaLiveTiles() {
  const wrap = document.querySelector('.prodv6-closing-wrap');
  if (!wrap) return;

  // 1. Comedor: contador de consumos sube cada 800ms hasta 184, después loop
  const comedorNum = wrap.querySelector('[data-eco-counter]');
  if (comedorNum) {
    const target = parseInt(comedorNum.dataset.ecoCounter);
    let current = 178;
    const tick = () => {
      current = current + 1;
      if (current > target + 8) current = target - 6;
      comedorNum.textContent = current;
    };
    setInterval(tick, 1500);
    comedorNum.textContent = target;
  }

  // 2. CPA: barra de bingo sube cada 4s hasta 100% y vuelve a 60%
  const bingoPct = wrap.querySelector('[data-eco-bingo]');
  const bingoFill = wrap.querySelector('.prodv6-closing-live-bingo-fill');
  if (bingoPct && bingoFill) {
    let pct = 74;
    setInterval(() => {
      pct = pct >= 100 ? 60 : pct + 6;
      bingoPct.textContent = pct + '%';
      bingoFill.style.setProperty('--w', pct + '%');
    }, 4000);
  }

  // 3. Gestión: los 4 sectores se marcan uno por uno, después reset
  const sectors = wrap.querySelectorAll('[data-eco-sector]');
  if (sectors.length) {
    let step = 0;
    const tick = () => {
      sectors.forEach(s => s.classList.remove('is-done'));
      for (let i = 0; i <= step; i++) {
        if (sectors[i]) sectors[i].classList.add('is-done');
      }
      step = (step + 1) % (sectors.length + 2);
    };
    setInterval(tick, 1500);
  }

  // 4. Talleres: contador de cupos sube de 18 → 20 → reset a 14
  const cuposEl = wrap.querySelector('[data-eco-cupos]');
  if (cuposEl) {
    let cupos = 18;
    setInterval(() => {
      cupos = cupos >= 20 ? 14 : cupos + 1;
      cuposEl.textContent = `${cupos} / 20`;
    }, 2200);
  }
})();
```

### 4.5 · Eliminar la órbita decorativa

Confirma que el bloque `<span class="prodv6-closing-orbit">` ya no esté en el HTML. Marca como huérfanas:

- `.prodv6-closing-orbit`
- `.prodv6-orbit-dot`
- `@keyframes prodv6Orbit`

---

## SECCIÓN 5 · Criterios de aceptación

Verifica al terminar:

- [ ] Trust-strip title aparece como una pill con borde sutil, dot animado y texto en uppercase morado tenue
- [ ] El carrusel de logos del trust-strip **no fue modificado**
- [ ] Comunidad: carrusel deslizante con 3 cards visibles + destacada al centro + máscara en los bordes
- [ ] Click en card lateral del carrusel: la mueve al centro Y abre el panel "Ver más" automáticamente
- [ ] Click manual detiene auto-rotación; al salir del viewport y volver, reanuda desde la card actual
- [ ] Dots `.moments-dots` eliminados del HTML
- [ ] Productos: ya **no auto-rotan** los tabs
- [ ] Cada panel de Productos tiene solo **2 mockups** (no 3)
- [ ] Ningún panel usa `--reverse`: texto siempre a la izquierda, mockups a la derecha
- [ ] Outcome chip aparece **arriba** de los bullets en los 4 paneles
- [ ] Mockups con rotaciones suaves (máx 1°)
- [ ] Indicador del tab activo: 3px alto + box-shadow morado sutil
- [ ] Mini-strip "Otros módulos" aparece debajo del CTA en cada panel, con los 3 módulos no activos
- [ ] Ícono CPA: hucha con moneda (no figuras humanas)
- [ ] Ícono Gestión: clipboard con checklist (no bar chart)
- [ ] Mockup 1 Comedor: dashboard con KPIs subiendo + feed conciliando + footer intercambiable entre "tickets hoy" y "demanda semanal" cada 5s/3s
- [ ] Mockup 2 Comedor: phone con lista de validaciones (Sofía/Diego/Camila OK + Juan sin saldo) + push al apoderado
- [ ] Mockup 1 CPA: flujo de aprobación 3 pasos con timestamps que aparecen secuencialmente
- [ ] Mockup 2 CPA: bingo con barra de progreso subiendo + feed de pagos entrando
- [ ] Mockup 1 Gestión: panel de aseo con sectores que se marcan automáticamente
- [ ] Mockup 2 Gestión: reclamo con 3 estados (Pendiente → En revisión → Resuelto) cíclicos
- [ ] Mockup 1 Talleres: inscripción con cupos que suben hasta 20/20 y muestran "Cupo completo"
- [ ] Mockup 2 Talleres: planilla del partido con eventos que entran y marcador que se actualiza
- [ ] Ecosistema: nuevo título "La operación completa en tiempo real"
- [ ] Ecosistema: body comprimido a 1 línea
- [ ] Ecosistema: las 4 celdas son live tiles con micro-animaciones (contador / barra / checklist / cupos)
- [ ] Ecosistema: las celdas son `<a>` que linkean a la página interna del módulo
- [ ] Ecosistema: hover en una celda atenúa las otras 3 y muestra "Ver módulo →"
- [ ] Ecosistema: líneas SVG conectoras entre las 4 celdas con dash animado (en lugar de la órbita)
- [ ] Ecosistema: punto orbital eliminado
- [ ] Todo el copy respeta el vocabulario aprobado (sin "bloqueo", "biométrico", "morosidad", etc.)
- [ ] Mobile responsive funcional en ≤ 480px

---

## Notas finales

- Si hay ambigüedades, deja un comentario `<!-- TODO: confirmar con Agustín -->` y sigue adelante.
- Si algún cambio rompe algo no contemplado, avisa en el resumen final en vez de inventar una solución alternativa.
- Las animaciones de los mockups deben **arrancar solo cuando el panel del producto está activo (clase `.is-active`)** Y la sección está en viewport. No malgastes CPU animando mockups invisibles.
- Al terminar, entrega un **resumen ejecutivo de 12 líneas** con: archivos tocados, problemas resueltos, animaciones nuevas implementadas, riesgos pendientes, TODOs que dejaste.
