---
description: Integra UNA fuente de raw/ en la wiki
argument-hint: <ruta en raw/>
disable-model-invocation: true
---
Fuente: $ARGUMENTS

1. Si no hay argumento, o no es un único archivo existente en `raw/`, para y pregúntame.
2. Lee la fuente completa, `index.md` y las páginas de la wiki que ya traten sus temas. Busca en `cards/` las tarjetas que la citan en `fuentes` o `conceptos`.
3. ANTES DE ESCRIBIR: dame 3–5 ideas clave y la lista de páginas a crear o tocar, marcando las que tengan `revisado: true`. Espera mi confirmación.
4. Crea `wiki/fuentes/<prefijo>-<nombre>.md` (`tipo: fuente`) con el resumen y un enlace al archivo de `raw/`.
5. Crea o actualiza las páginas de `conceptos/` y `tecnologias/`. Integra la información nueva en su sección, no la añadas al final. Las contradicciones van en «Contradicciones o matices». Si la página tiene `revisado: true`, solo añade `## Pendiente de revisar`.
6. Rellena `tarjetas` con `[[cards/<ID>]]`.
7. Actualiza `index.md` y añade la entrada en `log.md` (fecha con `date +%F`).
8. Dime qué tarjetas debo marcar con `ingest: true`, solo si ya tienen todas sus fuentes integradas. Propón el commit `wiki: ingest | <título>`.
