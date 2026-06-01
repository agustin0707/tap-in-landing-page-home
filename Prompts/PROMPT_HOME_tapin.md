# Refactor de tapin.cl — Home (`index.html`) + cambios globales

## Contexto

Soy Agustín, el diseñador de Tap In. Ayer revisé la landing con Diego (founder) y salió un set de cambios estructurales para el home (`index.html`) y para las páginas internas de producto.

Este prompt cubre **el HOME y los cambios globales** que afectan a todas las páginas. La página del Comedor Escolar tiene su propio prompt aparte. No la toques en esta tanda salvo por el navbar y los cambios de nombre globales descritos abajo.

---

## Archivos involucrados

- `index.html` (cambios mayores)
- `comedor-escolar.html` (solo navbar y nombres globales)
- `centro-de-padres.html` (solo navbar, nombres globales, y eliminar bloque `pp-final`)
- `gestion-de-proveedores.html` (solo navbar, nombres globales, y eliminar bloque `pp-final`)
- `ligas-y-talleres.html` (solo navbar, nombres globales, y eliminar bloque `pp-final`)
- `empresa.html` (solo navbar)
- `styles.css`, `prodv6.css`, `product-page.css` (los ajustes CSS que se deriven)
- `main.js` (limpieza de listeners que ya no aplican + nueva lógica de auto-rotación)

---

## Reglas generales antes de empezar

1. **No rompas funcionalidades existentes.** Animaciones de scroll, dropdown del navbar, formularios — todo debe seguir funcionando.
2. **Vanilla HTML/CSS/JS, sin frameworks.** Es la stack del proyecto.
3. **Mobile responsive.** Cada cambio debe verse bien en mobile (≤ 480px) y desktop. Si introduces un layout nuevo, incluye las media queries correspondientes.
4. **Mantén el sistema de diseño existente:** paleta morada (`#9B8EF0`, `#6B5CE7`, `#4A3CAE`), Poppins, sombras y radios actuales, clases con prefijos consistentes (`hero-`, `prodv6-`, `pp-`, etc.).
5. **Si encuentras CSS huérfano** (clases que ya no se usan después de los cambios), márcalo con un comentario `/* HUÉRFANO POST-REFACTOR — revisar si eliminar */` pero no lo borres todavía. Se limpia en una segunda pasada.
6. **En cada cambio importante**, deja un comentario HTML breve explicando qué hace, para que pueda leer el código después y entenderlo.
7. **Actualiza las query strings** de los CSS en el `<head>` a `?v=20260520a` para forzar refresh de caché.
8. **No toques los assets** (`img/`, fuentes, etc.) salvo que el cambio lo requiera explícitamente.

---

## SECCIÓN 1 · Cambios globales (afectan TODAS las páginas)

### 1.1 · Navbar — renombrar entradas del dropdown "Soluciones"

En el dropdown de Soluciones, presente en `index.html`, `comedor-escolar.html`, `centro-de-padres.html`, `gestion-de-proveedores.html`, `ligas-y-talleres.html`, `empresa.html`:

| Texto actual | Texto nuevo |
|---|---|
| `Casino` | `Comedor Escolar` |
| `Centro de Padres` | (sin cambios) |
| `Gestión` | `Gestión de Proveedores` |
| `Ligas / Talleres` | `Talleres y Ligas` |

Los `href` de cada item se mantienen igual (`comedor-escolar.html`, `centro-de-padres.html`, etc.). Solo cambia el texto visible.

### 1.2 · Navbar — agregar dos botones nuevos a la derecha del CTA actual

Hoy a la derecha del navbar hay un solo botón:

```html
<a href="#contacto" class="btn-nav"><span>Agenda una demo gratis</span></a>
```

Mantenlo. Agrega **dos botones más a su derecha**, en este orden:

1. **Portal Administrativo** → `https://colegios.tapin.cl/admin/login` (abre en pestaña nueva: `target="_blank" rel="noopener"`)
2. **Ingresa como Apoderado** → `https://colegios.tapin.cl/` (también `target="_blank" rel="noopener"`)

**Estilo de los dos botones nuevos:**

- Más sutiles que el CTA principal "Agenda una demo gratis" — son entradas funcionales para usuarios que ya son clientes, no son la acción principal.
- Algo tipo botones ghost / outline morado tenue, sin fondo sólido.
- Texto más pequeño que el CTA principal.
- Padding más compacto.

Aplica esto a todas las páginas que tienen navbar. Asegúrate de que el orden visual final sea:

```
[Soluciones ▾]  [Comunidad]  |  [Empresa]  ...  [Portal Administrativo]  [Ingresa como Apoderado]  [Agenda una demo gratis →]
```

**Mobile:** los dos botones nuevos van DENTRO del menú hamburguesa, debajo del CTA "Agenda una demo gratis", separados por un pequeño divider visual. No los pongas como botones flotantes en mobile — sobrecargan la vista.

### 1.3 · Eliminar el bloque `pp-final` SOLO en las páginas internas de producto

Hoy en las páginas de producto (`comedor-escolar.html`, `centro-de-padres.html`, `gestion-de-proveedores.html`, `ligas-y-talleres.html`) hay un `<section class="pp-section">` cerca del final que contiene un `<div class="pp-final">` con un título grande tipo "¿Lista para ver X sin Y?" y un botón "Agendar demo gratis" que ancla al formulario.

**Elimínalo en las 4 páginas internas.** El formulario está justo abajo, no necesita ese duplicado.

**No toques el equivalente en `index.html`** — en el home se mantiene.

---

## SECCIÓN 2 · Cambios en `index.html`

### 2.1 · Hero — subhead a slogan

Hoy el subhead del hero es:

```html
<p class="hero-light-sub" data-anim="hl-sub">
  Toda la operación escolar en una sola plataforma<br />
  Cada módulo funciona solo · juntos arman tu ecosistema
</p>
```

Reemplázalo por:

```
Un sistema · Cuatro módulos · Tu colegio entero
```

Detalles:

- Usa el carácter Unicode **interpunct** (`·`, U+00B7), con un espacio a cada lado.
- Una sola línea, sin `<br>`.
- Sin punto final.
- Tamaño y peso similar al actual (no agrandes, no apliques negritas extra).
- Mantén el `data-anim="hl-sub"` para que la animación de entrada siga funcionando.

### 2.2 · Hero — actualizar el trust signal bajo el CTA

Hoy dice:

```html
<p class="hero-light-trust" data-anim="hl-trust">
  <span class="hl-trust-dot" aria-hidden="true"></span>
  Más de 1.500 apoderados ya lo usan a diario
</p>
```

Reemplaza el texto por:

```
Más de 15.000 familias ya lo usan a diario
```

### 2.3 · Hero — eliminar las 4 pills de módulos

Hoy debajo del trust signal hay un bloque con 4 pills (Casino, Centro de Padres, Gestión, Ligas/Talleres):

```html
<div class="hero-light-modules" data-anim="hl-pills">
  ...
</div>
```

**Elimina el bloque completo del hero.** Las 4 pills reaparecen al final de la sección Sofía Martínez (sección 2.8 abajo) en una nueva forma.

Limpia también del CSS las reglas asociadas a `.hero-light-modules`, `.hero-mod-pill`, `.hero-mod-icon` si solo se usaban en el hero — pero siguiendo la regla 5 de "Reglas generales": coméntalas como huérfanas en vez de borrarlas, porque se van a reutilizar parcialmente en 2.8.

### 2.4 · Hero — ajustar mockup TL (Casino)

El mockup arriba-izquierda del hero (`.hero-mock--tl`, `.mock-casino`) hoy muestra 3 KPIs: `lunes 156 / martes 89 / miércoles 178`.

Reemplaza esos 3 KPIs por estos otros tres, manteniendo la misma diagramación y clases (`.mock-kpi`, `.mock-kpi-num`, `.mock-kpi-lab`):

| KPI | Número | Label |
|---|---|---|
| 1 | `184` | `consumos hoy` |
| 2 | `247` | `suscripciones` |
| 3 | `$612K` | `recaudado hoy` |

El header del mockup, que hoy dice "Almuerzos confirmados · semana / Proyección · compra de insumos", cámbialo por:

```
Hoy en el comedor escolar
Operación del día · en vivo
```

El feed inferior con "Sofía Martínez · 5°B · Menú del día · $2.500" puede quedar igual.

Mantén el `mockCasCounter` y la animación de conteo — solo cambia el valor inicial al nuevo número (184).

### 2.5 · Hero — ajustar mockup BL (Centro de Padres)

El mockup abajo-izquierda (`.hero-mock--bl`, `.mock-cpa-mobile`) hoy muestra una tesorería con hero card del bingo + flujo de aprobación en 3 pasos (Materiales 4° básico / Aprobado por Daniela) + CTA "Aprobar gasto".

**Reemplázalo por un feed de pagos del bingo corriendo en vivo.** Estructura nueva:

1. **Header**: igual que hoy ("Tesorería CPA / Pamela R. · presidenta").

2. **Hero card del bingo**: mantenla igual ($1.840.000 / 42 de 56 familias / barra de progreso).

3. **Reemplazar el flujo de aprobación 3 pasos por un FEED de pagos del bingo.** Crea una nueva clase `.mock-cpa-feed` (o reutiliza `.mock-cpa-mvts` adaptada) con 4 items que muestren pagos entrando:

   - `Familia García · $15.000 · Bingo solidario · hace 2s`
   - `Familia Pérez · $12.000 · Bingo solidario · hace 18s`
   - `Familia Soto · $20.000 · Bingo solidario · hace 1m`
   - `Familia López · $10.000 · Bingo solidario · hace 3m`

   El primero (`hace 2s`) tiene un highlight visual sutil (background morado claro, o un pulse) para mostrar que es el más reciente.

4. **Aviso lateral pequeño** (puede ir como una notif chip flotante o como última fila del feed): `5 familias con pago pendiente`.

5. **CTA inferior**: cambia de `Aprobar gasto` a `Ver detalles`.

6. **Animación**: el feed debe simular que cada cierto tiempo (ej. cada 4 seg) entra un pago nuevo arriba y el último desaparece. Mantenla simple — si requiere mucho JS, deja la animación en CSS puro (fade in del primero, slide hacia abajo del resto).

### 2.6 · Reposicionar el carrusel de logos (primera sección post-hero)

Hoy el carrusel de logos de colegios vive dentro de la sección "Comunidad" (`.section-social`, id `colegios`). Hay que separarlo en dos pasos:

**Paso A:** Crear una sección nueva, breve, JUSTO debajo del hero. Estructura:

```html
<section class="section-trust-strip" data-scroll="center">
  <div class="container">
    <p class="trust-strip-title">Operando hoy en algunos colegios de Chile y Perú</p>
    <div class="trust-strip-carousel">
      <!-- Carrusel infinito de logos -->
    </div>
  </div>
</section>
```

Especificaciones del carrusel:

- Loop infinito horizontal. Sin flechas, sin dots, solo movimiento continuo lento de derecha a izquierda.
- Velocidad: ~60 segundos para una vuelta completa.
- En hover, NO pausar (referencia OrderEat: el movimiento sutil constante es la firma).
- Logos en escala de gris suave, opacidad ~0.55, color full en hover.
- Altura del logo: ~36-40px.
- Spacing horizontal entre logos: amplio (gap ~80-100px).

**Logos a usar:** los mismos que están hoy en el carrusel actual de `.section-social` (Mariano, UC, Duoc, Banco de Chile, Red Bull, John Andrews, Manquehue, y los demás que estén disponibles). Duplícalos al doble para que el loop sea seamless.

**Título "Operando hoy en algunos colegios de Chile y Perú":**

- Centrado.
- Tamaño chico (similar a un kicker, no a un h2).
- Color tenue (gris medio, no negro full).
- Font weight 500.
- Una sola línea.

**Background de la sección:** blanco o muy claro. Sin orbs, sin partículas, sin constelaciones. Debe sentirse como una barra de confianza limpia y rápida, no como una sección más. Padding vertical más bien chico (~60-80px) para que no compita visualmente con el hero.

**Paso B:** En la sección `.section-social` actual (id `colegios`), **elimina el carrusel de logos** que ya migró arriba. Pero mantén el resto (constelación SVG, partículas, testimonios, h2). Esa sección de "Comunidad" sigue viviendo abajo, solo que ya no contiene el carrusel.

**Paso C:** En el h2 de `.section-social` actual ("8 colegios · 4 productos / Y una forma distinta de operar"), elimina "8 colegios · 4 productos" — Diego pidió sacarlo porque "8 colegios no garantizan nada". Deja solo:

```
Una forma distinta de operar
```

como h2 limpio. Ajusta el copy del párrafo de abajo si se vuelve incoherente.

### 2.7 · Sección Productos — reestructurar a Opción B (tabs + 1 panel grande)

Hoy hay 4 cards apiladas en scroll vertical (`.prodv6-stack` con 4 `.prodv6-card`), cada una con numeración 01/02/03/04, "El problema", "Cómo lo resuelve Tap In", "outcome" y mockups. Se siente como pasos secuenciales — Diego lo rechazó.

**Reemplaza la estructura por un sistema de tabs con un solo panel grande que cambia:**

```
┌────────────────────────────────────────────────────────────┐
│   [ícono] Comedor   [ícono] CPA   [ícono] Gestión   [ícono] Talleres   │
│   ────────────                                                                                          │  ← indicador del activo
└────────────────────────────────────────────────────────────┘
┌────────────────────────────────────────────────────────────┐
│                                                                                                                              │
│   PANEL GRANDE (título + mockup + beneficios + CTA)                                          │
│   con la diagramación actual de las prodv6-card                                                         │
│                                                                                                                              │
└────────────────────────────────────────────────────────────┘
```

**Requisitos del nuevo sistema:**

1. **Tabs arriba (4 items):** cada tab tiene ícono + nombre del módulo. Sin numeración. El tab activo tiene un highlight morado debajo (subrayado o pill). En mobile, los tabs deben poder scrollearse horizontalmente si no caben en una sola línea.

2. **Panel único debajo:** mantiene la estética actual de `.prodv6-card-inner` — título grande del producto, mockup a un lado, bullets de beneficios al otro lado, CTA "Cómo funciona [módulo] →" que linkea a la página interna del producto.

3. **Elementos a eliminar de cada panel:**
   - La numeración `01/02/03/04` (`.prodv6-card-num`).
   - El bloque "El problema" (`.prodv6-card-block` con label "El problema").
   - El bloque "Cómo lo resuelve Tap In" como tal — lo que queda en su lugar son bullets de beneficios directos.
   - El outcome chip (`.prodv6-card-outcome`) — opcional. Si lo mantienes, asegúrate de que se vea como "resultado", no como "paso 5".

4. **Beneficios por panel:** cada panel debe mostrar 3-4 bullets cortos.

   Para el panel del **Comedor Escolar**, usa exactamente estos bullets:
   - Conciliación automática de pagos
   - Validación al entrar al comedor
   - Wallet con saldo del estudiante
   - Cobranza automática al apoderado

   Para los otros 3 paneles (CPA, Gestión, Talleres), toma los bullets más fuertes del contenido actual de cada `.prodv6-card`. Si hay dudas, deja un comentario `<!-- TODO: confirmar bullets con Agustín -->`.

5. **Auto-rotación:** cada **6 segundos**, el tab activo avanza automáticamente al siguiente (con loop al final). Si el usuario clickea cualquier tab manualmente, **la auto-rotación se detiene** para esa sesión (no se reactiva después). Animación de transición entre paneles: fade + slide sutil desde la izquierda (~200ms), nada agresivo.

6. **Mockups:** los mockups específicos de cada producto ya existen dentro de cada `.prodv6-card` actual. Reutilízalos en cada panel. Para el de Comedor Escolar, muestra el conjunto de 3 mockups que ya hay (`prodv6-mock--hero`, `prodv6-mock--acc1`, `prodv6-mock--acc2`).

7. **Section header (arriba de los tabs):** hoy dice "Cada módulo funciona solo / Juntos arman tu colegio" + párrafo largo. Redúcelo. Deja solo:

   - kicker: `Los 4 módulos`
   - h2: `Cada módulo funciona solo · Juntos arman tu colegio`
   - **Elimina el párrafo descriptivo** ("Tap In Connect tiene cuatro herramientas..."). Diego lo pidió fuera.

Nombra las nuevas clases con un prefijo `prodv7-` (o suma un sufijo `--tabs` a las existentes — elige lo que sea más limpio). No reescribas todo el CSS de productos: reutiliza lo que se pueda de `prodv6.css`.

### 2.8 · Sección Sofía Martínez — fusionar "El ecosistema" con "Moments"

Hoy existe la sección `.section-social` con un bloque de `.moments` (3 fotos: Director / Camila / Sofía con caption + botón "Ver más" que expande). Y existe un concepto "El ecosistema" que Diego mencionó pero que no está implementado como sección separada.

**Fusiona ambas ideas en una sola sección nueva**, con Sofía Martínez como hilo narrativo de un día atravesando los 4 módulos.

**Estructura propuesta:**

```html
<section class="section-ecosistema" id="ecosistema" data-scroll="center">
  <div class="container">
    <div class="section-header centered">
      <span class="section-kicker"><span class="kicker-dot"></span>Un día con Tap In</span>
      <h2 class="section-title">Sofía Martínez<br /><span class="hl">y un colegio que funciona solo</span></h2>
    </div>

    <div class="ecosistema-flow">
      <!-- 4 momentos del día, cada uno con foto + caption + módulo activado -->
    </div>

    <div class="ecosistema-pills">
      <!-- 4 pills de módulos (Comedor / CPA / Gestión / Talleres) que se iluminan según el momento activo -->
    </div>
  </div>
</section>
```

**Los 4 momentos a representar (en este orden cronológico):**

| # | Hora | Foto (placeholder por ahora) | Caption breve | Módulo activado |
|---|---|---|---|---|
| 1 | 13:02 | `img/sofia-comedor.webp` (placeholder, llega de Firefly después) | **Sofía almuerza en el comedor** · la cuenta de su mamá se descuenta sola | Comedor Escolar |
| 2 | 14:30 | `img/sofia-bingo-mama.webp` (placeholder) | **Su mamá aporta al bingo del CPA** · desde el celular, sin transferencia | Centro de Padres |
| 3 | 17:15 | `img/sofia-taller-tenis.webp` (placeholder) | **Su papá la inscribe al taller de tenis** · cupo confirmado en 30 segundos | Talleres y Ligas |
| 4 | 18:40 | `img/sofia-aseo-sala.webp` (placeholder) | **El director ve que su sala quedó lista** · 7 de 9 sectores completos | Gestión de Proveedores |

Para cada momento, crea un `<article class="eco-moment" data-module="comedor|cpa|talleres|gestion">` con:

- **Imagen** (placeholder por ahora). Usa `<img>` con `src` apuntando a un nombre lógico que voy a crear con Firefly después. Mientras tanto puedes poner un placeholder gris uniforme con la dimensión correcta, o un `background-color` morado tenue.
- **Time chip** arriba a la izquierda (estilo `.moment-time` actual).
- **Caption corto** debajo de la foto (1 línea, máx 12 palabras).
- **Pill del módulo activado:** cuando este momento está activo, la pill correspondiente del módulo brilla con color morado pleno. Las otras 3 pills se quedan apagadas/grises.
- **Botón "Ver más"** adaptado: al click, expande un panel breve (4-5 líneas máx) que cuenta el caso real de Sofía en ese momento. Reutiliza la mecánica actual de `.moment-toggle` y `.moment-extra`. Adapta el copy para que sea más corto y más narrativo (Sofía atravesando el día).

**Comportamiento de la sección:**

1. Los 4 momentos se muestran como una **fila horizontal con scroll-snap horizontal en mobile**, y como **grid 2x2 o fila de 4 en desktop**. Elige lo que se vea más limpio.

2. **Auto-activación secuencial:** cada **4 segundos**, el "momento activo" avanza al siguiente. El momento activo tiene un highlight visual claro (border morado pleno, scale 1.02, sombra más fuerte). Los otros 3 se ven más tenues.

3. **Las 4 pills de módulos** (Comedor / CPA / Gestión / Talleres) viven en un track DEBAJO de los 4 momentos. Cada pill tiene su ícono y nombre. La pill correspondiente al momento activo se ilumina con morado pleno. Las otras tres se quedan en gris claro. **Esto reemplaza visualmente las 4 pills que se sacaron del hero (sección 2.3).**

4. **Click manual en una pill** → salta al momento correspondiente y **detiene la auto-rotación** para esa sesión.

5. **Click en "Ver más"** en cualquier momento → detiene la auto-rotación también (el usuario está explorando, no hay que pisarle el contenido).

**Elimina la sección `.moments` actual** que vivía dentro de `.section-social`. Reutiliza lo que se pueda (estilos de `.moment-photo`, `.moment-overlay`, `.moment-toggle`) pero adaptado al nuevo flujo.

### 2.9 · Sección "Comunidad" remanente (lo que queda en `.section-social`)

Después de los pasos 2.6 y 2.8, en la sección `.section-social` (id `colegios`) quedan solo:

- Background animado (constelación, partículas, streams).
- Section header (con el h2 ya simplificado a "Una forma distinta de operar").
- Testimonios.

**Decisión:** deja los testimonios **escondidos visualmente** pero presentes en el HTML, para reactivarlos rápido cuando Diego confirme los testimonios reales. Agrega una clase `.testi-carousel--hidden` con `display: none` y deja un comentario explícito:

```html
<!-- TESTIMONIOS OCULTOS (Diego, reunión 19/05/2026) hasta tener testimonios de marca consolidados. Reactivar quitando la clase --hidden -->
```

Si después de ocultar los testimonios la sección queda muy vacía visualmente, considera si vale la pena dejarla por ahora o comentarla entera con una nota TODO. Mi sugerencia: déjala vacía con el background animado y el h2 — funciona como "respiro" antes de la sección de FAQs.

### 2.10 · Secciones sin cambios

Las siguientes secciones del home **no se tocan** en este prompt:

- FAQ / Objeciones (`.section-objeciones`).
- Formulario de contacto (`.section-contacto`).
- Footer.

---

## SECCIÓN 3 · Cambios derivados en `main.js`

1. **Elimina** cualquier listener / lógica relacionada a las 4 pills del hero (`.hero-mod-pill`) que ahora viven en la sección Sofía. Si esos listeners siguen siendo válidos para las pills nuevas en su nueva ubicación, migralos. Si no, eliminalos.

2. **Agrega** lógica para:
   - Auto-rotación de tabs de la sección Productos cada 6 seg (con cancelación en click manual).
   - Auto-rotación de momentos de la sección Sofía cada 4 seg (con cancelación en click manual de momento o de pill).
   - Sincronización de la pill activa con el momento activo en la sección Sofía.
   - Animación del feed de pagos del bingo en el mockup BL del hero (entrada constante de nuevos pagos cada ~4 seg).

3. **Actualiza** las query strings de los `<link rel="stylesheet">` en el `<head>` de cada HTML tocado a `?v=20260520a`.

---

## SECCIÓN 4 · Criterios de aceptación

Antes de terminar, verifica que:

- [ ] Las 4 pills del hero **ya no aparecen** en el hero del home.
- [ ] Las 4 pills sí aparecen en la sección Sofía (al final de los momentos).
- [ ] Hay un carrusel infinito de logos como **primera sección post-hero**, con título "Operando hoy en algunos colegios de Chile y Perú".
- [ ] El subhead del hero dice exactamente: `Un sistema · Cuatro módulos · Tu colegio entero` (con interpuncts, sin punto final).
- [ ] El trust signal del hero dice: `Más de 15.000 familias ya lo usan a diario`.
- [ ] El mockup TL muestra: 184 consumos hoy / 247 suscripciones / $612K recaudado hoy.
- [ ] El mockup BL muestra un feed de pagos del bingo corriendo (no el flujo de aprobación 3 pasos).
- [ ] La sección Productos es un sistema de **tabs con 1 panel grande** que rota automáticamente cada 6 seg.
- [ ] La numeración 01/02/03/04 **desapareció** de Productos.
- [ ] El bloque "El problema" **desapareció** de cada panel de Producto.
- [ ] La sección Sofía Martínez existe como sección unificada con 4 momentos + 4 pills + auto-activación.
- [ ] Las imágenes de Sofía son placeholders (vienen de Firefly después).
- [ ] El bloque `pp-final` fue **eliminado** de `comedor-escolar.html`, `centro-de-padres.html`, `gestion-de-proveedores.html`, `ligas-y-talleres.html` (en `index.html` NO se toca el equivalente).
- [ ] Los 2 botones nuevos (Portal Administrativo / Ingresa como Apoderado) aparecen en el navbar de TODAS las páginas, apuntando a los URLs correctos, con `target="_blank"`.
- [ ] El dropdown de Soluciones tiene los 4 nombres actualizados (Comedor Escolar / Centro de Padres / Gestión de Proveedores / Talleres y Ligas).
- [ ] Todo sigue siendo responsive en mobile (≤480px).
- [ ] Animaciones de scroll-reveal (`data-anim`, `pp-reveal`) siguen funcionando donde corresponda.

---

## Notas finales

- Si hay ambigüedades o decisiones donde falta contexto, **deja un comentario `<!-- TODO: confirmar con Agustín -->`** en el código y sigue adelante. No bloquees el resto del trabajo por una duda puntual.
- Si el cambio en alguna sección rompe visualmente algo no contemplado acá, **avísame en un resumen al final** en vez de inventar una solución no consensuada.
- Cuando termines, entrega un **resumen ejecutivo de 10 líneas** con: archivos tocados, secciones nuevas/eliminadas, riesgos o cosas a revisar manualmente.
