# Portafolio web (`sitio/`) — memoria del proyecto

> Sitio estático bilingüe (inglés en la raíz, español en `/es/`), publicado en
> **https://kmortizva-data.github.io/** (repo de usuario `kmortizva-data.github.io`, rama
> `master`, carpeta raíz). Generador: `src/build.py` (solo librería estándar). Contenido:
> `content/site.json`. Puerta antes de cada commit: `python src/check_site.py`.
> El README.md (inglés) explica el build para un extraño; este archivo guarda lo que Kevin
> decidió y por qué.

## Comandos

```bash
python src/build.py && python src/check_site.py
```

- El build espeja dentro del sitio los proyectos estáticos (`silice/curso`,
  `concentra/cursos`, `geostat/curso`, y **`fuelle/curso` con `fuelle/figuras` y
  `fuelle/assets` al lado**, porque sus páginas piden `../figuras/` y `../assets/`),
  neutraliza los enlaces que salen del sitio y **borra `prueba_scrolly.html` y
  `prueba_visual.html`** (páginas de prueba de Geoestadística y de Fuelle).
- `python src/shoot.py <proyecto>` retoma las capturas de `assets/shots/` (Chrome headless;
  `geostat` y `fuelle` se leen de disco con `file://`, los demás necesitan su servidor).
  **La de Fuelle va en oscuro** (`--force-dark-mode`): en claro es papel, como Sílice y
  Geoestadística, y la sala de control oscura es lo que la distingue.
- `CNAME` solo se escribe con `"publish_domain": true`; hoy está en `false` porque el
  dominio datageeksunited.com **no se paga** (decisión de Kevin, 2026-08-22).

## Reglas que Kevin ha dictado (no negociables)

1. **Sin rayas** (`—`, `–`) ni **guionado** (`hyphens: auto`) en ninguna prosa publicada. La
   puerta las caza.
2. **Sin palabras clave sueltas** en la prosa visible: la línea bajo el hero va en frases
   habladas («Modelling flotation circuits from real plant data»), nunca «Li · Ta · Nb · W».
3. **Números literales**: cada cifra de un proyecto sale de su medición; no se redondea ni
   se adorna. Los «marks» del índice son positivos y verificables.
4. **Justificado desde 33rem de columna; rasgado en celular.** Kevin pidió justificado en
   móvil, vio la medición (huecos de 7,65× y ríos en 5 de 6 líneas a 375 px) y eligió
   «celular quede bien, estilizado» (2026-08-22). Nada de `hyphens`.
5. **Sin Coursera** ni nombres de plataformas en Concentra; son «mis apuntes, espero que le
   sirvan a alguien más».
6. Froth se vende como necesidad cumplida, sin exagerar; el 42 % sin enlazar se queda dentro
   del texto «Measured» como dato honesto, no como titular.
7. Los botones de abrir/ver un proyecto se abren en **pestaña nueva**; bg-remover sigue
   **oculto** (`hidden: true`) hasta que se arreglen sus bugs (recordatorio cada 8 días).

## Inventario de UI (estado 2026-08-22, noche)

| Pieza | Qué es | Dónde |
|---|---|---|
| Cabecera | Monograma SVG (burbuja con cruz) + «Kevin Ortiz», enlaza a la portada desde todas las páginas; nav About / Work / idioma / **Get in touch → `#contact`** | `build.py` `LOGO`, `shell()` |
| Hero | Aforismo partido palabra a palabra, lede, **pieza viva** (puntos medidos y curva ajustada, SVG generado en el build, ciclo CSS de 12 s solo con `html.js`, completa sin JS, quieta con reduced-motion) y la línea `meta` | `hero_art()`, `.hero-art*`, `@keyframes hero-draw` |
| Marquee | Seis frases habladas por idioma | `site.json` `marquee` |
| Who I am | Tres párrafos (identidad / crisis de los metales críticos / postura y autoformación); el de «quality control» se quitó | `site.json` `about` |
| Credenciales | Cuatro filas (MSc, BEng, becas y honores, idiomas) | `credentials` |
| The work | Índice con panel de imagen: filas numeradas (nombre, tagline, mark, área, botón abrir ↗); el panel **sigue al cursor ±6 px** y toma el acento del proyecto activo en el borde (solo con `hover: hover` y sin reduced-motion) | `work_index()`, `theme.js`, `.index-*` |
| Proyectos visibles | Froth (amber) · Sílice (iron) · Concentra (mint) · **Fuelle** (air, desde el 2026-09-18, partes 1 a 6, repo público `kmortizva-data/fuelle`) | `site.json` `projects` |
| Página de proyecto | Estado, título, tagline, captura, bloque «Measured», **figura calculada** si `inline_figure` (Geoestadística trae su variograma dibujado con las reglas `.dibujar`), prosa, stack, **botón del panel** si hay `panel_href` (solo Fuelle, desde el 2026-09-19), botón abrir y enlace al código | `project_page()`, `inline_figure()` |
| Get in touch | Texto, **dirección grande con `mailto:`**, botón **Copy address** (solo con JS; si el portapapeles se niega, selecciona la dirección), LinkedIn y GitHub. **Sin formulario, por decisión de Kevin (2026-08-23)**: las tres llamadas a la acción (cabecera, héroe y páginas de proyecto) bajan a esta sección, donde están el correo y LinkedIn. El formulario Formspree se quitó entero (generador, `site.json`, JS y CSS) para no dejar código muerto | `contact_ways()`, `theme.js`, `.contact-*` |
| Pie | © año, correo, GitHub | `shell()` |
| Tarjeta social | `og:image` (absoluta, la exige el que la lee), `og:image:alt` y `twitter:card`. La imagen **es la portada** a 1200×630, capturada por `python src\shoot.py home` con `--force-prefers-reduced-motion` (sin eso headless caza la cortina a medias y sale negro). La URL base sigue el interruptor `publish_domain`: github.io mientras el dominio no se pague | `site_base()`, `shell()`, `shoot.py` entrada `home` |
| Móvil (≤40rem) | Cabecera de dos filas (marca + botón / enlaces), cifras en una fila de tres, filas de proyecto con el número sobre la miniatura 2:1 y botón de abrir a todo el ancho con el acento, credenciales justas, pie centrado; medido a 375 px: cabecera 96 px, cifras 101 px, filas 436 a 459 px, sin desbordes | bloque «Mobile craft» al final de `style.css` |

## El portafolio en LinkedIn (2026-08-23)

Kevin: «no sé por qué no puedo poner mi página así de primerazo como mi amigo».

- **La causa era un duplicado**: tenía el sitio dos veces en «Información de contacto»
  (uno con `/index.html`, otro sin), los dos como tipo «Blog». Con dos, LinkedIn no
  destaca ninguno bajo el nombre. Ahora hay **uno solo**, `https://kmortizva-data.github.io/`,
  tipo **Personal**.
- **Y una trampa de la interfaz**: LinkedIn **no pinta ese enlace en tu propia vista del
  perfil**, solo en la de los demás. Por eso lo veía en el perfil de su amigo y no en el
  suyo. Se comprueba en `linkedin.com/public-profile/settings/`, que muestra la vista
  pública real. Ahí sale «Sitio web personal ↗» y todos los interruptores («Sitios web»
  incluido) están en verde.
- **Sección «Destacado» montada** con el portafolio: título *Portfolio: four projects in
  mineral processing and data*, descripción en prosa hablada y la tarjeta social de
  imagen. Vive bajo «Acerca de» y esa sí la ve él.
- **Al montarla se destapó que faltaba `og:image`**, así que cualquier enlace suyo salía
  con un rectángulo gris en LinkedIn, WhatsApp o Slack. Arreglado en el generador (ver
  el inventario). Para forzar a LinkedIn a releer una URL cacheada:
  `linkedin.com/post-inspector/`.
- Si Kevin quiere otro texto en la tarjeta: perfil → Destacado → lápiz → Editar.

## Fuelle entra al portafolio (2026-09-18)

- **Acento `air`, #83A0E0.** Ni el cian del propio curso (#8EC2C8) ni otro turquesa: el
  acento de Froth, aunque se llama `amber`, es **#6BA8B8, un turquesa**, y a la luminosidad
  de la familia (0,70 a 0,74 en OKLCH) el cian del curso sería el mismo color. Se eligió
  midiendo en OKLab el tono libre más alejado de los cinco acentos a L 0,71 y C 0,10: el
  azul de 265°. Y es el **azul claro con que se pintan las líneas de aire comprimido en
  planta**. 7,63:1 contra el fondo. Kevin lo ve antes de publicar.
- **El oro no tenía par de contraste** en `check_site.py` desde que entró Geoestadística.
  Pasa (8,52:1), pero una puerta que se salta un color no es puerta para ese color. Añadido.
- **Fuelle suma unos 49 MB** al sitio: el motor SQL del navegador son 34,3 MB de un solo
  `.wasm`, y el motor entero viaja comprimido a **8,12 MB**, medido sobre el sitio publicado.
  Solo se baja al pulsar. Sus licencias (DuckDB MIT, Apache Arrow y FlatBuffers Apache 2.0,
  tslib 0BSD) viajan en `fuelle/assets/duckdb-wasm/licenses/`.
- **La ficha salió publicada con 7,74 MB y era 8,12.** `make_sample.py` de Fuelle sumaba solo
  el wasm (la página baja también su worker y cuatro módulos) y comprimía a gzip nivel 6.
  **GitHub Pages comprime a nivel 5**: medido el 2026-09-18, el nivel 5 reproduce byte a byte
  lo que Pages manda del wasm y del worker. Corregido en el origen y en la ficha. Regla: un
  peso de descarga se mide contra el servidor de verdad, no contra una compresión local.
- **Publicado el 2026-09-18** (commit 5c4ec2a). Comprobado en vivo: los **233 ficheros** de
  `fuelle/` responden 200, el wasm llega con `Content-Encoding: gzip`, y las dos páginas del
  proyecto llevan «Read the code» / «Ver el código» a `github.com/kmortizva-data/fuelle`.
- `.claude/` en `.gitignore`: hay `.nojekyll`, así que Pages publicaría cualquier carpeta
  con punto. Ahí vive la configuración `portafolio` del panel de vista previa.
- Verificado sirviendo el sitio en local: 2.059 enlaces resueltos en 213 páginas, la perilla
  del módulo 24 moviéndose desde el origen del portafolio, los ficheros del motor, las
  muestras y las licencias en 200, y 375 px sin desbordes en la portada y en las dos páginas
  del proyecto. **La consulta viva no se puede probar en el panel** (el motor no arranca
  ahí): se prueba en Chrome sobre el sitio publicado.

## El panel de Fuelle en la ficha (2026-09-19)

- **Segundo botón opcional en la página de proyecto**: `panel_href` (a nivel de proyecto, con
  `en` y `es`) y `panel_label` en cada idioma. Si existe, va **primero y sólido**, y el de abrir
  el proyecto pasa a `cta-quiet`: la ficha es para quien no va a leer 31 módulos, y esa puerta
  es el panel. Solo lo usa Fuelle (`fuelle/curso/panel.html` y `panel.en.html`).
- **Fallo que estaba publicado, arreglado**: en la fila de enlaces de la página de proyecto,
  `.assay-links a` pisaba el color de `.cta`, así que el botón sólido salía con **texto claro
  sobre amarillo** y el borde inferior del tinte del proyecto. Afectaba a **8 páginas**: Sílice,
  Concentra, Geoestadística y Fuelle en los dos idiomas (Froth no lleva botón sólido). Arreglado
  con reglas más específicas en `templates/style.css`, al final del bloque del botón.
- **La ficha de Fuelle** dice ahora «30 de 31 módulos en español y 28 en inglés, con el panel»,
  su último párrafo ya no anuncia como pendientes la orquestación ni el panel, y la captura del
  índice inglés enseña la puerta al panel.
- **Publicado el 2026-09-20** (commit 9f4e253). Comprobado en vivo: la ficha enseña sus tres
  enlaces, el índice del curso su puerta al panel, y el JSON del panel llega comprimido a 26,5 KB.
- **Probar el panel desde este servidor local no funciona bien**: `python -m http.server` tarda
  unos 19 s o corta la conexión al servir el JSON del panel (285 KB) recién escrito, que es el
  escáner de esta máquina. La copia de `fuelle/` es **idéntica byte a byte** a `Fuelle/out` y
  `Fuelle/assets` (comprobado por hash), así que se prueba en Fuelle con su `serve.py`, que
  comprime y cachea. En GitHub Pages no pasa.

## Fuelle entero, y una fuga que llevaba tiempo publicada (2026-09-20)

- **La ficha dice ahora 31 de 31 en los dos idiomas**, con el panel y el folio. Entran las tres
  páginas inglesas que faltaban (29, 30 y 31) y cambian las de su alrededor, porque su enlace de
  idioma ya encuentra una gemela que existe. La captura de la ficha se rehizo: contaba 28 de 31.
- **Nueve informes de Concentra publicaban la ruta de esta máquina.** En
  `concentra/projects/curso{2,4,5}/*/04_reports/model_results.json`, la clave `source_csv` llevaba
  la ruta absoluta del CSV de origen, carpeta de usuario incluida. Vivía en `origin/master` desde
  el commit ff3ec74, o sea servida.
  - **El arreglo va en el origen**, `Portafolio/Concentra`: `projects/common.py` guarda ahora solo
    el nombre del fichero, y los nueve informes ya escritos quedaron reescritos. Tocar solo las
    copias del sitio no habría servido, y además **el copiador bajo demanda salta un fichero que
    ya existe**, así que las copias viejas se borraron para que volviera a traerlas limpias.
  - **El historial se reescribió el 2026-09-20**, con el sí de Kevin. La ruta vivía en 9 blobs
    que entraron en un solo commit (`ff3ec74`) y no se tocaron hasta ese día, así que el arreglo
    fue quirúrgico: `git filter-branch --index-filter` cambiando esos nueve por su versión limpia
    sobre `ff3ec74~1..HEAD`, **38 commits rehechos y 8 intactos**. `--prune-empty` se llevó el
    commit que los arreglaba, que en el historial nuevo ya no arregla nada.
    - **La prueba de que solo se tocó el pasado:** el árbol de HEAD antes y después es el mismo
      objeto, `966ef416`, y `git diff` contra el respaldo no da una sola línea. La web se
      reconstruye byte a byte igual.
    - **Lo que no se puede prometer:** GitHub guarda un tiempo los objetos que dejan de ser
      alcanzables. Quien tenga el identificador exacto de un commit viejo puede alcanzarlo hasta
      que GitHub recoja la basura. Para cerrarlo del todo hay que abrir un ticket a su soporte, y
      eso es cosa de Kevin.
  - **`src/check_history.py`, la guarda que no existía.** Es la de Fuelle traída y ajustada a lo
    que este repositorio guarda de verdad: **50 MB** en vez de 10, porque el motor SQL es un wasm
    de 34,25 MB que tiene que estar; las carpetas que empiezan por guión bajo rechazadas por
    nombre (la segunda red tras el perfil de Chromium); y **dieciséis correos con nombre y
    apellido** en la lista de permitidos: el de contacto, el de la atribución, y los catorce de
    autores de librerías ajenas que viajan dentro de las licencias de DuckDB wasm y de Plotly.
    Uno nuevo hace fallar la puerta y se mira a mano, que es lo que se quiere.
- **El espejo se comprobó por huella**: los 73 ficheros de `Fuelle/out` son idénticos byte a byte
  en `fuelle/curso`. El único que no viaja es `prueba_visual.html`, que el build borra a propósito.

## Pase de movimiento: una gramática, un gesto por proyecto (2026-10-28)

Kevin: «se le puede meter más a la animación para que se vean más pulidos» y, a mitad,
«analiza cada proyecto por aparte… variar un poco para mostrar creatividad, sin que quede
raro, que es ingeniería». Lo que se midió antes de tocar nada: la portada tenía su
gramática de scroll y **las diez fichas de proyecto no tenían ni un `.reveal`** (llegaban
planas tras el telón), y el parallax de `theme.js` buscaba `.assay-shot img`, una clase
que desapareció con las tarjetas: dos meses de código muerto.

**Reglas que siguen mandando:** todo estado oculto va bajo `html.js` y dentro de
`prefers-reduced-motion: no-preference`; sin JS la página se lee entera y con movimiento
reducido nada se mueve. Solo `transform`, `opacity`, `clip-path` y `filter`: cero
desplazamiento de maqueta. Misma curva (easeOutCubic), mismas distancias (16/24/36 px).
Sin librerías nuevas. Los índices de escalonado los escribe `build.py` en el marcado
(`--i` en filas, párrafos, chips, cifras y streams; `--d` en los puntos del hero; `--w`
en las palabras) y el CSS declara su valor por defecto.

### Inventario de movimiento

| Pieza | Gesto | Dónde |
|---|---|---|
| Telón | Sube al llegar (0,5 s), baja al salir (0,3 s), **filo de 2 px en amarillo** en el borde que se mueve | `.curtain::after` |
| Cabecera | Logo gira 90°; el subrayado de los enlaces **se dibuja desde la izquierda** (0,3 s) | `.masthead nav a::after` |
| Hero | Eyebrow entra primero; titular palabra a palabra (45 ms); **los 16 puntos caen uno a uno** (40 ms, desde 0,5 s, con leve rebote) y **la curva espera 1,2 s** para ajustarse sobre ellos (medir primero, modelar después); lede, meta y botones detrás | `.hero > .eyebrow`, `.hero-dot`, `.hero-curve` con `animation-delay` + `backwards` |
| Marquee | 42 s lineal, **se pausa con el cursor encima** | `.marquee:hover` |
| h2 de sección | **Palabra a palabra**, con el mismo `split_words()` del hero, disparado por su `.reveal` | `html.js .reveal .split` |
| Cifras | Las tres celdas escalonadas (80 ms) y **el valor sube dentro de un recorte**; sin contadores («1st» y «EMJM» no son números) | `.marks > div`, `.mark-value > span` |
| Credenciales | Escalonadas 80 ms (ya estaba) | `.creds li` |
| Índice | Filas escalonadas 60 ms; nombre, frase, cifra y área entran 0,1 s después del número; **la flecha ↗ se mueve** en hover | `.index-row`, `.index-arrow` |
| Panel | La captura entrante **asienta desde 1,05** además del fundido; sigue al cursor ±6 px | `.index-pane` |
| Contacto | **La dirección se subraya sola** de izquierda a derecha al entrar; «Copied» da un pulso | `.contact-address::after`, `confirm-pulse` |
| Botones | `.cta:active` escala 0,98; flechas de `.assay-links` se desplazan 3 px | final de `style.css` |
| **Ficha: llegada** | Una vez al cargar: volver (0,05 s) → estado (0,15 s) → **título palabra a palabra** (0,25 s + 45 ms) → tagline (0,55 s) → **captura** (0,5 s, 0,8 s). Termina hacia 1,3 s, como el hero | `article.arrival`, `.arrival .figure` |
| **Ficha: al hacer scroll** | Bloque «Measured»: las tres filas escalonadas, **la regla tintada se dibuja** (`::before`, 0,8 s) y la cita sube después; cada párrafo de la prosa es `.reveal` (escalonado hasta el 5.º); chips 30 ms; fila de enlaces | `.assay-solo.reveal`, `.prose > p.reveal`, `.stack.reveal` |
| Ficha: captura | **Parallax** ±14 px al hacer scroll (el código muerto, retargeteado a `.figure-shot img`); la imagen vive en `.figure-shot` con borde y recorte propios | `theme.js`, `.figure-shot` |

### El gesto de cada proyecto (sale de su tema, no de un menú de efectos)

| Proyecto | Gesto | Por qué |
|---|---|---|
| Froth (`amber`) | La captura **sube desde abajo**; los chips **flotan desigual** (los impares más tarde y desde más abajo) y en hover suben 2 px | Burbujas de flotación: nunca llegan a la superficie en fila |
| Sílice (`iron`) | La captura **se dibuja de izquierda a derecha**; la regla del «Measured» se traza **a ritmo constante** | Una serie de tiempo: la traza del gráfico |
| Concentra (`mint`) | La captura **se desenrolla desde arriba** (el barrido por defecto); los chips **se reparten como fichas**, desde la izquierda con 3° de giro que se endereza | Apuntes: hojas y fichas |
| Oro bajo el ruido (`gold`) | La captura **enfoca**: de borrosa (14 px) y opaca a nítida; el variograma ya se dibujaba solo | La señal saliendo del ruido |
| Fuelle (`air`) | La captura **se infla** (de 0,96 a 1); el estado lleva **un punto vivo que respira** cada 2,4 s | Fuelle de aire y sala de control con señal en vivo |

Cada gesto vive en su propio bloque al final de `templates/style.css`, bajo «One gesture per
project»: se quita uno sin tocar el resto.

### Guardas y lecciones

- `check_site.py` → `check_motion()` exige ahora **al menos 10 `.reveal` y 1 `.split` en
  cada portada y 4 + 1 en cada ficha**: una ficha no vuelve a quedarse plana sin que la
  puerta lo diga.
- **Fallo cazado antes de publicar:** los barridos por proyecto tenían la misma
  especificidad que la liberación genérica (`html.js.ready .arrival .figure`) y, por ir
  después, ganaban con la página ya lista: Froth y Sílice habrían quedado con la captura
  recortada. Se restableció la liberación después del bloque por proyecto. Y el hover de
  los chips de Froth necesitaba `html.js … .reveal.in li:hover` para ganar al estado
  posado. Regla: cada vez que un gesto se escribe con `[data-accent]`, comprobar quién
  gana en el estado final.
- **El panel de esta herramienta congela también las transiciones** (ni `ready` ni los
  reveals llegan). Se verifica forzando el estado final por JS con un `<style>` que anula
  `transition` y `animation`, añadiendo `ready` e `in`, y leyendo `opacity`, `transform`,
  `clip-path` y `filter` de todo `main *`. El estado inicial (oculto) sí se lee tal cual.
- **El `http.server` resetea conexiones**: una recarga puede llegar sin hoja de estilos
  (`ERR_CONNECTION_RESET`, h2 a 24 px). Comprobar `document.styleSheets.length` antes de
  medir nada.
- Píxeles de estado final: `shots_final.py` (scratch) con `--force-prefers-reduced-motion`
  sobre `file://` a 1440×2200; la portada, Froth, Sílice, Geoestadística, Fuelle y
  Concentra (es) salen completas y con la misma maqueta. 375 px: `scrollWidth` 375 en
  portada y ficha, nada oculto.
- **Pendiente de Kevin:** ver el movimiento en su navegador (`Portafolio.bat`) y dar el
  veredicto gesto a gesto; el push a `master` publica.

## Republicación de los tres cursos (2026-11-06)

Kevin: «Sí, publica», tras las fases 1 a 5 de Sílice y la fase 1 de Concentra y de Fuelle
(lo publicado y falso). Commit `ecc3c32` (era `1f39d09` antes de la reescritura del 2026-11-26).

**El espejo no era espejo, y se arregló en `build.py`:**
- `copytree` copiaba encima del espejo viejo, así que toda figura con huella cambiada se
  quedaba publicada para siempre: **104 huérfanas** (98 de Sílice, 6 de Concentra).
- El copiador bajo demanda de Concentra salta lo que ya existe, así que **22 informes
  corregidos en el origen nunca llegaban**, entre ellos los resúmenes ejecutivos con el 233.
- Ahora cada destino de `EMBEDDED` y `concentra/projects` se vacían antes de copiar.
  Verificado: los 83 ficheros de material vuelven, idénticos a su origen.

## Decisiones de Kevin cerradas (2026-08-23)

- **Contacto sin formulario**: «solo mándalos al final, que está mi email y LinkedIn».
  Se eliminó la ranura `form_endpoint` y todo el código del formulario.
- **El mark de Froth («44 subtopics, named and bridged») queda confirmado.**
- **Geoestadística sin repo público**: el botón «Read the code» no se imprime y no se
  propone más.
- **bg-remover sigue oculto y sin recordatorio**: se borró la tarea programada de cada
  8 días. Republicarlo es decisión suya, cuando lo arregle.

## Lecciones de verificación

- La portada usa telón + `reveal` por IntersectionObserver + Lenis: **Chrome headless
  normal la fotografía negra**. Capturar con `--force-prefers-reduced-motion` (el sitio
  respeta la preferencia y pinta el estado final) y desde `file://` (sin servidor).
- El panel del navegador de esta herramienta no compone frames: sirve para **DOM y medidas
  por JS**, no para píxeles. Las animaciones solo las ve Kevin en su navegador.
- Chrome headless con `--window-size=414,…` maqueta a su ancho mínimo (~500 px) y recorta:
  los «desbordamientos» móviles que enseña son falsos; el móvil se mide con
  `resize_window` + `scrollWidth`.
- El `http.server` del panel sirve `theme.js` desde caché aunque cambie en disco: por eso
  los assets llevan huella de contenido en la URL (`?v=hash`), que además evita que un
  visitante de GitHub Pages se quede con el JS viejo tras un despliegue.
- Ríos en texto justificado: medir con el script de estiramiento de espacios (espacio
  natural ≈ 4,5 px a 16,5 px de fuente; río = línea con hueco medio > 1,5×).

## Pendientes fuera de esta ronda

- ✅ **Sílice en inglés** (2026-08-22): 14 módulos + portada como gemelas `.en.html`, con
  interruptor de idioma en cada página y puerta de paridad de cifras. El botón de la
  portada abre la edición del idioma del lector.
- ✅ **Concentra en inglés** (2026-08-23): 42 gemelas (5 portadas, 25 módulos, 12 casos)
  con la misma receta; cáscara `index.en.html` con árbol, buscador y migas en inglés, y
  un interruptor en cada página que conserva la ruta (`../index.en.html#<slug>/<stem>`,
  `target="_top"` porque las páginas viven en un iframe). El botón de la portada abre la
  edición del idioma del lector. **Los tres cursos publicados son ahora bilingües.**
- Retomar la captura de bg-remover cuando Kevin lo arregle y decida mostrarlo.

## Oro bajo el ruido, retirado (2026-11-05)

- Kevin lo quitó del portafolio: el CSV y el cuaderno del kriging se perdieron, solo
  quedaban capturas de las figuras del informe, y la auditoría visual encontró las
  varianzas del kriging incompatibles con el variograma declarado. «No vale la pena».
- Cómo: `"hidden": true` con `hidden_reason` en `site.json` (el texto se conserva, mismo
  patrón que el proyecto retirado el 2026-08-21); fuera de `EMBEDDED` en `build.py` y de
  `shoot.py`; borrados `geostat/`, `work/geostat.html`, `es/proyectos/geostat.html` y las
  dos capturas. La portada se renumera sola (cuatro proyectos). El aviso de capturas
  ausentes ya ignora los proyectos ocultos.
- Lo que queda sin uso: el acento `gold` en el CSS y su par de contraste en
  `check_site.py`, y la regla del variograma levantado (`inline_figure`). Inofensivo.
- La carpeta `Geoestadistica/` sigue en disco con su git local, sin tocar.
- **Deploy colgado (2026-11-05)**: el deploy de `9079fcc` (era `cd61c65`) se quedó «in progress» en GitHub
  («Timeout reached») y rechazó todos los siguientes («Please cancel … first»). Ni los
  commits vacíos ni re-run lo soltaron. Lo que funcionó: Settings → Pages → rama `None` →
  Save, y de vuelta a `master` / `(root)` → Save. El sitio cae un minuto; HTTPS se conserva.
  Ojo: sondear la API anónima de Actions cada 15 s agota el límite (60/h); vigilar la web.

## Segunda reescritura del historial (2026-11-26)

Kevin pidió bajar una página personal que vivía en una subcarpeta de este repositorio y que no
era parte del portafolio, y después, con su sí explícito, borrarla también del historial.

- **Qué se hizo:** `git filter-branch --index-filter` quitando esa carpeta sobre
  `c744927..master`, con un `--commit-filter` que salta solo los cuatro commits que no tocaban
  otra cosa. **No se usó `--prune-empty`** porque se habría llevado también los dos commits
  vacíos de «Redeploy» del 2026-11-05, que no tenían nada que ver. De 61 commits quedaron 57;
  `c744927` y todo lo anterior no se movió.
- **La prueba:** el árbol de HEAD es el mismo objeto antes y después (`ce6c61cd`), y cada uno de
  los ocho commits rehechos conserva autor, fechas, mensaje y árbol (menos la carpeta).
- **Los identificadores cambiaron** desde el 2026-10-28. Viejo → nuevo: `76d19bb` → `15d4c18`,
  `2959d95` → `a04e6ad`, `cd61c65` → `9079fcc`, `d38128d` → `9641e24`, `468dea5` → `cc6424c`,
  `f742f74` → `78ba7b3`, `1f39d09` → `ecc3c32`, `31636e5` → `68dc689`.
- **Lo que sigue igual que la primera vez:** GitHub guarda un tiempo los commits que dejan de
  ser alcanzables. Cerrarlo del todo pide un ticket a su soporte, y eso es cosa de Kevin.
- **Regla que deja:** este repositorio es público y solo lleva el portafolio. Una página
  personal, aunque tenga clave, no se publica desde aquí.
