# nabladex.github.io

Hub personale di **Nabladex** per dispense di fisica teorica, laboratori interattivi e web app per il tavolo da gioco.

- **Sito live:** https://nabladex.github.io/

## Progetti in evidenza

- **Dispense Universitarie** ([Repository](https://github.com/Nabladex/dispense-fisica) · [StatMech PDF](https://github.com/Nabladex/dispense-fisica/blob/main/statmech/StatMech_Dispensa.pdf) · [QFT II PDF](https://github.com/Nabladex/dispense-fisica/blob/main/qft2/QFT2_Dispensa.pdf)) — Meccanica Statistica e Teoria Quantistica dei Campi II in LaTeX modulare con PDF compilati (`CC BY-NC-SA 4.0`).
- **Pokérole Live** ([App](https://nabladex.github.io/Pokerole_Live/) · [Codice](https://github.com/Nabladex/Pokerole_Live)) — Companion e Virtual Tabletop gratuito per Pokérole 3.0 con Stanze Live su Firebase (`GPL-3.0`).
- **NablaBoard** ([App](https://nabladex.github.io/nablaboard/) · [Codice](https://github.com/Nabladex/nablaboard)) — Laboratorio interattivo di fisica e analisi matematica con KaTeX ed export PDF/LaTeX (`AGPL-3.0`).
- **Alibi Engine** — Motore web real-time bilingue (IT/EN) per cene con delitto digitali con architettura Zero-Spoiler *(in beta privata, repository privato, licenza proprietaria)*.

## Caratteristiche del sito

- Pagina statica HTML/CSS leggera senza build step, pubblicata tramite GitHub Pages.
- Doppio tema **chiaro/scuro** con rilevamento automatico (`prefers-color-scheme`), prevenzione FOUC e toggle manuale persistito in `localStorage`.
- Metadati **Open Graph**, **Twitter Card**, `<link rel="canonical">`, `robots.txt` e `sitemap.xml`.
- Immagini del logo ottimizzate in WebP/JPEG multi-densità e conformità accessibilità WCAG 2.2 (skip link, landmark, focus visibile e reflow a 320px).

## Anteprima locale

```bash
python3 -m http.server 8765
```

Apri quindi `http://localhost:8765/` nel browser.

## Licenza

Il codice dell'hub `nabladex.github.io` è distribuito con licenza [MIT](./LICENSE). I singoli progetti collegati mantengono la propria licenza indicata in pagina.
