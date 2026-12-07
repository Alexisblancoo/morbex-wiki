---
type: concepto
status: activo
id: estados-de-interfaz
titulo: "Estados de interfaz (vacío, carga, error)"
ingles: "Interface states (empty, loading, error)"
tipo: concepto
area: "Diseño web e interfaces"
nivel: básico
verificado: "Codex, 2026-12-06"
arriba: "[[Mapa - Diseño web e interfaces]]"
autores: []
obras: []
relacionados: ["interfaz-de-usuario", "microcopy", "formularios-claros", "microinteracciones"]
sinonimos: ["estado vacio", "estado de carga", "estado de error", "empty state"]
fuentes: []
tags: [biblioteca, diseno-web-e-interfaces]
---
# Estados de interfaz (vacío, carga, error)

## En una frase
Estados que muestran qué ocurre en la interfaz: sin datos, cargando, con error, con éxito o parcialmente disponible.

## Explicación
Los estados de interfaz muestran qué está ocurriendo y qué puede hacerse en cada momento. El estado vacío aparece cuando no hay datos; debe explicar por qué y ofrecer una salida útil. El estado de carga indica que el sistema trabaja y, si la espera es larga, informa el avance. El estado de error señala qué falló, a quién afecta y cómo continuar, sin culpar a la persona. También existen estados de éxito, parcial, deshabilitado y sin conexión. Diseñarlos desde el inicio evita pantallas en blanco, mensajes técnicos y callejones sin salida. Cada estado necesita texto, jerarquía y acciones coherentes con el resto del producto. Una interfaz completa no es solo la pantalla ideal con datos: es el conjunto de respuestas ante lo inesperado.

## Ejemplo
Un importador muestra una tabla vacía cuando el filtro no devuelve repuestos. Supongamos que el cliente cree que la página falló. Al añadir un mensaje que explique el filtro, un botón para limpiarlo y una lista de categorías cercanas, la persona sabe qué ocurrió y cómo continuar.

## Para su negocio
Ayuda a prever qué ve el cliente cuando no hay datos, la página carga o algo falla, y a evitar callejones sin salida.

## Relacionados
[[Interfaz de usuario (UI)]] · [[Microcopy (textos de interfaz)]] · [[Formularios claros]] · [[Microinteracciones]]
