# Finns Rio Beach Club

Sitio de una sola página con la carta digital de Finns Rio Beach Club (Copacabana, Río de
Janeiro). Cliente de Albor Studio. En producción: https://finnsrio.com (los QR de las mesas
apuntan ahí).

## Stack

- React 18 + Vite 5, Tailwind CSS v4 (por PostCSS), íconos de `lucide-react`. Sin router, sin
  backend, sin base de datos, sin variables de entorno.
- Hosting: **GitHub Pages**, no Vercel. Dominio propio `finnsrio.com` (`public/CNAME`).
- Repo: `juanchiansaldi/FINNSRIO` (público). El remoto local todavía dice `chillout-rio`:
  es el nombre viejo y GitHub redirige solo.

## Cómo se corre

```bash
npm ci
npm run dev            # http://localhost:5173/
VITE_BASE=/ npm run build   # deja el sitio en dist/
```

Deploy: `.github/workflows/deploy.yml` compila y publica en cada push a `master`. No hay
preview de ramas. Para ver si salió: `gh run list --repo juanchiansaldi/FINNSRIO --limit 3`.
La rama de producción es `master`. Todo cambio va en rama propia con PR.

## Arquitectura en 10 líneas

- **Todo el sitio es `src/App.jsx`** (unas 1.850 líneas): textos, carta, componentes y página.
- `i18n` (arriba del archivo): textos en `pt`, `es` y `en`. El idioma inicial es `pt`.
- `menu`: los platos. `kindOf()` decide a cuál de las dos cartas va cada uno según su
  categoría: `INT_CATEGORIES` es Gastronomia Internacional, `CATEGORIES` es Sushi.
- `activeMenu` (`'internacional'` o `'sushi'`) es la única fuente de verdad: mueve las pestañas
  de Destaques y las de la carta a la vez. Internacional es la carta por defecto.
- Fotos de platos: `DishImage` busca primero en `PHOTOS` (base64 dentro del JS, fotos viejas de
  sushi), después `public/photos/<id>.webp`, y si falla muestra un ícono.
- `public/`: logo (`finns-logo-white.png`, `finns-logo-black.png`), fondos del hero, favicon.
- `qr/`: los QR de `finnsrio.com` para imprimir. No se sirven en el sitio.

## Decisiones tomadas (y por qué)

- **Solo Finns (30/11/2026).** El sitio era "Chill Out · Rio Beach Club by Finns" con dos
  marcas. El cliente pidió sacar Chill Out entero y dejar Finns con las dos cartas. Se fue el
  logo doble, el logo de Chill Out, el favicon del pez y el pie, la bajada "Sushi Praiano" y
  las etiquetas de marca en las pestañas. No volver a nombrar Chill Out en ningún lado.
- **Carta de diciembre 2026 (7/12/2026).** El cliente mandó tres PDF (comida, bebidas y sushi) y se
  actualizó todo contra ellos: precios, porciones de sushi (niguiri y gunkan 8, sashimi 12, makis y
  hots 16), categoría nueva `barcas` (ids `B01`–`B03`) y `int_acai`. El açaí pasó de la carta de
  sushi a la internacional. Se dieron de baja los que el PDF ya no trae (sushi 006, 007, 009, 012,
  018, 035, 044; Açaí Baby; Croquete de Carne; Heineken; Whisky 12 anos; Pizza Calabresa c/ Catupiry).
  El PDF de sushi todavía dice "Chill Out": en el sitio esos platos siguen como Finns.
- **Fotos de los platos nuevos (7/12/2026): generadas con IA** en Gemini (cuenta de Google de Juan, gratis;
  Higgsfield estaba sin créditos), mismo estilo que el resto: mesa de madera oscura, luz cálida, 1:1,
  1024 px, webp. Son ilustrativas hasta que el cliente mande fotos reales.
- **`FILE_PHOTO` (en `DishImage`)**: ids de sushi (058, 060, 063) cuyo plato cambió; ahí el archivo de
  `public/photos` le gana a la foto vieja embebida en `PHOTOS`.
- **Los ids del sitio no siempre son el número del PDF** (ej. I054/I055 e I063/I064 están cruzados)
  porque las fotos van atadas al id. Para actualizar precios, guiarse por el nombre, no por el número.
- **Cuatro platos cambiaron de nombre** ese día porque llevaban la marca: Finns Sando (006),
  Nacho Finns (010), Hot Finns (050) y Combinado Finns (052). Los nombres los eligió Albor y
  quedaron a confirmar por el cliente.
- **El logo de Finns sale recortado del logo doble oficial**: no hay vectorial. Si el cliente
  manda uno mejor, se reemplazan los dos PNG de `public/` y listo.
- **El hero de escritorio siempre es claro**, aunque el tema sea oscuro: la foto de la playa
  es luminosa y lleva texto y logo negros. En celular la foto es oscura y lleva logo blanco.
- **El logo del header no se ve sobre el hero**: aparece cuando el header toma fondo. El hero
  ya muestra el logo grande y dos veces en la misma pantalla era redundante.
- **El horario mostrado es 11h a 00h todos los días** (`useLiveStatus` y `hoursWeek`).

## Trampas

- **Un `<img>` con `w-auto` dentro de un flex en columna se estira a lo ancho.** Le pasó al
  logo del pie en celular (30/11/2026). Lleva `self-start`.
- **El WhatsApp es de relleno**: `+55 21 99999-9999` en la sección "Como chegar". Falta el
  número real del cliente. <!-- FALTA: preguntarle a Juan -->
- **`App.jsx` pesa 1,5 MB** por las fotos en base64. No lo abras entero: buscá con grep y leé
  por rango de líneas. Para reemplazos sobre esas líneas largas, un script y no el editor.
- El comentario de `useLiveStatus` habla de otro horario (12 a 23): está viejo, manda el código.
- `public/README.txt` y varias fotos (`fotodark*`, `fotolight*`) quedaron sin uso.
- El bundle pasa de 1,6 MB y Vite avisa: es conocido, viene de las fotos embebidas.

## Base de datos

No tiene. La carta se edita en `src/App.jsx` y se publica con un push.

## Qué NO tocar

- `public/CNAME`: sin él se cae el dominio.
- `VITE_BASE: '/'` en el workflow: con dominio propio tiene que ser la raíz.
- Precios y descripciones de platos: solo con pedido del cliente.
- La carpeta de arriba (`~/Desktop/FINNS RIO/`) tiene material de imprenta fuera del repo.
  Varios archivos todavía llevan Chill Out (`CHILLOUT-*.pdf`, `qr-cards-4up-10x10.pdf`,
  `finns-print-10x8-black-bg.png`); las tarjetas QR solo Finns son `FINNS-qr-cards-*.pdf`.
