---
description: Integra UNA fuente de raw/ en la wiki (lector-fuentes → aprobación → redactor-wiki → bibliotecario)
argument-hint: <ruta en raw/>
disable-model-invocation: true
---

Ingest de la fuente: $ARGUMENTS

1. Si no hay argumento, o no es un único archivo existente en `raw/`, para y pregúntame. Obtén la fecha con `date +%F`.
2. Delega en **lector-fuentes** la lectura de `$ARGUMENTS`.
3. Con su extracto, lee `index.md` y las páginas existentes que menciona, y busca en `cards/` las tarjetas que citan la fuente en `fuentes` o `conceptos`. Preséntame:
   - las 3–5 ideas clave,
   - el plan: páginas a crear y a actualizar, con una línea sobre qué cambia en cada una,
   - posibles contradicciones y páginas con `revisado: true` afectadas.
   **Espera mi confirmación.** Si cambio el plan, ajústalo.
4. Delega en **redactor-wiki** el plan aprobado, con el extracto, la fecha y las tarjetas (`[[cards/<ID>]]`). Las páginas nuevas parten de `.claude/plantillas/`.
5. Revisa tú lo que escribió, contra la fuente original: cada afirmación con fuente, sin datos añadidos (autor, cifras, matices), frontmatter según la plantilla, `revisado: true` respetado, extensión. Si algo falla, pídele la corrección a redactor-wiki.
6. Delega en **bibliotecario**: operación `ingest`, título de la fuente, fecha y lista de archivos con su resumen.
7. Dime qué tarjetas deberían marcar `ingest: true`, solo si ya tienen todas sus fuentes integradas (yo edito las tarjetas). Propón el commit `wiki: ingest | <título>` con `git add` por ruta explícita.
