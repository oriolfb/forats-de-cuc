# Changelog — Cosmic Discovery: Forats de Cuc

Tots els canvis significatius del projecte es documenten aquí.
Format: `## YYYY-MM-DD — Descripció breu` + detall de canvis i fitxers afectats.

---

## 2026-04-15 — Creació inicial del projecte

### Afegit
- Carpeta del projecte `forats-de-cuc/` creada dins `/Users/oriol/Documents/Forats de cuc/`
- `index.html`: web educativa completa, SPA (single-page application) sense dependències npm
  - Navbar fixa amb glassmorphism, logo i selector d'idioma (CAT / ESP / ENG)
  - Secció Hero: títol amb gradient, subtítol, CTA, il·lustració wormhole amb glow, badge flotant
  - Secció Bento Grid (`#que-es`): 6 targetes en grid de 12 columnes (main card, Viatge Flash, Wikipedia Node, Sabies que, Paper Metàfora, Repte setmanal)
  - Secció Diagrama Interactiu (`#diagrama`): SVG wormhole amb gradients, filtres de glow, animacions pulse; 3 hotspots clicables amb popovers (Boca Entrada, Gola, Boca Sortida); 3 targetes de dades laterals
  - Secció Com Funciona (`#com-funciona`): 4 passos visuals amb imatge + text + connector CSS
  - Secció FAQ (`#faq`): acordió amb 6 preguntes, badges Teoria/Ciència, animació max-height
  - Secció Curiositats (`#curiositats`): 4 targetes (nom wormhole, Interstellar, matèria exòtica, ER=EPR)
  - Secció Resum final (`#resum`): 3 targetes d'exploració (Einstein, Forats negres, Espai-temps)
  - Footer amb links i copyright
  - Barra de navegació inferior mòbil (visible només sota md:)
  - Sistema i18n complet en 3 idiomes: català, castellà, anglès
  - URLs de Viquipèdia adaptades per idioma (wormhole, spacetime, relativity, blackhole)
  - Tailwind CSS via CDN amb tokens de color exactes del disseny Stitch "Cosmic Discovery"
  - Tipografia: Plus Jakarta Sans (headlines) + Be Vietnam Pro (body) via Google Fonts CDN
  - Icones Material Symbols Outlined via Google Fonts CDN
- `DOCS.md`: documentació tècnica completa del projecte
- `CHANGELOG.md`: aquest fitxer

### Decisions de disseny
- Arquitectura d'un sol fitxer HTML per complir el requisit de "executar directament al navegador sense Node.js"
- i18n implementat amb objecte JavaScript pur i atributs `data-i18n` / `data-wiki` (sense biblioteca externa)
- Disseny fidel al Stitch "Cosmic Discovery": paleta deep space, glassmorphism, bento grid, tipografia Plus Jakarta Sans
- Diagrames SVG inline per evitar CORS i maximitzar compatibilitat

### Fitxers afectats
- `forats-de-cuc/index.html` (creat)
- `forats-de-cuc/DOCS.md` (creat)
- `forats-de-cuc/CHANGELOG.md` (creat)
