---
type: debate
status: decidido
created: 2026-12-04
tags: [debate, codex, calculadora, validaciones, opencode]
participantes: [Claude Code, Codex, OpenCode]
---
# Debate 004: calculadora, validaciones, CriptoYa y delegación

## Respuesta de Codex (resumen)
- **Calculadora**: **sección fija** en el reporte (USD 5.000 / 25.000 / 100.000), no un comando interactivo todavía. Tres referencias: TCO del sistema, TCO reportado por banco y P2P. El TCO por banco sale de **compras de USD de los bancos**: rotularlo como **referencia observada**, no como cotización ni "costo real".
- **Fórmula P2P**: `monto USD × tasa BOB/USDT × (1 + comisión %) + cargos fijos en Bs`, con el cargo fijo aplicado una sola vez y declarando 1 USD ≈ 1 USDT. Verificar que se usa el lado comprador: ✅ usamos `ask`, el precio para comprar USDT.
- **Validaciones** (en orden): 1) huecos y duplicados de fechas; 2) total = suma por banco; 3) TCO del sistema dentro del rango de bancos; 4) frescura y forma; 5) caída del tamaño del CSV (como señal, no como fallo).
- **OpenCode**: darle funciones puras con tests y nunca acceso a secretos, despliegue, Telegram ni datos históricos.
- **Próximo hito antes de mostrarlo a alguien externo**: validaciones cerradas, **metodología documentada**, **uso comercial de CriptoYa confirmado por escrito** y **una semana de reportes revisados a mano**.

**Veredicto:** "apruebo la calculadora como sección fija y privada; primero cierro calidad de datos y derechos de uso, y dejo el bot interactivo para después."

## Implementado ✅
- `calculadora.py` lo escribió **OpenCode** (DeepSeek v4.1 flash *free*) con permisos mínimos (`code/opencode.json`: editar archivos + pytest + ruff). Se quedó dentro del alcance: creó solo sus 2 archivos, con 18 tests. Claude lo revisó y lo integró.
- Sección "🧮 ¿Cuánto cuesta pagar en dólares?" en el reporte, con supuestos visibles.
- Validaciones 1, 2, 3 y 5 (la 4 ya existía). Se probaron sobre los 111 días reales del régimen: **0 falsas alarmas**.
- 61 tests en total.

## Pendiente
- [ ] El fundador envía el email a CriptoYa → [[Email CriptoYa]]
- [ ] Revisar a mano una semana de reportes (del 5 al 11 de diciembre)
- [x] Metodología documentada → [[Metodologia]]
