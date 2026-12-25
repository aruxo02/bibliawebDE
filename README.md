# Heilige Schrift — web de la app

Página de presentación, política de privacidad y ayuda de la app **Heilige Schrift** (la edición en alemán) para Android e iOS, para publicar con GitHub Pages:

- Presentación: https://aruxo02.github.io/bibliawebDE/
- Política de privacidad: https://aruxo02.github.io/bibliawebDE/privacy.html
- Ayuda (URL de asistencia): https://aruxo02.github.io/bibliawebDE/hilfe.html
- Ficha para las tiendas: https://aruxo02.github.io/bibliawebDE/tienda/

La web está en alemán. Sigue la misma estructura que [bibliawebIT](https://github.com/aruxo02/bibliawebIT), la de la app italiana.

## Qué hay

| Ruta | Contenido |
| --- | --- |
| `index.html` | Presentación de la app |
| `privacy.html` | Política de privacidad (la que piden Google Play y App Store) |
| `hilfe.html` | Preguntas frecuentes y contacto |
| `404.html` | Página de «no existe» |
| `tienda/` | Textos para copiar (`index.html` y `ficha.md`), respuestas a los cuestionarios, icono, gráfico destacado y capturas |
| `css/`, `fuentes/`, `img/` | Estilos, letras (Literata e Inter, licencia OFL) e imágenes |

Es HTML estático, sin dependencias ni compilación.

## Publicación

GitHub Pages publica sola la rama `main`, carpeta `/ (root)`: cada cambio que llega a `main` sale en la web en uno o dos minutos.

La app enlaza `https://aruxo02.github.io/bibliawebDE/privacy.html` (`PRIVACY_URL` en `app/config/apoyo.tsx`): el nombre del fichero y las mayúsculas de `bibliawebDE` no deben cambiar.

## Capturas

Hechas con la app en alemán (rama `claude/actualizar-4.4.4`), en su versión web, con Playwright: región **Alemania**, domingo **17 de enero de 2027** (II del Tiempo Ordinario), por la tarde, sin red.

| Carpeta | Tamaño | Ficheros |
| --- | --- | --- |
| `img/capturas/` | 430 × 932 (.webp) | las nueve |
| `tienda/google-play/capturas/` | 1080 × 1920 (.png) | las nueve (Google Play admite 8: deja fuera la última) |
| `tienda/app-store/iphone-6.9/` | 1290 × 2796 (.png) | las nueve |
| `tienda/app-store/ipad-13/` | 2064 × 2752 (.png) | las nueve |

Orden: `01-inicio`, `02-biblia` (Juan 1), `03-versiculo` (Jn 1,14), `04-laudes`, `05-lecturas`, `06-rosario`, `07-comparar` (Mt 4,18-22 y Mc 1,16-20), `08-mapa`, `09-utilidades`.

## Lo que no se anuncia

La app tiene oculto el Misal (`constants/hidden.ts`). «Erfahrungen» y «Vorschläge» salen desde la 4.4.4: están en la privacidad, la ayuda, la presentación y las respuestas de las tiendas.

El texto es la Biblia de Riessler (AT, 1924) y Allioli (deuterocanónicos y NT, 1914), de dominio público. Las Horas llevan salmos y lecturas de esa Biblia y un enlace al texto oficial: la web no promete el texto oficial.

## Pendiente

- Vídeo del servicio en primer plano (campana del silencio) para Google Play, grabado con la app en alemán.
- Suscripciones `unterstuetzung_monatlich_1`, `unterstuetzung_monatlich_2` y `unterstuetzung_monatlich_3` en las dos tiendas.
- Cuando la app esté publicada, cambiar en `index.html` los dos botones «Bald verfügbar» por los enlaces (hay un comentario encima).
- **Impressum:** confirmar si la web y las fichas necesitan aviso legal (en Alemania, Austria y Suiza suele exigirse a quien cobra); no se ha puesto ninguno porque pide datos postales del dueño.

Identificador de la app: `com.lopezotero.jerusalemerbibel`. Contacto: el que sale en el pie de la web.
