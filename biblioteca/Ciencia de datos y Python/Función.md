---
type: concepto
status: activo
id: funcion-en-python
titulo: "Función"
ingles: "Function"
tipo: concepto
area: "Ciencia de datos y Python"
nivel: básico
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Ciencia de datos y Python]]"
autores: []
obras: []
relacionados: ["variable-y-tipo-de-dato", "prueba-automatizada", "reproducibilidad-y-trazabilidad-de-calculos"]
sinonimos: ["funcion", "subrutina", "metodo"]
fuentes: []
tags: [biblioteca, ciencia-de-datos-y-python]
---
# Función

## En una frase
Bloque de código con nombre que recibe datos, ejecuta una tarea y puede devolver un resultado.

## Explicación
Una función agrupa instrucciones bajo un nombre, recibe datos de entrada y puede devolver un valor. Su propósito es evitar repeticiones y dar un lugar único a cada regla. En Python se define con def, admite valores predeterminados y devuelve None cuando no indica resultado. Una función clara hace una tarea, usa nombres descriptivos y no depende de datos externos ocultos; así puede probarse por separado. También importa distinguir entrada, proceso y salida: si lee archivos, modifica datos externos y envía mensajes, cuesta rastrear errores. Las funciones pequeñas permiten reutilizar la misma lógica en un reporte, una validación o una prueba. No son un adorno técnico: convierten una regla de negocio, como calcular un margen, en algo verificable y consistente.

## Ejemplo
Un importador de repuestos en Santa Cruz calcula el margen con una función que recibe precio y costo. Si la venta es 100 dólares y el costo 70, el margen es 30, equivalente a 30 % del precio. La misma regla se aplica a 200 productos sin reescribirla.

## Para su negocio
Ayuda a identificar reglas repetidas y a exigir que cada una tenga una definición única, entradas claras y un resultado comprobable antes de usarla en varios reportes.

## Relacionados
[[Variable y tipo de dato]] · [[Prueba automatizada]] · [[Reproducibilidad y trazabilidad de cálculos]]
