---
type: concepto
status: activo
created: 2026-12-04
tags: [competencia, bolivia]
---
# Competencia (primer barrido)

Hay varias webs **gratuitas de cotización** del dólar en Bolivia:
- [paralelo.bo](https://paralelo.bo/guia/comprar-dolares-paralelo-bolivia)
- [dolarbolivia.net](https://dolarbolivia.net/)
- [paralelobolivia.com](https://paralelobolivia.com/)
- [dolar-bolivia.com](https://www.dolar-bolivia.com/blog/como-usar-binance-p2p-bolivia)
- [usdthoy.com](https://usdthoy.com/blog/precio-usdt-bolivia-hoy)
- Medios: Red Uno, Infobae y Criptoinforme publican la cotización a diario.

## Lo que hacen
Muestran **el precio**. En general es contenido para personas (blogs, guías de cómo comprar USDT) y vive de publicidad o SEO.

## El hueco para MORBEX
- **Explicar** por qué se movió (con fuentes) y no solo dar el número.
- **Tendencia y volatilidad** (7/30 días), comparación TCO vs P2P vs bancos.
- **Alertas por condición** ("avísame si el TCO pasa de Bs 12,30" o "si la prima P2P supera el 3 %").
- **Pensado para empresas**: costo en Bs de una factura en USD, informe semanal para el gerente o el contador.

> [!todo] Investigar a fondo con Gemini/Antigravity: precios, si alguno ya tiene alertas o plan para empresas, y su tráfico.

Relacionado: [[Bolivia - contexto cambiario]] · [[Nicho - candidatos]]

## Segundo barrido (2026-12-06)
Investigación de Codex, Gemini y DeepSeek: [[2026-12-06 Sectores, competencia, precios reales y valor]].
- **Nuevos nombres:** Bolivian USD, VerificaBol, dolarboliviahoy, CriptoYa, Binance P2P; Alegra, Siigo, Contabilium, Odoo (contabilidad); Kantox, Kyriba, Bloomberg (empresas grandes); parts.cat.com y dealers (repuestos).
- **El hueco:** nadie une **dólar verificado + costo puesto + precio de reposición** en una sola consulta.
- **El competidor real:** Excel + WhatsApp + el despachante de aduana.

## Análisis REA de la superficie pública (2026-12-06)
Método del fundador: entender cómo funciona y replicar el comportamiento clave **sin copiar código ni textos**. Cada hallazgo lleva su etiqueta: **Comprobado** (visto en una página pública), **Suposición** o **No visto**. Solo se leyeron webs y documentación pública: sin login y sin endpoints privados.

### Alegra
- **Comprobado** ([developer.alegra.com](https://developer.alegra.com/)):
  - API REST con JSON y autenticación básica (correo + token);
  - límite de 150 pedidos por minuto (responde 429);
  - webhooks firmados y un endpoint MCP para agentes;
  - endpoints de monedas y de conciliación bancaria;
  - facturas y pagos aceptan `Idempotency-Key`;
  - un documento se **anula** en vez de borrarse; solo se borra un borrador.
- **Comprobado:** en el selector de países de alegra.com **no aparece Bolivia**.
- **No visto:** de dónde sale el tipo de cambio, cómo calcula la diferencia cambiaria y los precios (las páginas de planes no mostraron cifras).

### Siigo
- **Comprobado** ([siigo.com](https://www.siigo.com/), [developers.siigo.com](https://developers.siigo.com/docs/siigoapi/)):
  - producto colombiano (DIAN, precios en COP); también opera en Ecuador, México, Perú, Uruguay y Chile, **no en Bolivia**;
  - la API cubre productos, clientes, facturas, compras, recibos e idempotencia;
  - cobranza por WhatsApp incluida en Siigo Pay.
- **Comprobado** (precios en Colombia, plan anual): facturación desde unos COP 10.000 al mes; contabilidad para 3 usuarios, unos COP 180.000 al mes; inventario con costeo solo en los planes caros.
- **No visto:** multimoneda, tipo de cambio y flujo de caja en las páginas públicas.

### Kyriba
- **Comprobado** ([kyriba.com](https://www.kyriba.com/)):
  - tesorería para empresas grandes, conectada a unos 10.000 bancos;
  - pronóstico de caja con escenarios «qué pasa si» y comparación pronóstico contra real;
  - riesgo cambiario con coberturas y VaR;
  - el precio no es público (se pide demo).
- **Suposición:** cobra por cotización y es demasiado caro para una pyme.

### Qué tomó MORBEX (comportamiento, no código)
- **De Alegra:** `/descartar` ahora **anula** el movimiento (queda en el historial y en `/exportar`) en vez de borrarlo.
- **De Kyriba:** `/caja` ahora muestra **«¿Y si el dólar sube antes de pagar?»** (+5 %, +10 % y +20 %): cuánto se paga de más y cuánta caja faltaría. Es una prueba de estrés, no un pronóstico.
- **Patrón de las tres:** reintentar lo pasajero sin duplicar (429 e idempotencia). MORBEX ahora reintenta con espera las descargas del BCB y de CriptoYa.
- **Hueco confirmado:** ninguna de las tres muestra un tipo de cambio oficial boliviano verificado ni opera para Bolivia.

### Primera corrida real de REA (2026-12-06)
REA ya estaba instalado como servidor MCP de OpenCode (`~/.config/opencode/skills/rea`, versión 6.7.0). Se corrió `analyze-web-bundle` sobre la portada pública de alegra.com con un Edge sin ventana.
- **Comprobado:** la web pública de Alegra está hecha con **Astro y componentes Vue** (carpeta `_astro/`, `runtime-core.esm-bundler`). Carga 9 scripts, unos 120 KB en total.
- **Comprobado:** no se vieron llamadas a su API desde la portada; es una página de marketing liviana.
- **Lección para MORBEX:** su página de presentación pesa poco porque solo carga código donde hay algo interactivo. Conviene medir cuánto JavaScript carga nuestra portada en Next.js.

## Referencias globales de riesgo cambiario y caja (2026-12-06)
- **iBanFirst, HedgeFlows (~£99/mes), Xe Business:** pagos internacionales y riesgo cambiario para pymes; alertas de tasa.
- **Corpay:** guías de riesgo cambiario para pymes.
- **CashRun:** sube un CSV y corre 20.000 simulaciones de cuándo se acaba la caja.
- **Bancóldex (Colombia):** plataforma pública de coberturas con capacitación.
- Detalle y qué tomamos de cada una: [[2026-12-06 Monte Carlo, caja en la web y referencias globales]].
- **Análisis de la superficie pública** (iBanFirst, Xe, CashRun, Kantox, Kyriba, Bancóldex, Fluenccy) y lo que se adaptó: [[2026-12-06 Analisis de competidores y lo que se adapto]].
