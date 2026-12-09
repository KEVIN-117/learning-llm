# Log

Registro cronológico, solo se añade al final. Lo mantiene el agente.
Formato: `## [AAAA-MM-DD] operación | Título`  (operación: ingest, query, lint, lint-dirigido, sintesis, clase)


## [2026-12-09] ingest | LLM Wiki (Karpathy)

**Páginas creadas**
- [[gist-karpathy-llm-wiki]]
- [[llm-wiki]]

**Páginas actualizadas**
- index.md

**Notas**
- Fuente: `raw/docs/karpathy-llm-wiki.md`. Tarjeta: [[cards/F0-01]] (primer ingest del piloto).
- No se crean páginas para `rag` ni `obsidian`: la fuente los menciona solo de pasada. Quedan como enlaces sin página para el lint.
- Cómo se aplica el patrón en este vault no se incluye en la wiki a propósito: es el ejercicio de [[mis-notas/F0-01]].

## [2026-12-09] lint | Correcciones al ingest de LLM Wiki
- Páginas creadas: —
- Páginas actualizadas: [[gist-karpathy-llm-wiki]], [[llm-wiki]]
- Notas: el autor y el origen (gist de Karpathy) quedan marcados como «Sin fuente en raw/» hasta que el archivo de `raw/` tenga metadatos. En [[llm-wiki]], la escala del índice (~100 fuentes) deja de presentarse como «no medida», porque la fuente no dice eso. Desde esta entrada, el log usa el formato de lista; la entrada anterior no se modifica porque el log solo admite añadir al final.

## [2026-12-09] lint | Autor y origen confirmados en LLM Wiki
- Páginas creadas: —
- Páginas actualizadas: [[gist-karpathy-llm-wiki]]
- Notas: el archivo `raw/docs/karpathy-llm-wiki.md` ya tiene metadatos (`source`, `author`, `clipped`). Se retira el aviso «Sin fuente en raw/» y se añaden el autor y la URL desde esos metadatos.
