<%*
// ── Datos de la tarjeta (Templater los pide al crearla) ──────────────
const id = await tp.system.prompt("ID de la tarjeta (p. ej. F2-06)");
const titulo = await tp.system.prompt("Título (p. ej. System Design I)");
const fase = id.split("-")[0];
const area = await tp.system.suggester(
  ["Arquitectura", "DevOps", "IA", "Computer Science", "Transversal"],
  ["arquitectura", "devops", "ia", "cs", "transversal"]);
const modo = await tp.system.suggester(
  ["⛔ Agente apagado", "✅ Agente encendido", "Mixto"],
  ["apagado", "encendido", "mixto"]);
const prioridad = await tp.system.suggester(["Alta", "Media", "Baja"], ["alta", "media", "baja"]);
const horas = await tp.system.prompt("Horas estimadas", "10");
await tp.file.move("cards/" + id);
-%>
---
id: <% id %>
titulo: "<% titulo %>"
tipo: card
fase: <% fase %>
area: <% area %>
estado: backlog          # backlog | proximo | en-curso | practicando | repaso | hecho
prioridad: <% prioridad %>
modo_agente: <% modo %>   # apagado | encendido | mixto
depende_de: []           # ["[[F1-03]]"]
desbloquea: []           # ["[[F2-07]]"]
roadmaps: []             # [system-design]
conceptos: []            # ["[[cap-theorem]]", "[[kubernetes]]"] → wiki/conceptos y wiki/tecnologias
fuentes: []              # ["[[ddia-cap-05]]"]                   → wiki/fuentes
coursera: ""             # URL del curso o ruta de Coursera que refuerza esta tarjeta
mis_notas: "[[mis-notas/<% id %>]]"
entregable: ""           # URL del repo, commit o PR
horas_estimadas: <% horas %>
horas_reales: 0
creada: <% tp.date.now("YYYY-MM-DD") %>
inicio:
fin:
ingest: false            # ¿fuentes integradas a la wiki?
contrastado: false       # ¿pasó el lint dirigido contra mis notas?
ensenado: false          # ¿lo expliqué a alguien?
repaso_1d:
repaso_3d:
repaso_7d:
repaso_21d:
repaso_60d:
tags: [card, fase/<% fase %>, area/<% area %>]
---

# <% id %> · <% titulo %>

> [!abstract] Objetivo
> Al terminar esta tarjeta, puedo… *(una sola frase, verificable)*

---

## 1. Qué aprender

**Nodos de roadmap.sh**
- [ ] [Nodo](https://roadmap.sh/…)
- [ ] [Nodo](https://roadmap.sh/…)

**Ver ligero / saltar** *(ya lo domino o no aplica)*
-

**Prerrequisitos comprobados**
- [ ] Repasé las tarjetas de `depende_de` (las preguntas, no los apuntes)

---

## 2. Dónde aprenderlo

| Rol | Recurso | Sección / capítulo | Tiempo | En `raw/` | Hecho |
|---|---|---|---|---|---|
| Principal | | | | ☐ | ☐ |
| Complementario | | | | ☐ | ☐ |
| Coursera (refuerzo) | | Módulos que cubren esta tarjeta | | ☐ | ☐ |

> [!warning] Regla
> Un solo recurso principal, un complementario y un curso o ruta de Coursera de refuerzo (solo los módulos de esta tarjeta). Si quiero añadir otro recurso, primero termino la práctica.

- [ ] Busqué en Coursera un curso o ruta para este tema (o anoté que no hay uno adecuado)

---

## 3. Práctica

**Modo agente:** `<% modo %>`. Motivo:

**Ejercicios / kata**
- [ ]
- [ ]

**Entregable:** *(enlace a repo, commit o PR; ADR en `[[adr/…]]` si hubo decisión)*

---

## 4. Ciclo LLM Wiki

- [ ] **Ingest** (Claude Code): fuentes de `raw/` integradas en `wiki/`, una por una (actualizar `ingest: true`)
- [ ] **Mis notas**: escribí [[mis-notas/<% id %>]] con mis palabras, **sin IA**
- [ ] **Lint dirigido** (Claude Code): informe en [[wiki/lint/<% id %>]] comparando mis notas con la wiki (actualizar `contrastado: true`)
- [ ] **Correcciones**: corregí yo mismo mis notas según el lint (si corregí a mano una página de la wiki: `revisado: true` en su frontmatter)

**Hallazgos del lint dirigido**
| Tipo (error / hueco / imprecisión) | Qué señaló | Cómo lo corregí |
|---|---|---|
| | | |

**Queries archivadas** *(respuestas guardadas en `wiki/comparativas/`)*
-

---

## 5. Definición de hecho

- [ ] El entregable funciona
- [ ] Reconstruí lo esencial desde un archivo en blanco, sin mirar
- [ ] Escribí 3–5 preguntas de recuperación (sección 6)
- [ ] Pasé el ciclo LLM Wiki (sección 4)
- [ ] Lo expliqué a alguien o lo grabé (sección 8)
- [ ] Anoté horas reales y fecha `fin`

→ Cuando todo esté marcado: `estado: repaso` y fechas de repaso calculadas desde `fin`.

---

## 6. Preguntas de recuperación

#flashcards/<% fase %>

> Escritas por mí, no por el agente. Una línea: `pregunta::respuesta`. Varias líneas: pregunta, `?`, respuesta.

¿…?::…

¿…?::…

¿…?
?
…

---

## 7. Registro de repasos

| Repaso | Fecha | Resultado (olvidé / difícil / bien / fácil) | Acción |
|---|---|---|---|
| +1 día | | | |
| +3 días | | | |
| +7 días | | | |
| +21 días | | | → `estado: hecho` si salió bien |
| +60 días | | | |

---

## 8. Enseñanza

- **Formato:** mini-clase / video / explicación a un compañero
- **Fecha:**
- **Audiencia:**
- **Material:** [[clases/…]]
- **Qué me preguntaron que no supe responder:**
  -

---

## 9. Bitácora

### <% tp.date.now("YYYY-MM-DD") %>
- Tarjeta creada.

---

## 10. Retro

- **Horas estimadas vs reales:** <% horas %> h / … h
- **Qué funcionó:**
- **Qué me costó:**
- **Qué cambiaría para la siguiente tarjeta:**
