---
description: Compara mis-notas/<ID> con la wiki, sin corregir mis notas
argument-hint: <ID de tarjeta, p. ej. F2-06>
disable-model-invocation: true
---
Tarjeta: $ARGUMENTS

1. Lee `cards/$ARGUMENTS.md`, `mis-notas/$ARGUMENTS.md` y las páginas de wiki de sus `conceptos` y `fuentes`. Si falta alguno, para y dímelo.
2. Escribe `wiki/lint/$ARGUMENTS.md` (`tipo: lint`) con una tabla: tipo (error / hueco / imprecisión) · qué dije yo (cita breve) · qué dicen las fuentes (enlace).
3. NUNCA escribas la versión correcta de mi explicación. Por cada hallazgo, hazme una pregunta que me lleve a corregirlo yo.
4. Lo valioso de mis notas que la wiki no tenga va en la sección «Posibles fuentes a buscar».
5. Entrada en `log.md`. Recuérdame marcar `contrastado: true`. Propón el commit.
