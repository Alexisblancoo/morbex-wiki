---
type: decision
status: borrador
created: 2026-12-04
tags: [canales, producto, decision-pendiente]
---
# Canales de entrega: ¿por qué un bot? ¿por qué Telegram?

> [!important] Idea clave
> **El producto no es el bot.** El producto es el **motor**: datos oficiales del BCB, métricas probadas y un reporte con fuentes. El canal es solo **por dónde le llega** al usuario, y el motor está hecho para que el canal se pueda cambiar (`reporte.py` no depende de ninguno).

## Comparación honesta
| Canal | Facilidad técnica | Costo | Uso real en Bolivia | Contras |
|---|---|---|---|---|
| **Telegram** | ⭐⭐⭐⭐⭐ 10 líneas, sin aprobación | 0 | Bajo/medio | En Bolivia casi todos usan WhatsApp, no Telegram |
| **WhatsApp** (Cloud API) | ⭐⭐ requiere cuenta Meta Business verificada y plantillas aprobadas | Pago por mensaje/conversación | **Altísimo** | Burocracia; los Canales de WhatsApp **no tienen API para publicar** |
| **Página web** (se regenera sola cada día; GitHub Pages) | ⭐⭐⭐⭐ | 0 | Universal (un link se comparte por WhatsApp) | El usuario tiene que entrar; no hay notificación |
| **Email** (informe diario o semanal) | ⭐⭐⭐⭐ | 0 hasta cierto volumen | Bueno para empresas y contadores | Puede caer en spam; menos inmediato |
| **Dashboard con login** | ⭐ | Hosting | Bueno para clientes pagos | Es lo más difícil; para después |

## Propuesta de Claude (pendiente de que decida el fundador)
1. **Ahora (desarrollo):** Telegram **privado**, solo para el fundador. Sirve como herramienta de prueba: ver cada día cómo sale el reporte y detectar errores. **No se publica nada** hasta que el producto esté sólido.
2. **Cuando esté sólido:** una **página web pública** que se actualiza sola (con el diseño de `marca/`). El link se comparte por WhatsApp.
3. **Plan pago:** alertas por **WhatsApp** (el canal que usan los clientes) + email con el informe semanal.

Relacionado: [[Roadmap]] · [[Decisiones]] · [[Arquitectura]]
