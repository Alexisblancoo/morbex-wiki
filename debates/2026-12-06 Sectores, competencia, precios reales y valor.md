---
type: debate
status: decidido
created: 2026-12-06
tags: [debate, estrategia, sectores, competencia, precios, valoracion]
---
# Sectores, competencia, precios reales y valor de MORBEX
← [[Backlog]] · [[2026-12-06 Sectores de MORBEX]] · [[Precios reales - metodologia]]

El fundador pidió:
- sumar **maquinaria pesada** (por el lado de los repuestos);
- carreras nuevas en la Biblioteca;
- mejoras grandes en Sectores;
- saber en qué basar los **precios reales** que empieza a juntar el lunes, de forma escalable;
- mirar a las multinacionales y a la competencia;
- un precio estimado de MORBEX.

Investigaron Codex (con búsqueda web), Gemini y DeepSeek. La búsqueda web de DeepSeek falló (HTTP 402), así que contestó sin abrir páginas.

## A. Competencia: nadie une las tres piezas
| Quién | Qué hace | Qué le falta frente a MORBEX | Qué hace mejor |
|---|---|---|---|
| Apps y webs de cotización (Bolivian USD, VerificaBol, dolarboliviahoy, grupos de «paralelo») | Muestran el dólar oficial y el paralelo | Costo puesto, margen, caja, rubro | Tráfico, rapidez, comunidad, gratis |
| CriptoYa, Binance P2P | Precio USDT/BOB entre plataformas | Traducir el precio a costo de reposición | Liquidez real, comparación entre exchanges |
| Alegra, Siigo, Contabilium, Odoo | Contabilidad, facturas, inventario | Dólar verificado del día, costo puesto, rubro | Sistemas completos, trayectoria |
| Kantox, Kyriba, Bloomberg | Tesorería y cambio para empresas grandes | Precio y simplicidad para una pyme | Ejecución bancaria, cobertura global |
| parts.cat.com y dealers | Catálogo por número de serie | Costo puesto en Bolivia y comparación con alternativos | Catálogo, garantía, red |

- **Gemini y DeepSeek:** nadie en Bolivia une **dato cambiario verificado + costo puesto + precio de reposición** en una sola consulta. Ese cruce es la diferencia de MORBEX; el número del dólar solo no lo es.
- **DeepSeek:** el verdadero competidor es **Excel + WhatsApp + el despachante de aduana**.

## B. Qué copiar de las multinacionales
- SAP, NetSuite y Stripe tienen una página por industria con el mismo esqueleto: dolor → flujo → métricas → caso → demo. NetSuite agrega ediciones preconfiguradas por rubro.
- Bloomberg: el dato es el producto, y cada vertical mira los mismos datos con otra lente.
- Caterpillar: la llave de todo es **la máquina** (número de serie), no la empresa.
- **Lo barato que copiamos:**
  - una página por rubro con la misma plantilla (ya está);
  - calculadoras prellenadas;
  - un índice por rubro (cuando haya precios reales);
  - un caso real por rubro (cuando haya pilotos).

## C. Maquinaria pesada
- El estudio de mercado de la Autoridad de Empresas (nov-2025) cuenta **538 importadores** de maquinaria agrícola pesada y repuestos en 2024 (lo cita Codex).
- Conviven los dealers oficiales (originales, garantía, plazos largos) y los importadores alternativos (Brasil, EE. UU., China; más baratos, con riesgo de piezas falsas).
- Las urgencias de cosecha u obra se pagan con flete aéreo: ahí el cliente no negocia.
- **Los tres cálculos que les sirven:** costo puesto, precio de reposición y **costo de la máquina parada**.
- **Riesgos:** pieza mal identificada o falsa, garantía anulada, partida arancelaria equivocada.
- **MORBEX no tiene catálogo de piezas** y no debe aparentar que lo tiene.

## D. Precios reales: ver [[Precios reales - metodologia]]
- Un esquema común, fuente anónima, publicar solo con 3 o más fuentes y mostrar la mediana.
- Vigencia de 30 días, atípicos marcados por MAD.
- Las tres IAs coinciden en no publicar nombres de comercios.

## E. Mejoras de Sectores: las tres IAs dieron el mismo orden
1. **Mi lista de productos con precio de reposición y aviso de margen.** Es lo que hace que la gente vuelva y quiera pagar.
2. **Perfiles de rubro con supuestos editables:** flete, gravamen arancelario (GA), merma y margen.
3. **Índice semanal de costo por rubro**, con metodología visible.
4. **Comparativas:** dealer frente a alternativo, oficial frente a P2P, aéreo frente a marítimo.
5. **Informe semanal por rubro** por Telegram, para reenviar.

## F. Valor estimado (honesto)
| | Codex | Gemini | DeepSeek |
|---|---|---|---|
| Valor de mercado hoy (sin ingresos) | USD 5.000–25.000 | USD 2.000–6.000 | USD 8.000–25.000 |
| Costo de reponer lo construido | USD 15.000–50.000 | USD 12.000–22.000 | USD 30.000–60.000 |
| Si suma clientes que pagan y se quedan | — | USD 30.000–80.000 (20–30 pymes) | USD 80.000–150.000 (15–25 pymes, 6 meses) |
| Suscripción sugerida | Bs 49–99 básico; Bs 149–299 importador | Bs 120–190 básico; Bs 350–550 pro | Bs 149 / 399 / 899 |

- **Lo que repiten las tres:** sin clientes, el mercado paga tracción, no líneas de código. Que el valor de mercado esté por debajo del costo de construirlo mide el riesgo de distribución, no la calidad del producto.

## Veredicto (Claude)
**Hecho hoy:**
1. **`/producto` y `/productos`** (mejora n.º 1 de las tres IAs):
   - cada usuario guarda hasta 50 productos con su costo en USD, su margen y su precio actual;
   - con cada dólar oficial nuevo, MORBEX avisa una vez si un producto quedó por debajo de su margen;
   - entra en el consentimiento, en `/exportar` y en `/borrarmisdatos`.
2. **Sector «Maquinaria pesada y sus repuestos»** y el cálculo **`/parada`**: esperar el envío normal frente a pagar el urgente, con su punto de equilibrio por hora.
3. **Precios reales:** `datos/precios/observaciones.csv` con su validador (`uv run morbex precios`), el archivo privado de fuentes y `/referencia [rubro]`, que solo publica medianas con 3 fuentes o más.
4. **Web /sectores:** los cuatro rubros, el ejemplo de máquina parada y una demostración de «Sus productos» calculada por el bot real.
5. **Biblioteca:** 5 áreas nuevas (mantenimiento y maquinaria pesada, agronomía y agronegocios, construcción y costos de obra, ventas y retail, gestión de salud y farmacia). Escritas por DeepSeek y Gemini, verificadas por Codex.

**Para el backlog:**
- perfiles de rubro editables;
- índice semanal por rubro (cuando haya precios publicables);
- comparativa dealer frente a alternativo;
- informe semanal por rubro.

**Precio:** empezar el piloto entre Bs 99 y 149 al mes. Es la zona en que coinciden las tres; se valida cobrando a 2 o 3 pilotos, no con encuestas.
