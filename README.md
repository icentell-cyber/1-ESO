# Materials · 1r ESO

Web de prova per anar penjant materials de 1r d'ESO.

**Web:** https://icentell-cyber.github.io/Prova-per-practicar/

## Com està organitzat

| Carpeta | Què hi va |
|---|---|
| `index.html` | La portada, amb una rajola gran per a cada tema |
| `temes/` | Una pàgina per tema (`tema-1.html`, `tema-2.html`…) amb els seus materials |
| `estil.css` | Estil «llibreta escolar» comú a totes les pàgines |
| `img/icones/` | Icones d'història per als temes |
| `fonts/` | Lletres de la web (Patrick Hand i Nunito, llicència OFL) |
| `fitxes/` | Fitxes en HTML (es poden imprimir en A4) |
| `presentacions/` | Presentacions |
| `documents/` | PDFs i altres documents |

## Com penjar un PDF des del web de GitHub (sense programes)

1. Entra a la carpeta `documents/` i prem **Add file → Upload files**.
2. Arrossega el PDF (millor sense espais ni accents al nom: `fitxa-tema-1.pdf`).
3. Prem **Commit changes**.
4. Obre `temes/tema-1.html`, prem el llapis ✏️ i copia un bloc `<a class="card"> … </a>`.
   Canvia `href="../documents/fitxa-tema-1.pdf"` (amb `../` al davant), el títol i la descripció.
5. **Commit changes**. En 1–2 minuts el canvi surt a la web.

## Com afegir un tema nou

1. Obre `temes/tema-2.html`, copia'n tot el contingut.
2. A la carpeta `temes/`, **Add file → Create new file**, anomena'l `tema-3.html` i enganxa-hi el contingut. Canvia el número i el títol.
3. A `index.html`, copia un bloc `<a class="tema"> … </a>` i canvia'n l'enllaç (`temes/tema-3.html`), el número, el títol, el color (`c1` groc · `c2` rosa · `c3` verd · `c4` blau · `c5` taronja · `c6` lila) i la icona.

Icones disponibles a `img/icones/`: `rellotge-sorra` (el temps, què és la història) · `ma-rupestre` i `punta-llanca` (Prehistòria) · `zigurat` (Mesopotàmia) · `piramide` (Egipte) · `columna` (Grècia) · `casc-roma` (Roma).
