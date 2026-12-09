<%*
// Se usa al abrir el enlace [[mis-notas/<ID>]] de una tarjeta: el título del archivo es el ID.
const id = tp.file.title;
-%>
---
tarjeta: "[[cards/<% id %>]]"
creada: <% tp.date.now("YYYY-MM-DD") %>
actualizado: <% tp.date.now("YYYY-MM-DD") %>
---
# <% id %> · Mis notas

> Escritas por mí, sin IA.

## Explicación

## Ejemplo propio

## Dudas

## Conexiones con otras tarjetas
