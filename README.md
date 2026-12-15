# Materials · 1r ESO

Web de prova per anar penjant materials de 1r d'ESO.

**Web:** https://icentell-cyber.github.io/Prova-per-practicar/

## Com està organitzat

| Carpeta | Què hi va |
|---|---|
| `index.html` | La portada, amb una rajola gran per a cada tema |
| `temes/` | Una pàgina per tema amb els seus apartats i materials |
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
4. Obre la pàgina del tema (per exemple `temes/orientar-se.html`) i prem el llapis ✏️.
   A dalt de tot hi ha un comentari amb un bloc `<a class="card"> … </a>` d'exemple: copia'l dins de l'apartat que toqui.
   Canvia `href="../documents/fitxa-tema-1.pdf"` (amb `../` al davant), el títol i la descripció, i esborra la línia «Encara no hi ha materials».
5. **Commit changes**. En 1–2 minuts el canvi surt a la web.

## Com afegir un tema nou

1. Obre `temes/grecia.html` i copia'n tot el contingut.
2. A la carpeta `temes/`, **Add file → Create new file**, posa-li nom (per exemple `edat-mitjana.html`) i enganxa-hi el contingut. Canvia el número i el títol.
3. A `index.html`, copia un bloc `<a class="tema"> … </a>` i canvia'n l'enllaç (`temes/edat-mitjana.html`), el número, el títol, el color (`c1` groc · `c2` rosa · `c3` verd · `c4` blau · `c5` taronja · `c6` lila) i la icona.

Icones disponibles a `img/icones/`: `rellotge-sorra` (el temps, què és la història) · `ma-rupestre` i `punta-llanca` (Prehistòria) · `zigurat` (Mesopotàmia) · `piramide` (Egipte) · `columna` (Grècia) · `casc-roma` (Roma) · `bruixola` (orientar-se) · `globus` (mapes).

## Temes

1. **La Prehistòria**: 1.1 Què és la història?
2. **Les primeres civilitzacions**: 2.1 Mesopotàmia · 2.2 Egipte
3. **Grècia**
4. **Roma**
5. **Orientar-se**: 5.1 Punts cardinals i direccions · 5.2 Paral·lels i meridians, tròpics i cercles polars · 5.3 Latitud i longitud (GPS) · 5.4 Fusos horaris · 5.5 Cartografia i mapes
6. **Mapes físics i polítics**: 6.1 Pangea i plaques tectòniques · 6.2 Mars, oceans i continents · 6.3 Formes de relleu · 6.4 Mapes físics
