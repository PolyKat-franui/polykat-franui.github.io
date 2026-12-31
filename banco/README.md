# Banco de palabras

| Archivo | Qué es |
|---|---|
| `banco_palabras_ingles.tsv` | Banco original de Francisca (4.996 filas, **cerrado**: no agregar ni quitar; el 2026-10-31 Francisca quitó 4 expresiones universales: *oh, oh dear, wow, hooray*; el 2026-12-31 aprobó corregir la escritura de en4609: *unlikey* → *unlikely*). |
| `conceptos.tsv` | El mismo banco con un `id` estable por fila (`en0001` … `en5000`, con 4 ids sin usar: en2043, en3062, en3063, en4952). |
| `traducciones/<idioma>.tsv` | Una fila por concepto traducido: `id, texto, ipa, estado, fuente`. |

- `estado`: `borrador` (sin revisar) o `revisada` (confirmada por una persona).
  La app muestra "Traducción en revisión" en los borradores.
- `fuente`: de dónde salió (`ia`, `wiktionary`, `deepl`, `manual`…).
- Sustantivos con artículo (`el agua`, `der Kaffee`) para aprender el género.
- Palabras con dos usos (`sustantivo|verbo`) se traducen como `la respuesta / responder`.
- Inglés (`en.tsv`) = las palabras del banco, todas `revisada`.

## Cómo trabajar

1. Edita el TSV (Excel, Google Sheets o un editor de texto; guarda como TSV UTF-8).
2. `npm run build` → valida y genera `app/data/banco/*.json`.
3. `npm test` → comprueba que todo sigue bien.
4. Commit.

Para revisar una traducción: cambia `borrador` por `revisada` en su fila.

## Agregar un idioma

1. Crea `traducciones/<código>.tsv` con el mismo encabezado.
2. Agrégalo en `app/data/idiomas.json` (`disponible`, `nuevo` o `proximamente`).
3. Si también será idioma de la interfaz: agrega su bloque en `app/js/i18n.js`.

## Si cambia el banco de inglés

`node scripts/importar-banco-ingles.mjs banco/banco_palabras_ingles.tsv`
conserva los `id` existentes (misma palabra + tipo), así no se pierden traducciones ni progreso.

## Oraciones de ejemplo

`ejemplos/<código>.tsv` (columnas `id`, `ejemplo`, `nota`, `estado`, `fuente`):

- `ejemplo`: oración corta; la palabra de la tarjeta va entre `*asteriscos*` una vez.
- `nota`: solo en idiomas nativos, aclara una confusión de la palabra en inglés
  (p. ej. *account* vs *bill*). Se abre tocando «💡 Ojo con esta palabra».
- Todo lo generado con IA va como `borrador`.

`npm run build` crea `app/data/banco/ej-<código>.json`.

## Repaso de traducciones por lotes

Un segundo repaso con IA, de 500 en 500, empezando por las palabras más usadas (`rango_1000`).
Busca sentidos que faltan, falsos amigos, género y registro. **Todo sigue como `borrador`**:
el repaso no reemplaza a una persona nativa.

| Lote | Palabras | Cambios (antes → después) |
|---|---|---|
| 1 (2026-12-25) | `rango_1000` 1 a 500 | `repasos/lote-01.tsv` |
| 2 (2026-12-25) | `rango_1000` 501 a 1.000 (498 palabras) | `repasos/lote-02.tsv` |
| 3 (2026-12-25) | Sin `rango_1000`, por nivel y luego por `id`: 202 de Pre-A1 y 298 de A1 | `repasos/lote-03.tsv` |
| 4 (2026-12-26) | Lo que sigue: 29 de A1 y 471 de A2 (hasta el `id` en2830) | `repasos/lote-04.tsv` |
| 5 (2026-12-29) | Lo que sigue: 271 de A2 y 229 de B1 (hasta el `id` en0648) | `repasos/lote-05.tsv` |
| 6 (2026-12-29) | Lo que sigue: 500 de B1 (hasta el `id` en2365) | `repasos/lote-06.tsv` |
| 7 (2026-12-29) | Lo que sigue: 500 de B1 (hasta el `id` en3953) | `repasos/lote-07.tsv` |
| 8 (2026-12-31) | Lo que sigue: 277 de B1 (con eso B1 queda completo) y 223 sin nivel (hasta el `id` en0906) | `repasos/lote-08.tsv` |
| 9 (2026-12-31) | Lo que sigue: 500 sin nivel (hasta el `id` en3039) | `repasos/lote-09.tsv` |
| 10 (2026-12-31) | Las últimas 498 sin nivel (hasta el `id` en4998) | `repasos/lote-10.tsv` |

Con el lote 10 quedaron repasadas las 4.996 palabras. Falta que una persona nativa revise cada idioma.

- Una misma traducción no se repite por cada tipo gramatical (`dónde / donde`, no 4 veces).
- «,» separa opciones del mismo uso; « / » separa usos distintos.
- Primero va el sentido del **tema** de la palabra (p. ej. *set*, en ejercicio: `la serie, el conjunto`).

## Estado (2026-10-14)

- Inglés, español, portugués, francés, italiano y alemán: 4.996 / 4.996 (traducciones en `borrador`).
- Ejemplos: las 1.000 palabras más usadas en los 6 idiomas, en `borrador`.
