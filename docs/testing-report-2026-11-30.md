# Testing report: solo Finns, sin Chill Out — 30/11/2026

## Comandos y resultado

| Paso | Comando | Resultado |
|---|---|---|
| Estático | no aplica: el repo no tiene typecheck ni lint | sin gate |
| Unitarios | no aplica: el repo no tiene tests | sin gate |
| Build | `VITE_BASE=/ npm run build` | OK, compila en 1,1 s |
| Restos en el código | `grep -rIil chill src index.html README.md package*.json vite.config.js` | 0 archivos |
| Restos en lo publicado | `grep -rIil chill dist` | 0 archivos |

## Recorrido en navegador (http://localhost:5199)

Antes del cambio (rojo, rama `master`): título "Chill Out · Rio Beach Club by Finns", 12
apariciones de "Chill Out" en el HTML y 4 imágenes con Chill Out en el texto alternativo.

Después del cambio, a 1440×900 y a 375×812:

| Elemento | Qué pasó |
|---|---|
| Título de la pestaña | "Finns · Rio Beach Club" |
| Ícono de la pestaña | `favicon.png` (F de Finns), carga |
| Logo del hero, escritorio | Finns negro, 300×100, sin deformar |
| Logo del hero, celular | Finns blanco, 230×77, sin deformar |
| Botón "Gastronomia Internacional" del hero | baja a Destaques y deja activa esa pestaña |
| Botón "Sushi" del hero | baja a Destaques y deja activa la pestaña Sushi |
| Pestañas de Destaques | dicen "Gastronomia Internacional" y "Sushi", sin marca delante |
| Pestañas de la carta | cambian de carta, las dos cargan platos |
| Buscador de la carta con "finns" | aparecen Finns Sando, Nacho Finns, Hot Finns, Combinado Finns |
| Logo del header al bajar | Finns, aparece cuando el header toma fondo |
| Pin del mapa | "FINNS" |
| Pie | logo Finns 143×48 en celular (antes se estiraba a 335×48), "© 2026 Finns Rio Beach Club" |
| Apariciones de "chill" en el HTML final | 0 |
| Imágenes rotas | 0 |
| Scroll horizontal | no hay, ni en escritorio ni en celular |
| Consola | sin errores de la página (solo avisos de recarga en caliente de Vite mientras editaba) |

## Criterios de aceptación

| Criterio | Evidencia | Estado |
|---|---|---|
| No queda ninguna mención ni logo de Chill Out en el sitio | grep sobre `dist` y conteo en el HTML: 0 | VERDE |
| Quedan las dos cartas | las dos pestañas cargan y los botones del hero llevan a cada una | VERDE |
| La marca visible es Finns | logo en hero, header y pie; título, mapa y copyright | VERDE |

## Pendientes / riesgos

- Los cuatro platos renombrados a Finns son una propuesta: falta que el cliente confirme.
- El logo sale recortado del logo doble oficial; no hay versión vectorial.
- El WhatsApp de "Como chegar" sigue siendo un número de relleno. No se tocó.
- Falta repetir el recorrido en producción después del deploy.

## Veredicto: VERDE
