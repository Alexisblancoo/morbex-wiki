---
type: concepto
status: activo
id: pruebas-automatizadas
titulo: "Pruebas automatizadas"
ingles: "Automated testing"
tipo: concepto
area: "Arquitectura de software"
nivel: básico
verificado: "Gemini y Codex, 2026-12-07"
arriba: "[[Mapa - Arquitectura de software]]"
autores: ["Kent Beck"]
obras: ["Test-Driven Development: By Example (2002)"]
relacionados: ["deuda-tecnica", "idempotencia", "arquitectura-hexagonal"]
sinonimos: ["pruebas automaticas", "testing automatizado", "tests"]
fuentes: []
tags: [biblioteca, arquitectura-de-software]
---
# Pruebas automatizadas

## En una frase
Programas que verifican solos si el sistema sigue haciendo lo que debe después de cada cambio.

## Explicación
Una prueba automatizada es un pequeño programa que ejecuta una parte del sistema con datos conocidos y compara el resultado con el esperado. Se agrupan en niveles: las unitarias revisan una función aislada, las de integración verifican cómo se combinan varias piezas y las de extremo a extremo recorren un flujo completo, como emitir una factura. La analogía es el control de calidad en una línea de producción: no reemplaza al operario, pero detecta el defecto antes de que llegue al cliente. Su valor real aparece con el tiempo: permiten modificar el sistema con la confianza de que un error se detecta en minutos y no en la caja. La crítica honesta es que cuestan escribirlas y mantenerlas, y que ninguna batería de pruebas demuestra que el sistema funciona en todos los casos posibles.

## Ejemplo
El sistema de facturación calcula totales con descuento e impuesto. Un juego de pruebas con veinte facturas de ejemplo confirma que el total sigue siendo correcto después de cada cambio; si alguien altera la fórmula, la prueba falla antes de publicar la versión.

## Para su negocio
Permite preguntar cuántas pruebas acompañan cada entrega y qué cubren. Un sistema sin pruebas se vuelve caro de modificar porque cada cambio exige revisar todo a mano; con pruebas, el equipo puede avanzar con menos riesgo.

## Referencias
- Autor: Kent Beck
- Obra: Test-Driven Development: By Example (2002)

## Relacionados
[[Deuda técnica]] · [[Idempotencia]] · [[Arquitectura hexagonal (puertos y adaptadores)]]
