---
type: concepto
status: activo
id: arquitectura-por-capas
titulo: "Arquitectura por capas"
ingles: "Layered architecture"
tipo: concepto
area: "Arquitectura de software"
nivel: básico
verificado: "Gemini y Codex, 2026-12-07"
arriba: "[[Mapa - Arquitectura de software]]"
autores: ["Edsger W. Dijkstra", "Martin Fowler"]
obras: ["The Structure of the 'THE' Multiprogramming System (1968)", "Patterns of Enterprise Application Architecture (2002)"]
relacionados: ["arquitectura-de-software", "arquitectura-hexagonal", "monolito-y-microservicios"]
sinonimos: ["arquitectura en capas", "capas", "diseno por capas"]
fuentes: []
tags: [biblioteca, arquitectura-de-software]
---
# Arquitectura por capas

## En una frase
Organiza el sistema en niveles apilados donde cada uno usa los servicios del inferior y oculta sus detalles.

## Explicación
La arquitectura por capas divide el sistema en niveles con responsabilidades distintas, generalmente presentación, lógica de negocio y acceso a datos. Cada capa se apoya en la de abajo y no conoce los detalles internos de la de arriba. La analogía comercial es una tienda: el mostrador atiende al cliente, la trastienda aplica las reglas de precios y descuentos, y el depósito guarda la mercadería. El mostrador no entra al depósito; pide lo que necesita a la trastienda. Esa separación permite cambiar la forma de atender con un canal nuevo sin reescribir las reglas, o cambiar la base de datos sin tocar las pantallas. Su ventaja es la claridad y el bajo costo inicial; su riesgo es crear capas vacías que solo trasladan datos de un lado a otro y añaden trabajo sin aportar valor.

## Ejemplo
Una tienda en Los Pozos vende por mostrador y empieza a recibir pedidos por mensajería. Con capas separadas, solo se agrega una nueva forma de entrada; la regla que calcula el descuento por volumen sigue en un único lugar y se aplica igual en ambos canales.

## Para su negocio
Sirve para preguntar a un proveedor dónde vive cada regla del negocio. Si los descuentos están escritos en cada pantalla, cualquier cambio se multiplica; si están en un solo nivel, el mantenimiento cuesta menos.

## Referencias
- Autor: Edsger W. Dijkstra
- Autor: Martin Fowler
- Obra: The Structure of the 'THE' Multiprogramming System (1968)
- Obra: Patterns of Enterprise Application Architecture (2002)

## Relacionados
[[Arquitectura de software]] · [[Arquitectura hexagonal (puertos y adaptadores)]] · [[Monolito y microservicios]]
