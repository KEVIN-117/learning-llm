---
description: Borrador de mini-clase en Marp a partir de la wiki (redactor-clases)
argument-hint: <tema o ID de tarjeta> [duración] [audiencia]
disable-model-invocation: true
---

Borrador de clase: $ARGUMENTS

1. Obtén la fecha con `date +%F`.
2. Identifica en `index.md` las páginas de wiki del tema. Si es un ID de tarjeta, usa sus `conceptos`. Si falta contenido, dímelo antes de inventar. Confírmame la lista, la duración (15 min por defecto) y la audiencia.
3. Delega en **redactor-clases** con esas páginas, la fecha, la duración y la audiencia. Escribe en `clases/AAAA-MM-DD-tema.md` con la plantilla `.claude/plantillas/clase.md`.
4. Revisa el borrador: que cada dato venga de la wiki y que haya preguntas para la audiencia.
5. Delega en **bibliotecario** el log (operación `clase`).
6. Recuérdame que el borrador es mío para revisar antes de darlo, y propón el commit `wiki: clase | <tema>`.
