# iTura studio — Landing page

Sitio estático de **iTura studio**, estudio de arquitectura e interiorismo.
HTML, CSS y JavaScript sin framework ni paso de build. Tipografía Jost (Google Fonts, pesos 300, 400 y 500).
No tiene dependencias.

## Ver en local

```bash
cd "/Users/jvasquez/Desktop/Landings Page/itura.studio/web_page"
python3 -m http.server 8000
```

Después abre <http://localhost:8000>. También se puede abrir `index.html` directamente, pero con el servidor
el manifest y las rutas se comportan igual que en producción.

## Estructura de la página

La línea gráfica sigue las piezas de lanzamiento en redes: fondos carbón, etiqueta en latón con contador
(«01 / 06»), titulares Jost Light con un filete corto de latón y la franja de pórticos como cierre.

| # | Sección | ID | Fondo |
|---|---|---|---|
| — | Hero (apertura tipográfica que da paso a los proyectos) | `#hero` | carbón |
| 01 | Proyectos realizados (foco central) | `#portafolio` | carbón |
| 02 | Sobre nosotros: texto del estudio, «lo que no cambia», visión y misión | `#sobre-mi` | marfil |
| 03 | Arquitecta principal | `#arquitecta` | travertino |
| 04 | Valores | `#valores` | carbón |
| 05 | Cómo trabajamos | `#proceso` | marfil |
| 06 | Habla sobre tu proyecto (formulario) | `#contacto` | carbón |

## Estructura de archivos

```
web_page/
├── index.html
├── manifest.webmanifest · robots.txt · sitemap.xml
├── components/          nav · hero · portfolio (proyectos) · about · architect · values · process · contact · footer (.css)
└── assets/
    ├── css/             variables.css (tokens de marca) · styles.css (base, temas, cabecera de sección, botones, animaciones)
    ├── js/main.js       navegación, sección activa, animaciones, antes/después, filtro, formulario y CONFIG
    └── images/
        ├── brand/       logos/ · favicon/ · iconos/ · patrones/ · og-image-1200x630.png
        ├── portfolio/   fotos de proyectos: proyecto-NN-slug-{antes|despues}[-ancho].{webp,jpg}
        └── estudio/     foto oficial de la arquitecta
```

Todas las rutas son relativas a `web_page/`. Los archivos de marca se copiaron desde `brand-web/` del kit y las
fotos desde `publicacion-rebranding/proyectos/`; el sitio no apunta a ninguna carpeta exterior.

## Formulario (Formspree)

**Estado (6 nov 2026):** activo con el endpoint `https://formspree.io/f/xqppoavv`
(`CONFIG.formspreeId: 'xqppoavv'` en `assets/js/main.js`). Faltan los pasos 4 y 5.

Si `CONFIG.formspreeId` vuelve a `null`, el formulario sigue validando los datos y, al enviar, muestra un aviso
con un enlace `mailto:info@itura.studio` que ya lleva el asunto y el mensaje escritos. El envío nunca falla en silencio.

Pasos de activación:

1. ✔ En Formspree, crear un formulario nuevo llamado **"iTura studio · Contacto"** con destino **info@itura.studio**.
2. Confirmar el correo de verificación que llega a esa bandeja (si no se hizo al crear el formulario).
3. ✔ Pegar el ID en `CONFIG.formspreeId`. El ID es la parte final del endpoint `https://formspree.io/f/<ID>`.
4. Hacer un envío de prueba y comprobar que llega a info@itura.studio con el asunto
   "Nuevo contacto web · iTura studio".
5. Desactivar el formulario viejo **'mrevpogj'**, que envía al correo anterior.

Qué recibe Formspree en cada envío: `name`, `email`, `areaCode`, `phone`, `subject`, `message`, `captchaSlider`,
`_subject` ("Nuevo contacto web · iTura studio"), `_replyto` (el email de quien escribe) y `_gotcha`
(campo trampa oculto: si llega relleno, Formspree descarta el mensaje).

Lógica que se conserva del sitio anterior: validación de cada campo al salir de él, captcha deslizante hasta 100,
espera máxima de 10 s por intento con 1 reintento ante errores de red o 5xx, y mensajes de envío correcto o con error.
`CONFIG` mantiene también las alternativas EmailJS y API propia, vacías. El SDK de EmailJS no se carga:
si algún día se usa, hay que añadir su `<script>` antes de `main.js`.

## Dominio

Confirmado: **itura.studio** (registrado en GoDaddy; el correo info@itura.studio está en Google Workspace).
El sitio lo usa en cinco lugares: `canonical`, `og:url` y `og:image` en `index.html`, `robots.txt` y `sitemap.xml`:

```bash
grep -rn "https://itura.studio" index.html robots.txt sitemap.xml
```

El manual de marca v4 escribe `iturastudio.com` (págs. 28, 29, 31, 33, 36, 40 y 44): conviene corregirlo a `itura.studio`.

## Imágenes

- Solo fotos reales del estudio. Nada de bancos de imágenes.
- Cada imagen se sirve con `<picture>`: WebP y JPG de respaldo, `srcset`, `width` y `height` declarados y
  carga diferida salvo en el primer proyecto (el que se ve al abrir la página).
- **Proyectos:** se muestran las piezas de presentación del diseñador tal cual (`publicacion-rebranding/proyectos/`),
  completas y sin recortes, con su logo, antes y después, título y claves. El sitio solo añade el número y el
  nombre del proyecto debajo de cada pieza.
- Como el texto de cada pieza va dentro de la imagen, su texto alternativo lo repite completo (título, descripción
  y claves) para lectores de pantalla y buscadores.
- Las piezas miden 1170–1254 px de ancho. Si el diseñador las exporta a 2400 px con el mismo nombre, se ven más
  nítidas en pantallas retina sin tocar el código (regenera las variantes con los comandos de abajo).

### Añadir un proyecto

Los proyectos forman un carrusel: cada uno es un `<figure class="project">` dentro de `#js-projects`.
El contador («01 / 03») y las flechas se ajustan solos al número de piezas.

1. **Pieza.** Pide al diseñador la pieza de presentación del proyecto (mismo formato que las actuales).
   Nómbrala `proyecto-NN-slug.jpg` (por ejemplo `proyecto-04-cocina.jpg`), cópiala en `assets/images/portfolio/`
   y genera las variantes (en macOS, `cwebp` vía Homebrew):
   ```bash
   f=proyecto-NN-slug
   cwebp -q 82 -m 6 -metadata none "$f.jpg" -o "$f.webp"
   for w in 800 480; do
     cwebp -q 82 -m 6 -metadata none -resize $w 0 "$f.jpg" -o "$f-$w.webp"
     sips --resampleWidth $w "$f.jpg" --out "$f-$w.jpg"
   done
   ```
2. **Bloque.** En `index.html`, copia el bloque `PROYECTO 02` completo (`<figure class="project">…</figure>`)
   y cambia `id="proyecto-NN"`, las rutas y el ancho real en `srcset`, `width`/`height` (medidas reales de la pieza),
   el texto alternativo (con el texto que lleva la pieza) y el número y nombre de `.project__caption`.
3. **Orden.** El orden en el HTML es el orden del carrusel; el primero es el que se ve al abrir la página.

No enlaces imágenes que todavía no existen.

## Marca aplicada

- Nombre siempre **iTura studio**. Nunca va en mayúsculas por CSS: el copyright no usa `text-transform`.
- Logos: solo los SVG maestros. Horizontal marfil en la cabecera (fondo carbón) y wordmark marfil-latón en el pie.
  La cabecera mide lo justo para respetar el área de protección (altura de la "x"), con 122 px de dibujo
  en móvil y 134 px en escritorio (mínimo: 120 px).
- Color: `assets/css/variables.css` empieza con `brand-web/tokens/tokens.css` sin cambios.
  El latón solo es texto sobre carbón (6,6 : 1); sobre claro solo aparece como detalle (cuadrado, filete).
  Sin degradados ni sombras.
- Tipografía: display 44–72 px Light, H2 32/40 Light, texto 17/28 Light, etiquetas 12 px Medium en mayúsculas con 0,3 em.
- Retícula de 12 columnas, contenedor de 1200 px y separación de 24 px. Sin esquinas redondeadas en los
  elementos del sitio (flechas del carrusel, botones, tirador del captcha). Las piezas de proyecto se respetan
  tal cual las diseñó el diseñador.
- Patrón de pórticos: solo en la franja del pie (`portico-franja_laton.svg`).

## Animaciones

Todas respetan `prefers-reduced-motion`: con movimiento reducido, el contenido aparece directamente.

- Entrada del hero: el título sube línea a línea, el filete de latón se dibuja y el resto aparece en cascada.
- Aparición al hacer scroll (`reveal`, `reveal-up`, `reveal-left`, `reveal-right`),
  además de `reveal-media` (cortina en fotos) y `reveal-wipe` (barrido de la franja de pórticos).
- Proyectos: carrusel con desplazamiento suave, encaje pieza a pieza (también al deslizar con el dedo o con
  las flechas del teclado) y cortina de entrada en cada pieza.
- Filetes de latón en los valores y conectores del proceso que se dibujan al aparecer.
- Botones con relleno que sube desde la base, subrayado de latón en la navegación y sección activa marcada al hacer scroll.
- Menú móvil: panel lateral con velo carbón al 50 % y enlaces escalonados.

Si no hay JavaScript, nada queda oculto: las animaciones de aparición solo actúan cuando `<html>` tiene la clase `js`,
y el carrusel se puede deslizar igual (las flechas y el contador solo aparecen con JavaScript).

## Publicación

Al subirlo a un hosting conviene activar compresión (gzip o brotli) y cabeceras de caché para `assets/`.
Lighthouse no puede medirlas con el servidor local.

## Pendientes

- **Formspree**: envío de prueba con el formulario nuevo (`xqppoavv`) y desactivar el viejo `'mrevpogj'` (ver "Formulario").
- **Manual de marca** (fuera del sitio): cambiar `iturastudio.com` por `itura.studio` en las págs. 28, 29, 31, 33, 36, 40 y 44.
- **Usuario de Instagram** `@itura.studio` sin confirmar (enlace en contacto y en el menú móvil).
- **Proyectos**: ciudad y año de los tres, si se quieren añadir al pie de cada pieza.
- **Piezas y fotos en alta resolución** (2400 px) de los proyectos y de la arquitecta.
- **Presentación de la arquitecta**: los dos párrafos vienen del texto del sitio anterior, con el nombre actualizado.
- **Textos del proceso**: las frases de cada paso son ejemplos de tono del manual (pág. 11); falta confirmarlas.
