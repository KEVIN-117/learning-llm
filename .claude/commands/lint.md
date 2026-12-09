---
description: Revisión semanal de salud de la wiki (auditor-wiki → aprobación → redactor-wiki → bibliotecario)
disable-model-invocation: true
---

Lint semanal de la wiki.

1. Obtén la fecha con `date +%F`.
2. Delega en **auditor-wiki** la revisión completa.
3. Revisa su informe (descarta lo que no tenga evidencia) y preséntamelo agrupado en:
   - **Arreglos mecánicos** (enlaces, índice, frontmatter): propón aplicarlos todos juntos.
   - **Decisiones mías** (contradicciones, páginas `revisado: true`, páginas que conviene dividir): una por una.
   - **Fuentes a buscar** (huecos que una fuente nueva cubriría).
   **Espera mi aprobación.** No toques nada antes.
4. Delega en **redactor-wiki** los arreglos aprobados y revisa lo que hizo. No borres páginas sin preguntarme.
5. Delega en **bibliotecario**: operación `lint`, título `Revisión semanal`, fecha y archivos modificados.
6. Propón el commit `wiki: lint | Revisión semanal <fecha>`.
