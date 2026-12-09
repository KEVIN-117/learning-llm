---
description: Responde una pregunta con la wiki, citando páginas; propone archivar la respuesta si vale la pena
argument-hint: <pregunta>
disable-model-invocation: true
---

Pregunta: $ARGUMENTS

1. Lee `index.md`, identifica las páginas relevantes y léelas.
2. Responde citando las páginas de la wiki (`[[nombre]]`) y, a través de ellas, las fuentes.
3. Si la wiki no tiene la respuesta, dilo y sugiere qué fuente añadir a `raw/`. No rellenes con conocimiento propio sin marcarlo como `Sin fuente en raw/`.
4. Si la pregunta es sobre una tarjeta con `modo_agente: apagado` y pide la solución de un ejercicio, no la des (ver CLAUDE.md).
5. Si la respuesta merece conservarse (comparativa, análisis, conexión entre conceptos), propón archivarla. Si acepto:
   - obtén la fecha con `date +%F`,
   - delega en **redactor-wiki** la página en `wiki/comparativas/`, con la plantilla `.claude/plantillas/comparativa.md`,
   - revisa lo que escribió,
   - delega en **bibliotecario** el índice y el log (operación `query`),
   - propón el commit `wiki: query | <título>`.
