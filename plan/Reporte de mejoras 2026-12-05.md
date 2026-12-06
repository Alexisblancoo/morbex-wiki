---
type: plan
status: activo
created: 2026-12-05
tags: [mejoras, roadmap, banca, web, bot, datos]
---
# Reporte de mejoras: camino a nivel empresa (2026-12-05)
← [[Backlog]] · [[Dossier para bancos]] · [[2026-12-05 COBOL, nivel bancario, base de datos y grafos]]

Consultados por separado: **Codex** (leyó el código), **Gemini** y **DeepSeek**. La pregunta fue qué haría que un banco mire a MORBEX sin romper la estética.

## La conclusión en una frase
Los tres coinciden: **un banco no compra diseño, compra evidencia.** Hay que mostrar de dónde sale cada número, cuándo llegó, cómo se calculó, qué pasó cuando algo falló y qué *no* hace MORBEX. Primero lo que se **verifica**, después lo que se **demuestra**, al final lo que se **vende**.

## TOP 10 coincidente (30 días)
| # | Mejora | Estado |
|---|---|---|
| 1 | Página de metodología pública con fórmula y ejemplo reproducible | ✅ hecho: `/metodologia` |
| 2 | Estado de los datos: frescura, huella del archivo, fallos | ✅ hecho: `/estado` |
| 3 | Registro de cambios versionado | ✅ hecho: `/cambios` (lee `code/CHANGELOG.md`) |
| 4 | Linaje por dato (URL, hora, SHA-256, versión del código) | ✅ ya existía en los manifiestos; ahora visible |
| 5 | Gráfico histórico TCO + dispersión de bancos + P2P | ✅ hecho: `/mercado` |
| 6 | Alertas por variación % y por brecha, con contexto y sin repetir | ⬜ pendiente |
| 7 | Onboarding del bot en 3 pasos | ⬜ pendiente |
| 8 | Reporte semanal y mensual | ⬜ pendiente |
| 9 | Contrato de API v1 (OpenAPI, versionado, cuotas) | 🟡 la API existe; falta versionar `/v1` y documentar |
| 10 | Dossier de una página para bancos + informe B2B de muestra | 🟡 borrador en [[Dossier para bancos]] |

## Por área: lo más valioso de cada IA
### Web
- Hecho: metodología, estado, mercado, cambios, CSV de verificación, calculadora con regla de tasas y comparaciones.
- **Siguiente:** accesibilidad WCAG 2.2 AA completa (contraste nocturno, foco, tablas equivalentes a los gráficos), medir Core Web Vitals, enlace para compartir un cálculo.
- **Al publicar:** SEO (sitemap, OpenGraph, datos estructurados `Dataset` y `DefinedTerm` para las fichas), página de límites.
- **Después:** panel de usuario (historial de pagos, alertas, exportar, borrar cuenta), con Postgres.

### Bot
- `/brecha` (oficial frente a P2P, con qué parte de los últimos 30 días estuvo así): propuesto por DeepSeek y Gemini.
- `/escenario` ("si el dólar sube 10 %, este costo queda en X"): aritmética sobre un costo real, sin predecir.
- `/semana` y `/mes`.
- Alertas con contexto (cuánto cambió desde el último aviso), silencio nocturno y anti-repetición.
- `/privacidad` y exportar mis datos.

### Datos
- **Ya:** IPC del INE con fecha de publicación y revisiones; precios ANH con vigencia.
- **Después:** tasas de interés ASFI/BCB (no mezclar nominal con efectiva), reservas internacionales, comercio exterior INE/Aduana.
- Catálogo por indicador: fuente, método, cobertura, validaciones y licencia revisada.
- Parquet inmutable versionado para datasets reproducibles.

### Obsidian
- Plantillas obligatorias para: fuente, decisión (ADR), incidente, indicador y cambio de método.
- Fecha de próxima revisión en las fichas de tipo de cambio, impuestos, comercio y regulación.
- Separar lo interno de lo publicable antes de exportar la biblioteca.
- Respaldo del vault con restauración ensayada.

### Lo que atrae a un banco
1. **Informe de exposición cambiaria pyme** (agregado y anonimizado, con escenarios aritméticos y sin predicción).
2. **API de datos verificados** con linaje, latencia declarada, historial de correcciones y disponibilidad medida.
3. **Widget o calculadora en marca blanca** para la banca pyme del banco.
4. **Gobierno de modelos:** inventario de cálculos, validador del LLM con métricas de rechazo, versiones.
5. **Encuadre legal:** la Ley 393 y la normativa ASFI obligan al banco, no a MORBEX. MORBEX es un proveedor tecnológico que le facilita cumplir. Si un banco lo contrata, aplica el Reglamento de Seguridad de la Información de la ASFI para proveedores.
- **No afirmar certificaciones** (ISO 27001, SOC 2) sin auditoría.

## Qué NO hacer todavía (DeepSeek)
- App nativa, funciones sociales, token propio o expandirse a otros países.
- Cualquier consejo de inversión, ni siquiera "suave": destruye la ventaja defendible.

## Métricas para saber si funciona
- Un tercero reproduce el TCO en menos de 5 minutos solo con la web (hoy: `/metodologia` + CSV).
- El 100 % de las cifras visibles tienen fuente, fecha y linaje.
- Un banco pide el dossier después de ver la metodología, no el diseño.
