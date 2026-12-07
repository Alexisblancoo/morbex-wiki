---
type: concepto
status: activo
id: maquina-de-estados-en-software
titulo: "Máquina de estados en software"
ingles: "State machine"
tipo: concepto
area: "Arquitectura de software"
nivel: básico
verificado: "Gemini y Codex, 2026-12-07"
arriba: "[[Mapa - Arquitectura de software]]"
autores: []
obras: []
relacionados: ["automata-finito", "expresiones-regulares", "arquitectura-de-agentes-de-ia", "arbol-de-sintaxis-abstracta"]
sinonimos: ["maquina de estados", "diagrama de estados", "fsm"]
fuentes: []
tags: [biblioteca, arquitectura-de-software]
---
# Máquina de estados en software

## En una frase
Diseño que organiza el comportamiento en situaciones finitas y transiciones permitidas entre ellas.

## Explicación
Una máquina de estados es un diseño de software que organiza el comportamiento en un conjunto finito de situaciones y en las transiciones permitidas entre ellas. Cada evento externo dispara un cambio de estado, y en cada estado el sistema sabe qué hacer y qué aceptar. Un pedido puede pasar de recibido a pagado, a preparado y a entregado, sin saltos arbitrarios. La ventaja es la claridad: el comportamiento queda escrito como un mapa revisable y las situaciones imposibles se detectan al diseñar, no en producción. También facilita las pruebas, porque cada estado se verifica por separado. Sus riesgos son el crecimiento descontrolado del número de estados y las transiciones olvidadas. Es la versión práctica del autómata finito y aparece en flujos de compra, reservas, suscripciones y conversaciones guiadas.

## Ejemplo
En una tienda de Los Pozos, un pedido pasa por esperando pago, pagado, en preparación y despachado. Si el cliente pide cancelar cuando el pedido ya salió, la máquina lo impide porque esa transición no existe. El sistema no improvisa: consulta el mapa de estados y responde con la regla vigente.

## Para su negocio
Ayuda a describir procesos internos con precisión y a detectar pasos que nadie definió. Cuando el flujo está claro, también es más fácil explicar a un proveedor de software qué debe ocurrir en cada etapa y qué casos deben quedar bloqueados.

## Relacionados
[[Autómata finito]] · [[Expresiones regulares]] · [[Arquitectura de agentes de IA]] · [[Árbol de sintaxis abstracta]]
