# Cosmic Discovery — Documentació tècnica

## Descripció del projecte

Web educativa, visual i interactiva sobre els **forats de cuc** (wormholes). Dirigida a nens, famílies i persones sense coneixements de física. Explica conceptes científics de manera simple, visual i amb interactivitat.

- **URL local**: obrir `index.html` directament al navegador (no cal cap servidor).
- **Disseny base**: Google Stitch — "Cosmic Discovery" (paleta "Deep Space", tipografia Plus Jakarta Sans + Be Vietnam Pro).
- **Idiomes**: Català (per defecte), Castellà, Anglès.

---

## Estructura de fitxers

```
forats-de-cuc/
├── index.html      ← tota l'aplicació: HTML + CSS inline (Tailwind CDN) + JS
├── DOCS.md         ← aquest fitxer: documentació tècnica
└── CHANGELOG.md    ← registre de tots els canvis
```

Tot el codi és en un sol fitxer `index.html`. No hi ha pas de compilació ni dependències npm.

---

## Stack tecnològic

| Capa | Tecnologia | Versió / CDN |
|---|---|---|
| Marcatge | HTML5 | — |
| Estils | Tailwind CSS | CDN (`cdn.tailwindcss.com`) |
| Interactivitat | Vanilla JavaScript | ES6+ (inline) |
| Tipografia | Google Fonts | Plus Jakarta Sans, Be Vietnam Pro |
| Icones | Material Symbols Outlined | Google Fonts CDN |
| i18n | Objecte JS custom | (sense biblioteca externa) |

---

## Seccions de la pàgina

La pàgina és un SPA (single page) amb scroll vertical. Les seccions, en ordre:

| ID d'ancoratge | Nom | Descripció |
|---|---|---|
| `#hero` | Hero | Títol principal, subtítol, botó CTA, il·lustració amb glow |
| `#que-es` | Bento Grid | Explicació bàsica amb grid de targetes visuals |
| `#diagrama` | Diagrama interactiu | SVG clicable amb popovers per a cada part del forat de cuc |
| `#com-funciona` | Com funciona | 4 passos visuals amb imatge + text |
| `#faq` | FAQ | Acordió amb 6 preguntes/respostes |
| `#curiositats` | Curiositats | 4 targetes de curiositats científiques i culturals |
| `#resum` | Resum final | 3 targetes d'exploració amb links a Viquipèdia |

A més:
- **Navbar fixa** a dalt: logo, links de navegació (desktop), selector d'idioma.
- **Barra de navegació mòbil** fixada a baix (visible només en mòbil, `md:hidden`).
- **Footer** amb links i copyright.

---

## Disseny (tokens Tailwind)

### Colors

Tots els colors estan definits com a tokens personalitzats en el `tailwind.config` inline del `<head>`:

| Token | Hex | Ús |
|---|---|---|
| `primary` | `#81ecff` | Accent principal (cyan) |
| `primary-dim` | `#00d4ec` | Variant fosca del primary |
| `secondary` | `#ff59e3` | Accent secundari (magenta) |
| `secondary-container` | `#ad009b` | Fons targetes secundàries |
| `tertiary` | `#fff8c8` | Accent terciari (groc pàl·lid) |
| `tertiary-dim` | `#eddd00` | Groc saturat |
| `background` / `surface` | `#0f082b` | Fons principal (morat fosc) |
| `surface-container` | `#1b123d` | Fons targetes |
| `surface-container-high` | `#211846` | Targetes elevades |
| `surface-container-highest` | `#271e50` | Targetes molt elevades |
| `surface-bright` | `#2e2359` | Hover de targetes |
| `on-surface` | `#e9e1ff` | Text principal |
| `on-surface-variant` | `#aea5d1` | Text secundari / subtítols |
| `outline-variant` | `#4a4368` | Vores subtils |

### Tipografia

| Font | Ús | Classe Tailwind |
|---|---|---|
| Plus Jakarta Sans | Títols, headlines, labels | `font-headline` |
| Be Vietnam Pro | Text corporal, paràgrafs | `font-body` |

### Border-radius

| Token | Valor | Ús |
|---|---|---|
| `DEFAULT` | `1rem` | Targetes estàndard |
| `lg` | `2rem` | Targetes grans |
| `xl` | `3rem` | Seccions arrodonides |
| `full` | `9999px` | Botons pills, badges |

### Efectes visuals

- **Glassmorphism** (nav, popovers): `background: rgba(15, 8, 43, 0.75); backdrop-filter: blur(14px)`
- **Wormhole glow**: `filter: drop-shadow(0 0 40px rgba(129, 236, 255, 0.45))`
- **CTA gradient**: `background: linear-gradient(135deg, #81ecff 0%, #00d4ec 100%)`
- **Nebula blobs**: cercles absoluts amb `blur-[120px]` a `#primary/10` i `#secondary/10`

---

## Sistema d'internacionalització (i18n)

### Funcionament

S'utilitza un sistema propi en JavaScript pur, sense cap biblioteca externa:

1. **Objecte de traduccions**: `translations` — conté les 3 llengues amb totes les claus de text.
2. **Atribut HTML `data-i18n`**: tots els elements de text clicable o translatable porten aquest atribut amb la clau corresponent.
3. **Atribut HTML `data-wiki`**: tots els links a Viquipèdia porten aquest atribut amb la clau del tema.
4. **Funció `setLang(lang)`**: actualitza tots els `[data-i18n]`, tots els `[data-wiki]`, l'atribut `lang` del document i les classes actives dels botons.

```js
setLang('ca');  // Català (per defecte)
setLang('es');  // Castellà
setLang('en');  // Anglès
```

### Convenció de noms de claus

Les claus segueixen el patró `secció_element_tipus`:

```
hero_title_1        → secció "hero", element "title", part "1"
bento_main_body     → secció "bento", element "main", tipus "body"
faq_q1 / faq_a1     → secció "faq", pregunta/resposta 1
step1_title         → secció steps, pas 1, títol
pop_gola_title      → popover "gola", títol
badge_theory        → badge reutilitzable "theory"
```

### Afegir una nova traducció

1. Afegir la clau als tres objectes de llengua (`ca`, `es`, `en`) dins `translations`.
2. Posar `data-i18n="la_clau"` a l'element HTML.
3. Cridar `setLang(currentLang)` si cal actualitzar en calent (es fa automàticament en canviar d'idioma).

### URLs de Viquipèdia per idioma

Definides a l'objecte `wikiUrls`:

| Clau (`data-wiki`) | Català | Castellà | Anglès |
|---|---|---|---|
| `wormhole` | `ca.wikipedia.org/wiki/Forat_de_cuc` | `es.wikipedia.org/wiki/Agujero_de_gusano` | `en.wikipedia.org/wiki/Wormhole` |
| `spacetime` | `ca.wikipedia.org/wiki/Espai-temps` | `es.wikipedia.org/wiki/Espacio-tiempo` | `en.wikipedia.org/wiki/Spacetime` |
| `relativity` | `ca.wikipedia.org/wiki/Teoria_de_la_relativitat_general` | `es.wikipedia.org/wiki/Relatividad_general` | `en.wikipedia.org/wiki/General_relativity` |
| `blackhole` | `ca.wikipedia.org/wiki/Forat_negre` | `es.wikipedia.org/wiki/Agujero_negro` | `en.wikipedia.org/wiki/Black_hole` |

Per afegir un nou concepte: afegir la clau als tres objectes de `wikiUrls` i posar `data-wiki="nova_clau"` a l'element `<a>`.

---

## Diagrama interactiu (SVG)

L'SVG es troba a la secció `#diagrama`. Té un `viewBox="0 0 800 460"`.

### Estructura de l'SVG

```
<defs>
  linearGradient #wormholeGrad   → cyan (#81ecff) → magenta (#ff59e3)
  filter #glow                   → feGaussianBlur stdDeviation="6" + feMerge
  filter #glow-sm                → feGaussianBlur stdDeviation="3" + feMerge
</defs>

<!-- Throat / Gola -->
<path>  semi-transparent fill (opacity 0.12)
<path>  wide stroke (opacity 0.18)
<path>  dashed glow line with filter #glow

<!-- Boca Entrada (esquerra) -->
<ellipse cx="160" cy="230" stroke="#81ecff">
<circle cx="160" cy="230" fill="#81ecff" class="pulse">

<!-- Boca Sortida (dreta) -->
<ellipse cx="640" cy="230" stroke="#ff59e3">
<circle cx="640" cy="230" fill="#ff59e3" class="pulse-slow">

<!-- Hotspots clicables -->
<g onclick="togglePopover('pop-entrada')">  → transparent circle + foreignObject label
<g onclick="togglePopover('pop-gola')">     → transparent circle + foreignObject label
<g onclick="togglePopover('pop-sortida')">  → transparent circle + foreignObject label
```

### Popovers

Tres `<div>` amb `id="pop-entrada"`, `id="pop-gola"`, `id="pop-sortida"`. Parteixen amb classe `hidden` (opacitat 0, `pointer-events:none`). La funció `togglePopover(id)` commuta les classes `hidden`/`visible`.

---

## Interactivitat JavaScript

Totes les funcions es defineixen globalment (sense mòduls) per compatibilitat màxima:

| Funció | Descripció |
|---|---|
| `setLang(lang)` | Canvia l'idioma actiu, actualitza textos i links |
| `togglePopover(id)` | Obre/tanca un popover del diagrama SVG |
| `toggleFaq(btn)` | Expandeix/col·lapsa un element de l'acordió FAQ |

### Animacions CSS

- `.pulse` → `animation: pulse-opacity 2s ease-in-out infinite` (cercles del diagrama)
- `.pulse-slow` → `animation: pulse-opacity 3s ease-in-out infinite`
- `.faq-body` → `max-height: 0 → 500px` via classe `.open` (transició suau)
- `.popover` → `opacity + transform` via classe `.visible` / `.hidden`
- Hover de targetes → Tailwind `hover:bg-*`, `hover:scale-*`, `group-hover:*`

---

## Accessibilitat

- Atribut `lang` a `<html>` actualitzat dinàmicament amb l'idioma.
- `role="button"` i `tabindex="0"` als hotspots SVG; `onkeydown` per a navegació per teclat (Enter).
- `aria-label` als `<g>` clicables del SVG.
- `role="img"` i `aria-label` a l'`<svg>` principal.
- Alt descriptiu en totes les `<img>`.
- Contrast de colors >4.5:1 (text clar sobre fons fosc).
- Elements clicables amb àrea mínim 44×44px (o transparent `<circle>` equivalent).

---

## Responsive

- **Mobile-first**: layout de columna única per defecte.
- **md: (768px+)**: bento grid passa a 12 columnes, navbar mostra links, s'amaga la barra mòbil inferior.
- **lg: (1024px+)**: diagrama passa a layout 4+8 columnes.
- **Padding inferior mòbil**: `pb-20` al `<main>` per deixar espai a la barra inferior fixada.
- El SVG és `w-full` i té `viewBox` fix → s'adapta a qualsevol mida.

---

## Com executar

1. Obrir `index.html` amb qualsevol navegador modern (Chrome, Firefox, Safari, Edge).
2. No cal instal·lar res. No cal connexió a internet per als estils (Tailwind CDN) i fonts, però sí per carregar les imatges (Google AIDA CDN).
3. Per a les imatges en local, caldria substituir les URLs de Google per fitxers locals.

---

## Contingut: diferenciació Teoria vs Ciència

Els badges de color diferencien el tipus de contingut:

- 🔵 **Ciència** (`badge_science`): fets científics acceptats, observats o confirmats.
- 🟣 **Teoria** (`badge_theory`): especulacions, prediccions matemàtiques o hipòtesis no confirmades.
- 🎭 **Cultura** (`badge_culture`): referència cultural (cinema, literatura).

---

## Imatges externes (Google AIDA CDN)

Les imatges provenen del CDN públic de Google AIDA (generació amb IA). Si les URLs deixen de funcionar, cal substituir-les per imatges equivalents. Les imatges usades:

| Ús | Descripció visual |
|---|---|
| Hero | Forat de cuc còsmic 3D, blau i magenta |
| Bento main | Pont còsmic entre galàxies |
| Step 1 | Dues estrelles llunyanes en nebulosa |
| Step 2 | Quadrícula espai-temps corbada |
| Step 3 | Túnel de llum neó en vòrtex |
| Step 4 | Nau espacial entrant a un portal |
