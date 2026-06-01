# Ajustes al HOME de tapin.cl — Segunda pasada post refactor Diego

## Contexto

Soy Agustín, diseñador de Tap In. Ya ejecutaste el primer refactor del HOME basado en la reunión con Diego del 19/05/2026 (instrucciones del prompt anterior `PROMPT_HOME_tapin.md`). Ahora vengo con una **segunda pasada de ajustes** después de revisar el resultado en localhost.

Los cambios de este prompt son **correcciones quirúrgicas** sobre lo ya entregado, no un refactor desde cero. No vuelvas a tocar las estructuras nuevas que armaste (tabs de productos, sección Ecosistema, carrusel trust-strip post-hero). Solo aplica los ajustes específicos que enumero abajo.

---

## Archivos involucrados

- `index.html` (mayoría de los cambios)
- `styles.css` (ajustes CSS de navbar, hero, ecosistema, comunidad)
- `prodv6.css` (ajustes de la sección productos)
- `main.js` (lógica de auto-rotación del ecosistema con auto-expand del panel extra)

---

## Reglas generales

1. **No rompas lo que ya funciona.** Si vas a tocar una clase que se comparte entre varios componentes, verifica primero el impacto.
2. **Cuando elimines código que ya no se usa**, márcalo con comentario `/* HUÉRFANO 2DA PASADA — revisar si eliminar */`. No borres todavía.
3. **Actualiza las query strings** de los CSS a `?v=20260520b` para forzar refresh de caché.
4. **Mobile responsive siempre.** Verifica que cada cambio funcione bien en ≤ 480px.
5. **Cada cambio mayor** debe llevar un comentario HTML breve explicando qué hace.

---

## SECCIÓN 1 · Navbar (jerarquía visual)

**Problema actual:** la navbar tiene 5 elementos horizontales en desktop compitiendo entre sí: `[Soluciones ▾] [Comunidad] | [Empresa] [Portal Administrativo] [Ingresa como Apoderado] [Agenda una demo gratis]`. Sin jerarquía visual.

### 1.1 · Reagrupar en dos zonas con separador

La navbar queda con **dos zonas visualmente diferenciadas**:

**Zona izquierda (navegación pública):**
- Logo
- Soluciones (con dropdown)
- Comunidad
- Empresa

**Zona derecha (acciones de usuario), agrupadas con un separador sutil:**
- Botón ghost: **Portal Admin** (acortado, no "Portal Administrativo")
- Botón ghost: **Ingresa como Apoderado**
- CTA principal sólido: **Agenda una demo gratis**

Entre los dos botones ghost y el CTA principal, añade un **separador vertical sutil** (`width: 1px; height: 16px; background: rgba(155,142,240,.25);` o similar). Esto refuerza la idea de "esta zona es para entrar al producto si ya eres cliente; el botón sólido es para los que aún no lo son".

### 1.2 · Estilo de los botones ghost

Los dos botones ghost deben tener **menor peso visual** que el CTA principal:

- Sin fondo (transparente).
- Color de texto: `rgba(45, 37, 96, 0.75)` (morado oscuro tenue).
- Hover: `color: var(--c-main)` (morado pleno) + un sutil `background: rgba(155,142,240,0.08)`.
- Padding más compacto que el CTA: `padding: 8px 14px`.
- Font size: 13.5px (vs el 14px del CTA).
- Font weight: 500 (vs 600 del CTA).
- Border radius coherente con el CTA pero sin sombra.

### 1.3 · Comportamiento responsive intermedio (1024-1280px)

En desktops más estrechos (laptops 13", monitores 1280px), los botones ghost ocupan demasiado horizontal y compiten con el CTA. Para esos breakpoints:

- **Colapsa los dos botones ghost a íconos circulares** con tooltip:
  - "Portal Admin" → ícono de candado/llave (SVG, 16×16).
  - "Ingresa como Apoderado" → ícono de usuario (SVG, 16×16).
- Cada ícono dentro de un círculo de 36×36px con fondo `rgba(155,142,240,0.08)` y borde sutil.
- Hover: tooltip nativo (`title=""`) o un pequeño label flotante.
- El CTA principal mantiene texto completo.
- Mantén el separador entre los íconos colapsados y el CTA.

Breakpoint sugerido: aplicar el colapso entre `1024px` y `1279px`. Arriba de `1280px` vuelve el texto completo. Abajo de `1024px` ya entra el menú hamburguesa (mobile).

### 1.4 · Mobile (hamburguesa)

Tal como está hoy: los 2 botones ghost van dentro del menú hamburguesa, después del CTA principal, con un divider visual. No cambies esto.

### 1.5 · Aplica los cambios de navbar a TODAS las páginas

Los mismos ajustes (1.1-1.4) deben aplicarse en: `index.html`, `comedor-escolar.html`, `centro-de-padres.html`, `gestion-de-proveedores.html`, `ligas-y-talleres.html`, `empresa.html`.

---

## SECCIÓN 2 · Hero — Mockup CPA (volver a proporción 9:16)

**Problema actual:** el mockup BL del hero (Centro de Padres) se infló verticalmente al meterle el feed de pagos. Tenía dimensiones de "celular" (200×356px, ratio 9:16) y ahora se ve estirado.

### 2.1 · Mantener dimensiones originales

Confirma que en CSS los selectores `.hero-mock--bl .mock-phone-body` y `.hero-mock--bl .mock-phone` mantienen `min-height: 356px` y `width: 200px` (proporción 9:16 iPhone). **No los modifiques.**

### 2.2 · Reducir contenido del feed a 2 items

Hoy el feed tiene 4 items (`Familia García / Pérez / Soto / López`). Es demasiado para los 356px disponibles.

**Deja solo 2 items:**

```html
<div class="mock-cpa-feed-item mock-cpa-feed-item--new">
  <div class="mock-cpa-feed-avatar">G</div>
  <div class="mock-cpa-feed-meta">
    <strong>Familia García</strong>
    <span>Bingo solidario</span>
  </div>
  <span class="mock-cpa-feed-amt">$15.000</span>
  <span class="mock-cpa-feed-time">hace 2s</span>
</div>
<div class="mock-cpa-feed-item">
  <div class="mock-cpa-feed-avatar">P</div>
  <div class="mock-cpa-feed-meta">
    <strong>Familia Pérez</strong>
    <span>Bingo solidario</span>
  </div>
  <span class="mock-cpa-feed-amt">$12.000</span>
  <span class="mock-cpa-feed-time">hace 18s</span>
</div>
```

**Elimina** los items Soto y López del HTML.

### 2.3 · Eliminar el strip "5 familias con pago pendiente"

Elimina del HTML el bloque:

```html
<div class="mock-cpa-feed-pending" aria-hidden="true">
  <span class="mock-cpa-feed-pending-dot"></span>
  5 familias con pago pendiente
</div>
```

Y marca como huérfanas las clases CSS asociadas: `.mock-cpa-feed-pending`, `.mock-cpa-feed-pending-dot`, `@keyframes cpaPendingPulse`.

### 2.4 · Reducir padding del hero card del bingo

El bloque `.mock-cpa-hero` (la card morada con "Bingo fin de año · colecta · $1.840.000 · 42 de 56 familias · barra") ocupa demasiado vertical para el espacio reducido. Reduce su padding interno (probablemente esté en `.mock-cpa-hero`) en aproximadamente un 25%. Si tiene `padding: 12px` actualmente, déjalo en `9px`. Mismo proporcional para márgenes verticales y el `gap` interno.

### 2.5 · Ajustar la animación JS del feed

Hoy en `main.js` el feed rota inyectando un nuevo item arriba cada ~4 seg y empujando hacia abajo. **Con solo 2 items en pantalla**, la animación se simplifica:

- Cada ~4 seg, el item con `--new` pierde esa clase y se desplaza visualmente al lugar del segundo item.
- El segundo item desaparece con fade.
- Aparece un nuevo item arriba con `--new`.
- Los nombres y montos pueden rotar de un pool fijo de ~6 familias para no repetirse inmediatamente. Sugerencia de pool: `García $15.000 / Pérez $12.000 / Soto $20.000 / López $10.000 / Rojas $18.000 / Muñoz $14.500`.

Mantén la rotación visualmente suave (transición ~350ms, no abrupta).

---

## SECCIÓN 3 · Hero — Pill "+15.000 familias"

**Problema actual:** la pill `.hero-light-trust` con el texto "Más de 15.000 familias ya lo usan a diario" toma el ancho completo del contenedor del hero, se ve exageradamente ancha.

### 3.1 · Eliminar definición CSS conflictiva

En `styles.css` hay **dos definiciones** de `.hero-light-trust`:

- Línea ~10831 (antigua, correcta: `display: inline-flex`).
- Línea ~12053 (nueva, mala: `display: flex` sin restricción de ancho).

**Elimina la segunda definición** (la de la línea ~12053) por completo. Esa es la que está rompiendo el ancho.

### 3.2 · Verificar la primera definición

Después de eliminar la duplicada, la definición sobreviviente (la antigua de la línea ~10831) ya tiene `display: inline-flex`, lo que hace que la pill solo ocupe el ancho de su contenido. Verifica que tenga también:

```css
.hero-light-trust {
  display: inline-flex;
  align-items: center;
  width: max-content;
  margin: 0 auto 26px;
  /* resto de propiedades como están */
}
```

Si falta `width: max-content` o el `margin: 0 auto` (para centrar horizontalmente), agrégalos.

### 3.3 · Mantener el punto morado animado

El `.hl-trust-dot` con su animación `hlTrustPulse` se mantiene. No tocar.

---

## SECCIÓN 4 · Sección Productos — animación y dimensiones

**Problema actual:** los paneles de cada producto tienen `min-height: clamp(520px, 70vh, 680px)`, lo cual sumado a tabs + section header no entra en viewport de 1080p. Además la animación de cambio entre paneles es de solo 0.25s y solo de entrada (no hay salida), se siente brusca.

### 4.1 · Reducir el alto del panel

En `prodv6.css`, busca:

```css
.section-productos.prodv7 .prodv6-card {
  min-height: clamp(520px, 70vh, 680px);
  ...
}
```

Cámbialo por:

```css
.section-productos.prodv7 .prodv6-card {
  min-height: clamp(440px, 56vh, 560px);
  ...
}
```

### 4.2 · Reducir padding interno y tamaños tipográficos del panel

Para que el contenido respire en menos altura, ajusta dentro de `.prodv6-card-inner` y sus hijos:

- Padding general del card: reducir ~20% (si era 48px, dejarlo en 36-40px).
- Title `.prodv6-card-name`: bajar el `font-size` un escalón (si era 30px, dejarlo en 26px).
- Bullets `.prodv7-card-bullets li`: line-height de 1.5 → 1.45.
- Outcome chip `.prodv6-card-outcome`: padding reducido proporcionalmente.

**No cambies los mockups internos.** Solo el chrome textual alrededor.

### 4.3 · Mejorar la animación de cambio entre paneles

Reemplaza esto:

```css
.section-productos.prodv7 .prodv6-card.is-active {
  display: flex;
  animation: prodv7PanelIn .25s cubic-bezier(.22,1,.36,1) both;
}
@keyframes prodv7PanelIn {
  from { opacity: 0; transform: translateX(-16px); }
  to   { opacity: 1; transform: translateX(0); }
}
```

Por una transición de **crossfade real** con curva más suave:

```css
.section-productos.prodv7 .prodv6-card {
  display: flex;
  opacity: 0;
  visibility: hidden;
  transform: translateX(8px);
  transition: opacity .35s cubic-bezier(.4,0,.2,1),
              transform .35s cubic-bezier(.4,0,.2,1),
              visibility 0s linear .35s;
  position: absolute;
  inset: 0;
  pointer-events: none;
}
.section-productos.prodv7 .prodv6-card.is-active {
  opacity: 1;
  visibility: visible;
  transform: translateX(0);
  transition: opacity .35s cubic-bezier(.4,0,.2,1),
              transform .35s cubic-bezier(.4,0,.2,1),
              visibility 0s linear 0s;
  position: relative;
  pointer-events: auto;
}
```

Nota crítica: el `.prodv7-stack` necesita `position: relative` y un `min-height` igual al alto máximo de los paneles para que los paneles absolutamente posicionados no colapsen el contenedor. Si ya tiene esto, déjalo. Si no, agrégalo.

### 4.4 · Cambiar el H2 de la sección Productos

El H2 actual dice:

```html
<h2 class="section-title">Cada módulo funciona solo<br /><span class="hl">Juntos arman tu colegio</span></h2>
```

Cámbialo por:

```html
<h2 class="section-title"><span class="hl">Elige qué resolver primero</span></h2>
```

Razón: el subhead del hero ya dice "Un sistema · Cuatro módulos · Tu colegio entero", que comunica la misma idea. Aquí el H2 debe activar al visitante a explorar.

Si visualmente queda muy escueto un h2 de una sola línea, ajusta el font-size para que tenga peso visual sin requerir segunda línea.

### 4.5 · Modificar el outcome del panel del Comedor Escolar

El chip de outcome actual dice:

```html
<div class="prodv6-card-outcome">
  <strong>$1.2M</strong>
  <span>procesados al día · cero efectivo · cero deuda al cierre</span>
</div>
```

Cámbialo por:

```html
<div class="prodv6-card-outcome">
  <strong>100%</strong>
  <span>conciliación automática · cero efectivo · cero deuda al cierre</span>
</div>
```

(El `$1.2M` sin contexto era ambiguo; mejor una métrica verificable como "100% conciliación automática" que ya es la promesa principal del producto).

---

## SECCIÓN 5 · Sección Ecosistema — refactor mayor

**Problema actual:** la sección Ecosistema es una fila de 4 cards verticales (aspect ratio 4/5, más altas que anchas), con imágenes inexistentes que muestran un fallback morado. Y el título personifica demasiado con "Sofía Martínez". Además, la auto-rotación solo cambia el highlight visual, no muestra automáticamente más información.

### 5.1 · Cambiar el título de la sección

En `index.html`, busca el header de `.section-ecosistema`:

```html
<div class="section-header centered">
  <span class="section-kicker"><span class="kicker-dot"></span> Un día con Tap In</span>
  <h2 class="section-title">Sofía Martínez<br /><span class="hl">y un colegio que funciona solo</span></h2>
</div>
```

Reemplázalo por:

```html
<div class="section-header centered">
  <span class="section-kicker"><span class="kicker-dot"></span> Un día con Tap In</span>
  <h2 class="section-title">Tu colegio en <span class="hl">cuatro momentos</span></h2>
</div>
```

### 5.2 · Cambiar el layout a grid 2×2 con cards apaisadas

En `styles.css`, busca:

```css
.ecosistema-flow {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  ...
}
```

Cámbialo por:

```css
.ecosistema-flow {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  grid-template-rows: repeat(2, auto);
  gap: 24px;
  max-width: 1100px;
  margin: 0 auto 40px;
  padding: 0 24px;
}
```

Y el aspect-ratio de la foto:

```css
.eco-moment-photo {
  position: relative;
  aspect-ratio: 16 / 9;  /* antes 4/5: cards apaisadas */
  overflow: hidden;
  background: linear-gradient(135deg, rgba(155,142,240,.22), rgba(74,60,174,.32));
}
```

### 5.3 · Reemplazar las imágenes inexistentes por placeholders reales

Las 4 imágenes referenciadas (`img/sofia-comedor.webp`, `img/sofia-bingo-mama.webp`, `img/sofia-taller-tenis.webp`, `img/sofia-aseo-sala.webp`) no existen físicamente. Reemplaza los `src` por URLs de Unsplash que muestren situaciones similares como placeholder visual (cuando lleguen las imágenes de Firefly, solo cambias el `src`):

| Card | Reemplazar `src` por |
|---|---|
| Momento 1 · Comedor | `https://images.unsplash.com/photo-1559561853-08451507cbe7?auto=format&fit=crop&w=800&q=60` (cafetería/comedor moderno) |
| Momento 2 · CPA (mamá con celular) | `https://images.unsplash.com/photo-1573497019418-b400bb3ab074?auto=format&fit=crop&w=800&q=60` (mujer mirando teléfono) |
| Momento 3 · Talleres (taller deportivo) | `https://images.unsplash.com/photo-1622279457486-62dcc4a431d6?auto=format&fit=crop&w=800&q=60` (niños jugando tenis o deporte) |
| Momento 4 · Gestión (director en oficina) | `https://images.unsplash.com/photo-1551836022-d5d88e9218df?auto=format&fit=crop&w=800&q=60` (persona viendo dashboard en pantalla) |

**Importante:** estos `src` son temporales. Cuando Agustín genere las imágenes definitivas con Firefly, las nombrará como las originales (`img/sofia-comedor.webp`, etc.). Deja un comentario HTML claro:

```html
<!-- PLACEHOLDER Unsplash · reemplazar por img/sofia-comedor.webp cuando Firefly entregue -->
<img src="https://images.unsplash.com/..." alt="..." loading="lazy" decoding="async" />
```

También elimina la regla CSS:

```css
.eco-moment-photo img[src=""], .eco-moment-photo img:not([src]) { display: none; }
```

Ya no es necesaria porque los `src` van a tener valor siempre.

### 5.4 · Auto-rotación con auto-despliegue del panel "Ver más"

**Comportamiento nuevo (lo más importante de esta sección):**

Hoy la auto-rotación solo cambia el highlight de la card activa cada 4 seg, pero el panel `.eco-moment-extra` (el que se abre con "Ver más") sigue requiriendo click manual para abrirse.

**Cambio requerido:** cuando una card pasa a ser la activa por auto-rotación, su panel `.eco-moment-extra` debe **abrirse automáticamente**. Cuando deja de ser la activa, debe **cerrarse automáticamente**.

Implementación:

1. **En el CSS** (`styles.css`), agrega una regla nueva que abre el extra cuando la card está activa:

```css
.eco-moment.is-active .eco-moment-extra {
  opacity: 1;
  max-height: 200px;  /* o el valor que corresponda al contenido */
  pointer-events: auto;
  transition: opacity .35s ease, max-height .45s cubic-bezier(.4,0,.2,1);
}
.eco-moment:not(.is-active) .eco-moment-extra {
  opacity: 0;
  max-height: 0;
  pointer-events: none;
  overflow: hidden;
  transition: opacity .25s ease, max-height .35s cubic-bezier(.4,0,.2,1);
}
```

2. **En el JS** (`main.js`), la lógica actual de auto-rotación cada 4 seg que cambia la clase `.is-active` entre las 4 cards **ya hace el trabajo** — el CSS de arriba se encarga del despliegue automático.

3. **Click manual sobre una card** (no sobre el botón "Ver más", sino sobre la card entera o el botón "Ver más"):
   - Detiene la auto-rotación para esta sesión.
   - Activa esa card (le pone `.is-active`, le saca a las otras 3).
   - El panel extra se abre solo gracias a la regla CSS de arriba.

4. **El botón "Ver más"** dentro de cada card hoy hace toggle del estado `.is-expanded`. Cámbialo: el botón ya no maneja un estado propio independiente. **Al clickearlo, hace lo mismo que clickear toda la card**: activa esa card como la `is-active` y detiene la auto-rotación. Si la card ya estaba activa y el usuario clickea "Ver más" otra vez, no pasa nada (queda activa).

5. **Cambiar el texto del botón** según contexto:
   - Cuando la card no está activa: el botón muestra `Ver más` con el ícono `+`.
   - Cuando la card está activa: el botón muestra `Activo` con un ícono diferente (ej: ✓ o un punto pleno). Como el panel ya se abrió solo, no necesita decir "Cerrar".

Implementa este cambio de texto en JS escuchando el cambio de `.is-active`.

### 5.5 · Mejorar la transición visual entre cards activas

El `transition` actual de `.eco-moment` es de 0.45s. Súbelo a 0.6s para que el cambio entre activo/inactivo sea más fluido:

```css
.eco-moment {
  ...
  transition:
    opacity .6s cubic-bezier(.4,0,.2,1),
    transform .6s cubic-bezier(.4,0,.2,1),
    box-shadow .6s ease,
    border-color .6s ease;
}
```

Y aumenta el zoom de la foto activa de `scale(1.04)` a `scale(1.06)` para que el efecto se note más sin ser exagerado:

```css
.eco-moment.is-active .eco-moment-photo img { transform: scale(1.06); }
```

### 5.6 · Intervalo de auto-rotación

Hoy es 4 segundos. **Sube a 5 segundos** para dar tiempo a leer el panel extra que ahora se abre automáticamente. Modifica el `setInterval` correspondiente en `main.js`.

---

## SECCIÓN 6 · Sección Comunidad — revivir los Moments

**Problema actual:** la sección `.section-social` quedó prácticamente vacía después del refactor (carrusel migrado al strip post-hero, testimonios ocultos, moments en `display: none`). Solo tiene un h2 y el background animado.

**Solución:** revivir los 3 Moments que ya existen en el HTML (líneas ~711+ del `index.html`, dentro del bloque con `display:none;`), pero **con contenido diferente al de Ecosistema** para que no haya redundancia.

### 6.1 · Reparto conceptual claro

Para evitar que Ecosistema y Comunidad cuenten lo mismo:

- **Ecosistema** (antes en el flujo): muestra **el producto en acción** — un día genérico atravesando los 4 módulos. Es abstracto, conceptual.
- **Comunidad** (después en el flujo): muestra **gente real usando el producto** — voces humanas concretas, testimoniales en formato narrativo con foto + caption.

### 6.2 · Reactivar el bloque `.moments`

En `index.html`, busca el bloque que dice:

```html
<!-- Moments ANTIGUOS movidos a section-ecosistema (Diego 19/05/2026).
     Se mantiene este bloque vacío pero comentado por si se reactiva. -->
<div class="moments moments--legacy-hidden" role="list" aria-label="Un día real con Tap In" style="display:none;">
```

**Acciones:**

1. Elimina `style="display:none;"`.
2. Elimina la clase `moments--legacy-hidden`.
3. Cambia el comentario por:

```html
<!-- Moments REACTIVADOS (2da pasada Agustín): voces humanas reales de quienes usan Tap In.
     Complementa a section-ecosistema sin repetir su narrativa: aquí gente real, allá producto en acción. -->
```

4. El contenido de los 3 articles `.moment` existentes (Director / Camila / Sofía) se mantiene como está. **No los modifiques.**

### 6.3 · Ajustar el contexto en el header de la sección Comunidad

El h2 actual de la sección es:

```html
<h2 class="section-title"><span class="hl">Una forma distinta de operar</span></h2>
<p class="section-body" style="max-width:600px;margin:0 auto;">
  Te lo cuentan los directores, las presidentas de CPA, los operadores
  del casino y los apoderados que ya están adentro
</p>
```

Está bien orientado a "voces reales", pero el copy puede mejorar para distinguirlo claramente de Ecosistema. Cámbialo por:

```html
<h2 class="section-title">Lo dicen <span class="hl">quienes ya usan Tap In</span></h2>
<p class="section-body" style="max-width:560px;margin:0 auto;">
  Directores, encargados de comedor y apoderados que viven el día a día con la plataforma.
</p>
```

### 6.4 · Mantener los testimonios ocultos

El bloque `.testi-carousel--hidden` con los 6 testimonios sigue oculto. **No lo toques.** Cuando Diego confirme los testimonios reales firmados, se reactiva en una próxima pasada quitando la clase `--hidden`.

### 6.5 · Limpiar comentarios obsoletos en la sección

Hoy hay comentarios dentro de `.section-social` que dicen cosas como:

```html
<!-- Partners marquee removido (Diego 19/05/2026): el carrusel se reubicó
     justo debajo del hero como section-trust-strip. -->
```

Estos pueden quedarse como referencia histórica, no es prioritario eliminarlos en esta pasada.

---

## SECCIÓN 7 · Cambios derivados en `main.js`

1. **Sección 2.5 (feed CPA del hero):** ajusta el JS de rotación del feed para trabajar con 2 items en lugar de 4. Usa el pool de 6 familias mencionado en 2.5.

2. **Sección 4.3 (productos):** verifica que la lógica de cambio de tab no haga `display: none/flex` manualmente. Con el nuevo CSS basado en `opacity` + `position`, el JS solo debe alternar la clase `.is-active` entre los `.prodv6-card`. La transición se encarga el CSS.

3. **Sección 5.4 (ecosistema auto-expand):**
   - El intervalo de auto-rotación sube de 4s a 5s.
   - Al rotar, el JS solo cambia `.is-active` entre los `.eco-moment`. El CSS se encarga de abrir/cerrar el panel extra automáticamente.
   - Click en cualquier card o en su botón "Ver más" → detiene `setInterval` y aplica `.is-active` a la card clickeada.
   - El texto del botón "Ver más" cambia dinámicamente: si la card es activa, dice "Activo"; si no, dice "Ver más".

4. **Actualiza la query string** de los CSS en `<head>` a `?v=20260520b`.

---

## SECCIÓN 8 · Criterios de aceptación

Antes de terminar, verifica:

- [ ] Navbar tiene 2 zonas claras: izquierda (Soluciones / Comunidad / Empresa) + derecha con separador (Portal Admin ghost + Apoderado ghost + CTA sólido).
- [ ] En desktops 1024-1279px, los 2 botones ghost de la navbar se ven como íconos circulares.
- [ ] La navbar respeta esta jerarquía en TODAS las páginas (`index.html`, las 4 páginas internas, `empresa.html`).
- [ ] El mockup BL del hero (Centro de Padres) recuperó su proporción de celular (200×356px).
- [ ] El feed CPA del hero muestra solo 2 items y NO muestra el strip "5 familias con pago pendiente".
- [ ] La animación de rotación del feed CPA opera con 2 items y un pool de 6 familias.
- [ ] La pill "+15.000 familias" en el hero ya no es ancha — toma solo el ancho de su contenido y está centrada.
- [ ] La definición CSS duplicada de `.hero-light-trust` fue eliminada.
- [ ] Los paneles de Productos ya entran en una pantalla de 1080p (con tabs visibles arriba).
- [ ] La transición entre paneles de Producto es un crossfade suave de ~350ms (no abrupta).
- [ ] El H2 de Productos dice `Elige qué resolver primero`.
- [ ] El outcome del panel Comedor dice `100% conciliación automática · cero efectivo · cero deuda al cierre`.
- [ ] El H2 de Ecosistema dice `Tu colegio en cuatro momentos`.
- [ ] La sección Ecosistema es un grid 2×2 con cards apaisadas (16:9).
- [ ] Las 4 imágenes del Ecosistema muestran placeholders reales de Unsplash (no fondo morado vacío).
- [ ] Al auto-rotar las cards del Ecosistema, el panel "Ver más" se abre automáticamente en la activa y se cierra en las inactivas.
- [ ] El intervalo de auto-rotación del Ecosistema es de 5s (no 4s).
- [ ] Click manual en una card del Ecosistema detiene la auto-rotación y la activa.
- [ ] La sección Comunidad ya no está vacía: muestra los 3 Moments (Director / Camila / Sofía) reactivados.
- [ ] El H2 de Comunidad dice `Lo dicen quienes ya usan Tap In`.
- [ ] Los 6 testimonios siguen ocultos (clase `--hidden` intacta).
- [ ] Todo responde bien en mobile (≤ 480px).

---

## Notas finales

- Si hay ambigüedades específicas en algún punto, deja un comentario `<!-- TODO: confirmar con Agustín -->` y sigue adelante.
- Si en algún punto encuentras que el cambio rompe algo no contemplado, **avisa en el resumen final** en vez de inventar una solución alternativa.
- Al terminar, entrega un **resumen ejecutivo de 10 líneas** con: archivos tocados, problemas resueltos, riesgos pendientes, y cualquier TODO que dejaste en el código.
