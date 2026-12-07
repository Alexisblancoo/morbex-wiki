---
type: diario
status: activo
created: <% moment(tp.file.title, "YYYY-MM-DD").format("YYYY-MM-DD") %>
tags: [diario]
cssclasses:
  - daily
  - <% moment(tp.file.title, "YYYY-MM-DD").locale("en").format("dddd").toLowerCase() %>
---
# <% moment(tp.file.title, "YYYY-MM-DD").locale("es").format("dddd D [de] MMMM [de] YYYY") %>
← [[<% moment(tp.file.title, "YYYY-MM-DD").subtract(1, "d").format("YYYY-MM-DD") %>]] · [[<% moment(tp.file.title, "YYYY-MM-DD").add(1, "d").format("YYYY-MM-DD") %>]] → · [[Atlas]]

## Descarga mental
Todo lo que tengas en la cabeza ahora mismo, sin ordenar.
- 

## Hoy en MORBEX
- [ ] 

## El dólar hoy
![[Mercado <% moment(tp.file.title, "YYYY-MM-DD").format("YYYY-MM-DD") %>]]

## Historia del día
Lo que más merece recordarse de hoy.

## Cierre
Vacía la mente antes de dormir. Las ideas nuevas van al [[Refrigerador de ideas]].
- 
