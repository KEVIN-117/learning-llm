---
description: Compara mis-notas/<ID> con la wiki y señala errores y huecos con preguntas, sin corregirlos
argument-hint: <ID de tarjeta, p. ej. F2-06>
disable-model-invocation: true
---

Lint dirigido de la tarjeta $ARGUMENTS. **Esta operación la haces tú, sin delegar**: es la parte pedagógica y requiere el máximo cuidado.

1. Obtén la fecha con `date +%F`.
2. Lee `cards/$ARGUMENTS.md`, `mis-notas/$ARGUMENTS.md` y las páginas de wiki de sus campos `conceptos` y `fuentes`. Si falta alguno, para y dímelo.
3. Escribe `wiki/lint/$ARGUMENTS.md` con la plantilla `.claude/plantillas/lint.md`: una tabla con tipo (error / hueco / imprecisión), qué dije yo (cita breve), qué dicen las fuentes (con enlace) y una pregunta para que lo corrija.
4. **Nunca escribas la versión correcta de mi explicación.** Cada hallazgo termina en una pregunta que me lleve a corregirlo, sin contener la respuesta.
5. Añade también:
   - **Lo que está bien**: 1–3 puntos que entendí correctamente (para que no lo cambie).
   - **Posibles fuentes a buscar**: ideas valiosas de mis notas que la wiki no tiene.
6. Delega en **bibliotecario** el log (operación `lint-dirigido`, título = ID).
7. Recuérdame marcar `contrastado: true` cuando haya corregido mis notas, y propón el commit `wiki: lint-dirigido | $ARGUMENTS`.
