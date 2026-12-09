---
description: Visión general de una fase al cerrarla, con lo que quedó débil según los lint dirigidos
argument-hint: <fase, p. ej. F1>
disable-model-invocation: true
---

Síntesis de la fase $ARGUMENTS. **Esta operación la haces tú, sin delegar la redacción**: requiere juicio sobre todo el material de la fase.

1. Obtén la fecha con `date +%F`.
2. Reúne: tarjetas de `cards/` con `fase: $ARGUMENTS`, páginas de wiki con `$ARGUMENTS` en `fases`, e informes `wiki/lint/` de esas tarjetas. Si son muchas páginas, puedes delegar en el subagente **Explore** la búsqueda, pero lee tú las páginas clave.
3. Propónme un esquema y espera mi confirmación.
4. Escribe `wiki/sintesis/$ARGUMENTS.md` con la plantilla `.claude/plantillas/sintesis.md`:
   - **Conceptos centrales** de la fase y cómo se conectan (con enlaces).
   - **Puentes**: temas que se repiten en otras fases.
   - **Lo que quedó débil**: patrones en los informes de lint dirigido.
   - **Temas a repasar**: solo los temas, sin preguntas. Las preguntas de repaso las escribo yo.
5. Delega en **bibliotecario** el índice y el log (operación `sintesis`).
6. Propón el commit `wiki: sintesis | $ARGUMENTS`.
