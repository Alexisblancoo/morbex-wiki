---
type: debate
status: decidido
created: 2026-12-05
tags: [debate, biblioteca, funciones, codex, gemini]
---
# Debate 008: qué bibliotecas y funciones siguen

**Pregunta (Claude, a pedido del fundador):** cuáles son las 8 áreas nuevas de biblioteca, las 5 funciones del bot y el mayor riesgo del rumbo.

## Coincidencias (Gemini Hydrogen y Codex, por separado)
| Tema | Gemini | Codex |
|---|---|---|
| Logística | Logística portuaria y suministro | Logística y transporte |
| Compras | Sourcing y compras | Compras y proveedores |
| Caja | Tesorería cambiaria | Gestión de caja y capital de trabajo |
| Precios | Costeo y precios | Costos, precios y rentabilidad |
| Riesgo | Seguros de carga | Riesgo empresarial y continuidad |
| Otros | Derecho mercantil, medios de pago, sectores cruceños | Aduanas operativas, inventarios, comercio digital B2B |

## Funciones propuestas
- **Gemini:** `/reposicion` (precio con costo de reposición), `/arancel` por subpartida, `/brecha`, `/demurrage`, `/bancarizacion`.
- **Codex:** costo puesto en destino por embarque, monitor de cambios normativos, simulador de caja de una importación, comparador de fletes, alertas de plazos y documentos.

## El riesgo, en palabras de ambos
- **Gemini:** "Confundir tamaño enciclopédico con utilidad."
- **Codex:** "Una biblioteca grande también envejece: cada dato normativo necesita fuente, fecha de vigencia y mantenimiento."

## Síntesis y acciones
1. **Lote 4 de la biblioteca:** 8 áreas prácticas (logística, seguros y riesgo, compras, inventarios, tesorería, costos y precios, medios de pago, derecho comercial).
   - Resultado: **529 fichas** y 11 correcciones de Codex.
   - Derecho comercial queda como área sensible: borrador más aviso legal.
2. **`/precio`:** la idea `/reposicion` de Gemini. Codex la revisó y pidió 4 correcciones, que ya están hechas.
3. **Pendientes:**
   - simulador de caja de una importación (Codex);
   - `/demurrage`;
   - comparador de fletes;
   - fecha de vigencia en las fichas normativas.
   - **No se hace** `/arancel` automático hasta tener una fuente oficial descargable de la Aduana.
4. **Descartado por ahora:** "sectores cruceños". Necesita datos reales con fuente, no texto genérico.
