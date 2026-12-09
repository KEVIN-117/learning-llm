<%*
// Para fuentes pegadas a mano en raw/. Las fuentes web van mejor con la plantilla del Web Clipper.
const source = await tp.system.prompt("URL de la fuente (vacío si no tiene)");
const author = await tp.system.prompt("Autor");
const tipo = await tp.system.suggester(
  ["Documentación", "Curso", "Libro", "Roadmap", "Artículo"],
  ["doc", "curso", "libro", "roadmap", "articulo"]);
-%>
---
source: <% source %>
author: <% author %>
tipo: <% tipo %>
clipped: <% tp.date.now("YYYY-MM-DD") %>
---
