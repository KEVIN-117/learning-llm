# Estructura del vault «aprendizaje»

Vault de Obsidian que reúne el plan de aprendizaje (tarjetas kanban), las notas propias y una LLM Wiki (patrón de Karpathy) mantenida **solo con Claude Code**. No se usa el plugin Karpathy LLM Wiki.

## Árbol

```
aprendizaje/                     ← repo Git
├── CLAUDE.md                    ← esquema: reglas del agente
├── index.md                     ← catálogo de la wiki                  · AGENTE
├── log.md                       ← ## [AAAA-MM-DD] operación | Título   · AGENTE
├── tablero.base                 ← Bases: vista Kanban agrupada por `estado` · TÚ
├── cards/                       ← una nota por tarjeta: F2-06.md       · TÚ
├── mis-notas/                   ← tus explicaciones, sin IA            · TÚ (el agente lee, NUNCA edita)
├── plantillas/                  ← plantilla-card.md (Templater)        · TÚ
├── raw/                         ← fuentes inmutables                   · TÚ añades, el agente solo lee
│   ├── roadmap-sh/              ← nodos clipeados
│   ├── cursos/                  ← export de Notion / Coursera
│   ├── libros/                  ← notas de capítulos (DDIA, Huyen…)
│   ├── docs/                    ← documentación oficial clipeada (Spring, K8s…)
│   └── assets/                  ← imágenes descargadas
├── wiki/                        ← capa del agente                      · AGENTE
│   ├── conceptos/               ← CAP, RAG, agent loop, TLS…
│   ├── tecnologias/             ← Kubernetes, Spring AI, PGVector…
│   ├── fuentes/                 ← un resumen por fuente
│   ├── comparativas/            ← queries archivadas (Kafka vs RabbitMQ)
│   ├── sintesis/                ← visión general por fase
│   └── lint/                    ← lint dirigido por tarjeta: F2-06.md
├── clases/                      ← mini-clases en Marp (T-03)           · TÚ + borradores del agente
└── adr/                         ← decisiones del proyecto integrador   · TÚ
```

## Quién escribe en cada carpeta

|Carpeta|Tú|Claude Code|
|---|---|---|
|`cards/`, `tablero.base`, `mis-notas/`, `plantillas/`, `adr/`|escribe|solo lee|
|`raw/`|añade fuentes|solo lee (inmutable)|
|`wiki/`, `index.md`, `log.md`|lee; corrige puntualmente marcando `revisado: true`|escribe; respeta las páginas con `revisado: true`|
|`clases/`|escribe y da la clase|borradores|
|`CLAUDE.md`|co-diseña|co-diseña|

## Operaciones (todas con Claude Code)

|Operación|Qué hace|Dónde escribe|
|---|---|---|
|Ingest|Lee una fuente de `raw/`, resume y actualiza conceptos y tecnologías|`wiki/fuentes/`, `wiki/conceptos/`, `wiki/tecnologias/`, `index.md`, `log.md`|
|Query|Responde con citas a páginas de la wiki; lo valioso se archiva|`wiki/comparativas/`, `log.md`|
|Lint|Contradicciones, páginas huérfanas, conceptos sin página, enlaces que faltan|informe en `log.md` + arreglos en `wiki/`|
|Lint dirigido|Compara `mis-notas/<ID>` con la wiki y señala errores y huecos **sin corregirlos**|`wiki/lint/<ID>.md`|
|Síntesis|Visión general de una fase al cerrarla|`wiki/sintesis/`|
|Clase|Borrador de diapositivas Marp desde páginas de concepto|`clases/`|

## Plugins de Obsidian

**Del núcleo (vienen con Obsidian):** Bases, para el tablero Kanban y las vistas de seguimiento (requiere Obsidian 1.14 o posterior), Propiedades, Grafo y Backlinks. El plugin del núcleo _Templates_ va desactivado, porque lo reemplaza Templater.

**De la comunidad:** Templater y Spaced Repetition. Marp Slides se añade cuando empiecen las mini-clases. Dataview es opcional, solo si Bases no alcanza.

**Fuera de Obsidian:** Obsidian Web Clipper (extensión del navegador), para guardar fuentes en `raw/`. Git se maneja desde la terminal.

**No se usan:** el plugin comunitario Kanban (archivado y sin mantenimiento) y Karpathy LLM Wiki.