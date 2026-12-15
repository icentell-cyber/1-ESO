# On i quan? · Socials de 1r

L'aula de Socials: web per anar penjant materials de Geografia i Història de 1r d'ESO.

**Web:** https://icentell-cyber.github.io/Prova-per-practicar/

## Com està organitzat

| Carpeta | Què hi va |
|---|---|
| `index.html` | La portada, amb una rajola gran per a cada tema |
| `temes/` | Una pàgina per tema amb els seus apartats i materials |
| `estil.css` | Estil comú a totes les pàgines (colors de cada tema a dalt de tot) |
| `img/temes/` | Il·lustració de cada tema (fetes amb Canva) |
| `fonts/` | Lletres de la web (Fredoka i Nunito, llicència OFL) |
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
3. A `index.html`, copia un bloc `<a class="tema"> … </a>` i canvia'n l'enllaç (`temes/edat-mitjana.html`), el número, el títol, el color (`t1` taronja · `t2` groc · `t3` blau · `t4` vermell · `t5` verd · `t6` lila · `t7` turquesa) i la imatge (puja-la a `img/temes/`, millor en PNG amb fons transparent).

## Temes

1. **Què és la història?**
2. **La Prehistòria**
3. **Les primeres civilitzacions**: 3.1 Mesopotàmia · 3.2 Egipte
4. **Grècia**
5. **Roma**
6. **Orientar-se**: 6.1 Punts cardinals i direccions · 6.2 Paral·lels i meridians, tròpics i cercles polars · 6.3 Latitud i longitud (GPS) · 6.4 Fusos horaris · 6.5 Cartografia i mapes
7. **Mapes físics i polítics**: 7.1 Pangea i plaques tectòniques · 7.2 Mars, oceans i continents · 7.3 Formes de relleu · 7.4 Mapes físics

## Materials adaptats («Al teu ritme»)

La pàgina `temes/adaptacions.html` recull els dossiers i activitats adaptats, amb un apartat per a cada tema.
Per afegir-hi un dossier, segueix els mateixos passos que per a qualsevol material i fes servir l'etiqueta `t-adapt`:

```html
<a class="card" href="../documents/dossier-adaptat-roma.pdf">
  <span class="tag t-adapt">Dossier adaptat</span>
  <strong>Dossier adaptat: Roma</strong>
  <span class="desc">Una frase que expliqui què és.</span>
  <span class="meta"><span>PDF · 6 pàgines</span><b>Obrir →</b></span>
</a>
```

## Diccionari de les Ciències Socials

La pàgina `temes/diccionari.html` té les paraules clau del curs, ordenades per lletra, amb un cercador i filtres per tema.
Per afegir-hi una paraula, copia un bloc `<article class="terme"> … </article>` dins de la lletra que toqui:

```html
<article class="terme" data-tema="roma">
  <h3>Fòrum</h3>
  <p>Plaça principal d'una ciutat romana, on hi havia els edificis públics i el mercat.</p>
  <a class="terme-tema t4" href="roma.html">Tema 5 · Roma</a>
</article>
```

`data-tema` és el nom del fitxer del tema sense `.html`, i el color (`t1`…`t7`) és el del tema.

L'enunciat de l'activitat de les paraules sagrades és a `fitxes/enunciat-diccionari.html` (dues pàgines A4: es pot imprimir o desar en PDF des del botó de dalt).
