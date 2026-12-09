---
tipo: concepto
fuentes:
  - "[[gist-karpathy-llm-wiki]]"
fases:
  - F0
tarjetas:
  - "[[cards/F0-01]]"
relacionados:
  - "[[rag]]"
  - "[[obsidian]]"
actualizado: 2026-12-09
revisado: false
---
# LLM Wiki

## Definición

Patrón para construir una base de conocimiento personal en el que un LLM **construye y mantiene de forma incremental una wiki persistente** de archivos markdown enlazados, situada entre el usuario y sus fuentes. El conocimiento se integra una vez por fuente y se mantiene al día, en lugar de volver a deducirse en cada pregunta ([[gist-karpathy-llm-wiki]]).

## Por qué importa

- [[cards/F0-01]]: es el patrón en el que se basa este vault, y el piloto de la tarjeta (ingest → mis notas → lint dirigido) lo pone a prueba por primera vez.

## Cómo funciona

**Tres capas** ([[gist-karpathy-llm-wiki]]):
1. **Fuentes en bruto:** inmutables, son la fuente de verdad. El LLM solo las lee.
2. **Wiki:** el LLM la escribe y la mantiene entera (resúmenes, conceptos, entidades, comparativas, síntesis).
3. **Esquema:** CLAUDE.md o AGENTS.md con estructura, convenciones y flujos. Hace del LLM «un mantenedor disciplinado» y no un chatbot genérico. Humano y LLM lo ajustan juntos.

**Tres operaciones** ([[gist-karpathy-llm-wiki]]):
- **Ingest:** integrar una fuente nueva, lo que puede tocar 10–15 páginas, y actualizar el índice y el log.
- **Query:** responder con citas a páginas de la wiki. Las respuestas valiosas se archivan como páginas, así que las preguntas también suman.
- **Lint:** revisión periódica: contradicciones, afirmaciones caducadas, páginas huérfanas, conceptos sin página, enlaces que faltan.

**Dos archivos para navegar** ([[gist-karpathy-llm-wiki]]): `index.md` (catálogo por contenido, que el LLM lee primero) y `log.md` (cronológico, solo se añade al final, con un prefijo que se puede consultar con `grep`).

**Reparto del trabajo:** el humano elige las fuentes y pregunta. El LLM hace el trabajo administrativo, que es lo que hace que la gente abandone sus wikis ([[gist-karpathy-llm-wiki]]).

## Relación con otros conceptos

- **[[rag]]:** el contraste central. RAG recupera fragmentos en cada pregunta y no acumula. La LLM Wiki compila el conocimiento una vez y lo mantiene ([[gist-karpathy-llm-wiki]]).
- **[[obsidian]]:** la herramienta para leer la wiki. «Obsidian es el IDE; el LLM es el programador; la wiki es el código» ([[gist-karpathy-llm-wiki]]).
- **Memex (Vannevar Bush, 1945):** el antecedente que cita el autor. Es privado, curado y con enlaces asociativos, pero sin nadie que lo mantenga ([[gist-karpathy-llm-wiki]]).

## Errores comunes

- **Confundirlo con RAG.** La diferencia es que se acumula: enlaces y contradicciones ya están resueltos antes de preguntar ([[gist-karpathy-llm-wiki]]).
- **Dejar que el LLM modifique las fuentes.** La capa raw es inmutable y es la fuente de verdad ([[gist-karpathy-llm-wiki]]).
- **Montar un buscador desde el principio.** A pequeña escala basta el índice; qmd u otro buscador se añaden cuando la wiki crece ([[gist-karpathy-llm-wiki]]).
- **Tomar el gist como una especificación.** Es abstracto a propósito y todo es opcional ([[gist-karpathy-llm-wiki]]).

## Contradicciones o matices

- **¿Quién escribe la wiki?** El autor dice que el humano «nunca (o rara vez)» la escribe: no es una prohibición absoluta. En equipos menciona «humanos en el bucle» que revisan los cambios ([[gist-karpathy-llm-wiki]]).
- **Ingest supervisado o por lotes:** el autor prefiere ingerir una fuente cada vez y supervisando, pero admite hacerlo por lotes con menos supervisión ([[gist-karpathy-llm-wiki]]).
- **Límite de escala del índice:** «~100 fuentes, cientos de páginas» es la escala a la que, según el autor, el índice funciona «sorprendentemente bien». La fuente lo presenta como experiencia, sin datos, y no como un límite ([[gist-karpathy-llm-wiki]]).
