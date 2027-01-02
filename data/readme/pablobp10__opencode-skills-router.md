# opencode-skills-router

Plugin de [OpenCode](https://opencode.ai) **sin dependencias** que reduce el contexto que ocupan las skills en cada petición recortando sus descripciones a lo más discriminativo, sin quitar ninguna skill del listado.

## Por qué

El bloque `<available_skills>` se envía en cada petición. Con 679 skills ocupaba **390.333 caracteres (~97,6k tokens)**, de los que 323.278 eran descripciones. Recortarlas con criterio baja el coste sin perder la capacidad de invocar la skill correcta.

## Cómo funciona

Para cada descripción:

1. Se conserva la primera frase, acotada a `lead` caracteres (qué hace la skill).
2. Se añaden, una a una, las frases que más información nueva aportan, pesando cada término por su **IDF** en el corpus (las palabras raras discriminan; las comunes no).
3. Se corta al llegar a `cap` caracteres.

No modifica archivos: solo el texto enviado al modelo, en el hook `context`. Los nombres de las skills y sus cuerpos completos siguen disponibles igual.

Además incluye `lib/router.js` con la cascada de enrutado medida en `RESEARCH.md` (BM25 sobre lista corta → fusión RRF con un embedder estático int8 de 2 MB → rerank del top-20), lista para usar como librería sin dependencias.

## Instalación

```bash
npm install -g @pablobp10/opencode-skills-router
```

Añádelo a `plugins` en `opencode.json`:

```json
{ "plugins": ["@pablobp10/opencode-skills-router"] }
```

O con el gestor del Búnker:

```bash
labins --type npm @pablobp10/opencode-skills-router
```

## Configuración

| Variable | Por defecto | Efecto |
|---|---:|---|
| `SKILLS_ROUTER_RATIO` | 0.6 | K adaptativo: se muestran completas las skills con score ≥ ratio · máximo |
| `SKILLS_ROUTER_MAX_K` | 40 | Tope de descripciones completas |
| `SKILLS_ROUTER_MIN_K` | 3 | Mínimo de descripciones completas |
| `SKILLS_ROUTER_REST_CAP` | 60 | Longitud a la que se acorta el resto cuando hay consulta |
| `SKILLS_ROUTER_CAP` | 160 | Longitud máxima de cada descripción en el recorte estático |
| `SKILLS_ROUTER_LEAD` | 100 | Presupuesto de la primera frase |

Con el mensaje del usuario disponible en el hook, el plugin enruta: conserva todas las entradas y deja completas las top-K (medido: 100 % de recall en el conjunto independiente con K medio 3,7, ~4,2k tokens en total incluyendo todos los nombres). Sin consulta, cae al recorte estático.

## Resultados medidos

Evaluación sin IA (BM25 sobre 1.277 consultas generadas de las propias descripciones; detalle en [RESEARCH.md](RESEARCH.md)):

| Variante | R@1 | R@5 | R@20 |
|---|---:|---:|---:|
| Descripciones completas | 99,5 % | 100 % | 100 % |
| Plantilla ingenua, cap 160 | 80,2 % | 87,9 % | 91,5 % |
| **Greedy IDF, cap 160 (este plugin)** | **90,6 %** | **95,1 %** | **96,7 %** |
| Greedy + embedder 2 MB (RRF) | 91,8 % | 96,5 % | 98,4 % |
| Cascada 8 MB + rerank | 95,3 % | 99,1 % | 99,7 % |

El recorte medio es de 471 → 150 caracteres (−68 %), y el índice completo queda consultable bajo demanda, así que el techo efectivo con búsqueda de respaldo es ~100 %.

## Datos incluidos

`data/` ocupa ~2,2 MB: matriz de embeddings int8 (29.528 × 64), escalas por fila, vocabulario WordPiece y metadatos. Provienen de `minishlab/potion-base-2M` (MIT); `scripts/export_data.py` documenta la extracción.

## Tests

```bash
node scripts/test-listing.mjs     # unitario del recorte
node scripts/eval.mjs            # evaluación de enrutado en JS puro
python3 scripts/evaluate.py --matrix   # matriz completa de variantes
```

## Limitaciones

- El recorte es heurístico: prioriza términos raros, no comprende semántica.
- El enrutado top-K por consulta requiere el mensaje del usuario; `index.js` solo lo usa como librería (`SkillsRouter`), porque la API del hook no lo expone de forma estable.
- Las descripciones muy cortas no se tocan.

## Licencia

MIT. La idea de snapshot/reglas de sesión parte de `INK-Q/agy-fast` (MIT); el modelo de embeddings, de `minishlab/potion-base-2M` (MIT).
