<%*
// Para fuentes pegadas a mano en raw/. Las fuentes web van mejor con la plantilla del Web Clipper.
// Deja vacío lo que la fuente no diga: el lector de fuentes lo marcará como «no consta en raw/».
const source = await tp.system.prompt("URL de la fuente (vacío si no tiene)");
const author = await tp.system.prompt("Autor (vacío si no consta)");
const tipo = await tp.system.suggester(
  ["Documentación", "Curso", "Libro", "Roadmap", "Artículo"],
  ["doc", "curso", "libro", "roadmap", "articulo"]);
const publicado = await tp.system.prompt("Fecha de publicación AAAA-MM-DD (vacío si no consta)");
const version = await tp.system.prompt("Versión que documenta, p. ej. Spring Boot 3.4 (vacío si no aplica)");
const ids = (await tp.system.prompt("Tarjetas relacionadas separadas por comas, p. ej. F2-06, F2-07 (vacío si ninguna)") || "")
  .split(",").map(t => t.trim()).filter(Boolean);
const tarjetas = ids.length ? ids.map(t => `\n  - "[[cards/${t}]]"`).join("") : " []";
-%>
---
source: <% source %>
author: <% author %>
tipo: <% tipo %>
publicado: <% publicado %>
version: <% version %>
tarjetas:<% tarjetas %>
clipped: <% tp.date.now("YYYY-MM-DD") %>
---
