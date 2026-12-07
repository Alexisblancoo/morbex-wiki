---
type: concepto
status: activo
created: 2026-12-06
tags: [metodologia, precios, sectores, datos]
---
# Precios reales: en qué nos basamos

El lunes 8 de diciembre empezamos a juntar **precios reales de productos por rubro**. Esta nota dice cómo, para que todo sea comprobable y crezca a muchos rubros sin cambiar nada del sistema.

Debate de origen: [[2026-12-06 Sectores, competencia, precios reales y valor]]. Archivo y reglas técnicas: `code/datos/precios/LEEME.md`.

## Un solo esquema para todos los rubros
Cada fila de `code/datos/precios/observaciones.csv` es **un precio visto en una fuente y en una fecha**. Repuestos, ferretería, agroinsumos y maquinaria usan las mismas columnas. Un rubro nuevo no requiere código: basta con usar otro valor en `sector`.

| columna | qué va |
|---|---|
| fecha | día en que se vio el precio |
| sector · producto · especificación · unidad | qué se midió (marca o número de parte en especificación) |
| moneda · precio | USD o BS, precio por unidad |
| condición | contado o crédito, con o sin IVA |
| fuente_tipo · fuente | tipo de fuente y **código anónimo** (PROV-001) |
| ciudad · notas | dónde, y lo demás |

## Las 6 reglas
1. **Jerarquía de fuentes:** factura > cotización escrita > lista pública > web > estimación.
2. **Nunca nombres de comercios en el archivo.** El código y el nombre real viven en `code/data/precios/fuentes.csv`, que no se sube a GitHub. Lo propusieron Gemini y DeepSeek por el riesgo legal y de competencia.
3. **Publicar solo con 3 fuentes distintas o más.** MORBEX muestra la mediana y el rango, nunca el precio de un comercio. DeepSeek: "no publicar un SKU con n < 3".
4. **Vigencia de 30 días.** Después, la observación queda «vencida»: no se borra, pero no cuenta.
5. **Atípicos:** si un precio se aleja más de 3 desviaciones absolutas medianas (MAD), se marca para revisar la fuente. No se borra.
6. **Facturas de pilotos:** solo con su permiso y sin nombre, NIT ni número de factura.

## Cada cuánto
- Importados con dólar volátil (repuestos, maquinaria): **cada semana**.
- Ferretería y agroinsumos fuera de campaña: **cada 15 días o cada mes**.

## Por dónde empezar (lunes)
- **20 a 30 productos de alta rotación por rubro.** No hace falta un catálogo entero (Gemini).
- **Repuestos y maquinaria:** filtros, lubricantes, pastillas, rodillos, zapatas, mangueras.
- **Ferretería:** cable, tornillería, grifería, herramientas.
- **Agroinsumos:** fertilizantes y semillas por bolsa.
- Pedir cotizaciones por WhatsApp guardando la captura con fecha. La captura es la evidencia.

## Cómo se revisa
- `uv run morbex precios` valida el archivo y muestra, por rubro: productos, cuántos ya se pueden publicar, observaciones vigentes, vencidas y atípicas.
- En el bot, `/referencia repuestos` muestra solo los productos publicables.

## Riesgos legales (a confirmar con un abogado antes de publicar)
- Los precios sueltos son hechos, pero una **compilación** puede estar protegida (SENAPI, derecho de autor).
- **Publicidad engañosa** si el dato está vencido: siempre fecha visible y la aclaración «precio observado, no oferta vigente».
- **Competencia:** un índice no debe servir para coordinar precios entre comercios. Por eso se publican medianas agregadas y anónimas.

Relacionado: [[Metodologia]] · [[Fuentes de datos]] · [[Riesgos y legal]] · [[Competencia]]
