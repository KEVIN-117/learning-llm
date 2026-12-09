<%*
const titulo = await tp.system.prompt("Título de la decisión");
-%>
---
titulo: "<% titulo %>"
estado: propuesta        # propuesta | aceptada | reemplazada | descartada
fecha: <% tp.date.now("YYYY-MM-DD") %>
tarjetas: []
reemplaza: []
---
# <% titulo %>

## Contexto

## Decisión

## Alternativas consideradas

## Consecuencias
