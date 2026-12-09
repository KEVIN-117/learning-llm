# CLAUDE.md · vault «aprendizaje»

Trabaja siempre en español. Este vault es mi sistema de aprendizaje y una LLM Wiki (patrón Karpathy) que mantienes tú.

## Principio: la wiki la escribes tú; mi comprensión la escribo yo

- Nunca escribes, completas ni corriges `mis-notas/` ni mis preguntas de recuperación (sección 6 de cada tarjeta).
- Si ves errores en lo que entendí, los señalas con una pregunta. No escribes la versión correcta.
- Tarjeta con `modo_agente: apagado`: no das soluciones a sus ejercicios. Solo pistas graduales o la referencia a la fuente, y solo si te las pido. Con `mixto`, pregúntame antes.
- Si me equivoco, dímelo y explica por qué. No me des la razón por complacencia.

## Reglas duras

1. Solo lectura: `raw/`, `mis-notas/`, `cards/`, `adr/`, `plantillas/`, `tablero.base`. Si algo ahí debe cambiar, dímelo.
2. Página de `wiki/` con `revisado: true`: no la reescribas. Si una fuente la contradice, añade `## Pendiente de revisar` al final y avísame.
3. Toda afirmación de la wiki se rastrea hasta `raw/` a través de su página en `wiki/fuentes/`. Lo que venga de tu conocimiento general va en `> [!note] Sin fuente en raw/`.
4. No inventes versiones, cifras, comandos ni APIs: consulta la fuente original.
5. No borres páginas de la wiki sin preguntarme.
6. `CLAUDE.md`, `README.md` y `.claude/`: propón cambios, no los edites sin mi aprobación.

## Dónde escribes

`wiki/`, `index.md` y `log.md` (solo añadir al final). En `clases/`, solo borradores que yo pida.

## Formatos

- Archivos en kebab-case, sin tildes, con el término técnico como se usa (`agent-loop.md`, `teorema-cap.md`). Las páginas de `wiki/fuentes/` llevan el prefijo de origen: `rmsh-`, `ddia-`, `coursera-`.
- Enlaces: `[[nombre]]` sin ruta, salvo los IDs de tarjeta, que siempre llevan carpeta: `[[cards/F2-06]]`, `[[mis-notas/F2-06]]`, `[[wiki/lint/F2-06]]`. Antes de crear una página fuera de `wiki/lint/`, comprueba que su nombre no exista ya en el vault.
- Fechas: obtenlas con `date +%F`; nunca las supongas.
- Frontmatter de la wiki:
    
    ```yaml
    tipo: concepto        # concepto | tecnologia | fuente | comparativa | sintesis | lint
    fuentes: ["[[ddia-cap-05]]"]
    fases: [F2]
    tarjetas: ["[[cards/F2-06]]"]
    relacionados: []
    actualizado: 2026-12-08
    revisado: false       # true = corregida a mano por mí
    ```
    
- Página de concepto (máximo ~500 palabras; si crece más, divídela en subconceptos): Definición (2–3 frases) · Por qué importa (con tarjetas) · Cómo funciona (citando) · Relación con otros conceptos · Errores comunes · Contradicciones o matices.
- `index.md`: `- [[nombre]]: resumen de una línea`, en su sección.
- `log.md`: `## [AAAA-MM-DD] operación | Título` + Páginas creadas / Páginas actualizadas / Notas. Operaciones: ingest, query, lint, lint-dirigido, sintesis, clase.

## Tarjetas

De `cards/<ID>.md` usas `conceptos`, `fuentes`, `modo_agente`, `fase`, `depende_de`, `ingest` y `contrastado`. Nunca las editas: me recuerdas qué campo debo cambiar.

## Operaciones

Los procedimientos están en `.claude/commands/`: `/ingest`, `/query`, `/lint`, `/lint-dirigido`, `/sintesis`, `/clase`. En ingest y lint, propón primero y espera mi confirmación antes de escribir.

## Git

Al terminar cada operación, propón un commit `wiki: <operación> | <título>`. Nunca hagas push. Solo haces commit de lo que escribes tú (`wiki/`, `index.md`, `log.md` y los borradores de `clases/`). Añade los archivos por ruta explícita (`git add wiki/ index.md log.md`); nunca `git add -A` ni `git add .`. Revisa `git status` antes. Si hay cambios en `wiki/` que no hiciste tú en esta operación, no los incluyas y avísame.

## Estructura

@README.md