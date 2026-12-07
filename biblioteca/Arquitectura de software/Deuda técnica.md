---
type: concepto
status: activo
id: deuda-tecnica
titulo: "Deuda técnica"
ingles: "Technical debt"
tipo: concepto
area: "Arquitectura de software"
nivel: básico
verificado: "Gemini y Codex, 2026-12-07"
arriba: "[[Mapa - Arquitectura de software]]"
autores: ["Ward Cunningham"]
obras: ["The WyCash Portfolio Management System (1992)"]
relacionados: ["pruebas-automatizadas", "arquitectura-de-software", "registro-de-decisiones-de-arquitectura"]
sinonimos: ["deuda tecnica", "technical debt", "coste tecnico"]
fuentes: []
tags: [biblioteca, arquitectura-de-software]
---
# Deuda técnica

## En una frase
Atajos que aceleran una entrega hoy y generan un costo creciente de corrección y mantenimiento mañana.

## Explicación
La metáfora de la deuda técnica, propuesta por Ward Cunningham en 1992, compara los atajos de programación con un préstamo: permiten entregar antes, pero se pagan con intereses en forma de más trabajo futuro. Puede ser deliberada, cuando se decide conscientemente postergar algo, o accidental, cuando surge de falta de conocimiento. También hay deuda visible, registrada y estimada, y deuda oculta que solo aparece cuando algo falla. No toda deuda es negativa: a veces es razonable simplificar para validar una idea rápido. El problema es la que nadie registra y que se acumula hasta que cada cambio menor cuesta el doble. Se paga con refactorización, reescritura de partes o documentación, y siempre compite por tiempo con funciones nuevas.

## Ejemplo
El catálogo de un importador carga los precios en dos planillas porque al inicio era más rápido. Al año, cada actualización se hace dos veces y las planillas ya no coinciden; corregirlo exige unificar el origen del dato y revisar las diferencias acumuladas.

## Para su negocio
Ayuda a mirar el costo total y no solo el de la primera versión. Un sistema barato de construir puede ser caro de mantener; la pregunta útil es cuánto cuesta cada cambio dentro de dos años.

## Referencias
- Autor: Ward Cunningham
- Obra: The WyCash Portfolio Management System (1992)

## Relacionados
[[Pruebas automatizadas]] · [[Arquitectura de software]] · [[Registro de decisiones de arquitectura (ADR)]]
