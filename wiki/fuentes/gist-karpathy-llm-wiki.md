---
tipo: fuente
fuentes: []
fases: [F0]
tarjetas: ["[[cards/F0-01]]"]
relacionados: ["[[llm-wiki]]"]
actualizado: 2026-12-09
revisado: false
---

# Gist de Karpathy: «LLM Wiki»

- **Archivo en raw:** [[karpathy-llm-wiki]] (`raw/docs/karpathy-llm-wiki.md`)
- **Autor y origen:** pendientes de confirmar en `raw/`.

> [!note] Sin fuente en raw/
> El archivo de `raw/` no indica autor, URL ni que sea un gist. Que sea un gist de Andrej Karpathy viene de conocimiento externo, no de la fuente. Se confirmará cuando el archivo de `raw/` tenga esos metadatos.
- **Tipo:** «idea file»: describe el patrón en abstracto, sin una implementación concreta, para pegarlo en un agente (Codex, Claude Code, OpenCode…) y construir con él la versión propia.

## Resumen

**Idea central.** RAG (NotebookLM, subidas de archivos a ChatGPT) recupera fragmentos de los documentos en cada pregunta y no acumula nada. Aquí, en cambio, el LLM **construye y mantiene de forma incremental una wiki persistente** de markdown enlazado, situada entre el usuario y las fuentes. Cada fuente nueva se integra una sola vez: se actualizan páginas de entidades y temas, se señalan contradicciones y se refuerza o se cuestiona la síntesis. La wiki es «un artefacto persistente que se acumula» (*persistent, compounding artifact*). Ver [[llm-wiki]].

**Reparto de papeles.** El LLM escribe y mantiene toda la wiki. El humano elige las fuentes, explora y hace las preguntas. Metáfora del autor: «Obsidian es el IDE; el LLM es el programador; la wiki es el código».

**Usos que propone.** Personal (objetivos, salud), investigación, leer un libro (como una wiki de fans al estilo de Tolkien Gateway), wikis internas de equipos (con humanos que revisan los cambios), análisis competitivo, planificar un viaje, apuntes de curso.

**Arquitectura en tres capas.**
1. *Fuentes en bruto (raw sources):* inmutables. El LLM las lee pero nunca las modifica. Son la fuente de verdad.
2. *La wiki:* markdown generado por el LLM, que es dueño de toda esta capa.
3. *El esquema:* CLAUDE.md o AGENTS.md con la estructura, las convenciones y los flujos. Humano y LLM lo ajustan juntos con el tiempo.

**Operaciones.**
- *Ingest:* leer la fuente, comentar con el humano lo principal, escribir el resumen, actualizar el índice y las páginas afectadas, y añadir una entrada al log. Una fuente puede tocar 10–15 páginas. El autor prefiere hacerlo de una en una y supervisando.
- *Query:* buscar las páginas relevantes y responder con citas, en forma de página, tabla, presentación Marp, gráfico o canvas. Las buenas respuestas se archivan como páginas nuevas.
- *Lint:* buscar contradicciones, afirmaciones superadas por fuentes más nuevas, páginas huérfanas, conceptos sin página propia, enlaces cruzados que faltan y huecos que podrían cubrirse con una búsqueda web.

**Índice y log.**
- `index.md` está orientado al contenido: un catálogo por categorías con enlace y resumen de una línea. El LLM lo lee primero al responder. Según el autor funciona bien a escala moderada (~100 fuentes, cientos de páginas) sin infraestructura de RAG con embeddings.
- `log.md` es cronológico y solo se añade al final. Con un prefijo fijo (`## [2026-04-02] ingest | Título`) se puede consultar con herramientas de unix: `grep "^## \[" log.md | tail -5`.

**Herramientas opcionales.** A más escala, un buscador. Propone [qmd](https://github.com/tobi/qmd): búsqueda local híbrida BM25/vectorial con reordenado por LLM, con CLI y servidor MCP. También vale un script sencillo.

**Trucos.** Obsidian Web Clipper para traer fuentes a raw. Descargar las imágenes a `raw/assets/` con un atajo de teclado; el LLM lee primero el texto y luego las imágenes por separado. La vista de grafo para ver los nodos centrales y las páginas huérfanas. Marp para presentaciones. Dataview para consultar el frontmatter. La wiki es un repo git, así que el historial de versiones viene incluido.

**Por qué funciona.** Lo pesado de mantener una base de conocimiento no es leer ni pensar, es el trabajo administrativo. Los humanos abandonan las wikis porque mantenerlas cuesta cada vez más de lo que aportan. Para el LLM ese coste es casi nulo. Lo relaciona con el **Memex** de Vannevar Bush (1945): privado, curado y con enlaces asociativos. Lo que Bush no resolvió fue quién lo mantiene.

**Nota final del autor.** El documento es abstracto a propósito. La estructura, las convenciones y las herramientas dependen de cada dominio, y todo es opcional y modular.

## Páginas que alimenta

- [[llm-wiki]]
