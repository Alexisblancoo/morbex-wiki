---
type: concepto
status: activo
id: ley-de-conway
titulo: "Ley de Conway"
ingles: "Conway's law"
tipo: concepto
area: "Arquitectura de software"
nivel: intermedio
verificado: "Gemini y Codex, 2026-12-07"
arriba: "[[Mapa - Arquitectura de software]]"
autores: ["Melvin E. Conway"]
obras: ["How Do Committees Invent? (1968)"]
relacionados: ["monolito-y-microservicios", "arquitectura-de-software", "registro-de-decisiones-de-arquitectura"]
sinonimos: ["ley de conway", "conway", "ley inversa de conway"]
fuentes: []
tags: [biblioteca, arquitectura-de-software]
---
# Ley de Conway

## En una frase
Los sistemas que se construyen tienden a copiar la estructura de comunicación de las personas que los construyen.

## Explicación
Formulada por Melvin Conway en 1968, la ley sostiene que el diseño de un sistema refleja la forma en que se comunican las personas que lo construyen. Si dos áreas no hablan entre sí, es probable que sus partes del sistema tampoco se integren bien; si una sola persona decide todo, el sistema tenderá a concentrarse en un único bloque. La observación nace de estudiar cómo se organizaban los equipos de programación, no de una regla matemática. Su consecuencia práctica es que la estructura de la empresa influye en el producto final, a veces más que las decisiones técnicas. De ahí surge la llamada ley inversa de Conway, que propone ordenar los equipos según la arquitectura que se busca. La crítica principal es que describe una tendencia y no una obligación, y que puede usarse para justificar cualquier reorganización.

## Ejemplo
En una pyme, compras y ventas llevan planillas separadas porque nunca se reunieron a definir un criterio común. Al encargar un sistema, cada área pide su módulo y el resultado son dos programas que no cuadran entre sí, reflejo exacto de la conversación que no ocurrió.

## Para su negocio
Muestra que organizar el equipo y definir el sistema son la misma decisión. Antes de aprobar un desarrollo, ayuda revisar qué áreas participaron: los vacíos del sistema suelen coincidir con los vacíos de la coordinación interna.

## Referencias
- Autor: Melvin E. Conway
- Obra: How Do Committees Invent? (1968)

## Relacionados
[[Monolito y microservicios]] · [[Arquitectura de software]] · [[Registro de decisiones de arquitectura (ADR)]]
