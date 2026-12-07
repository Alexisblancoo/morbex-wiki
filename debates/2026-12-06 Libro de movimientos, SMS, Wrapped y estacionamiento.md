---
type: debate
status: decidido
created: 2026-12-06
tags: [debate, producto, bot, privacidad]
---
# Libro de movimientos, SMS, «Wrapped» y el video del estacionamiento
Participantes: Claude (veredicto), Codex, Gemini (Neon) y DeepSeek. Pedido del fundador del 6 de diciembre de 2026: funciones de una app de finanzas personales (offline first, respaldos, SMS del banco, analytics, cola de revisión, adjuntos, importar CSV/Excel, seguridad, notificaciones, presupuesto, metas, «Spotify Wrapped») y un segundo video inmobiliario.

## Lo que dijeron las tres IAs (coincidieron en casi todo)
- **No clonar una app de finanzas personales.** A MORBEX le sirve la base: registro, conciliación y evidencia, pensada para una pyme que paga en dólares.
- **El núcleo es un libro de movimientos en dos monedas.** Cada pago en USD queda con el dólar oficial verificado de su fecha y con el dólar que de verdad pagó el usuario. La **brecha**, (pagado − oficial) × monto, es lo que le costó conseguir dólares. DeepSeek advirtió que no hay que llamarla «diferencia de cambio» contable.
- **Vive en Telegram, no en la web.** El bot ya identifica a cada usuario por su chat, recibe fotos y mensajes reenviados. La web no tiene login y no debe guardar datos de terceros.
- **Idempotencia desde el día 1:** el update_id de Telegram y una huella del SMS o de cada fila del CSV, para que un reenvío nunca duplique. El offline first «de verdad» (cola en el navegador) espera a la web con login; Telegram ya guarda lo que se escribe sin señal.
- **SMS:** el iPhone no deja que una app lea los SMS. Se pegan o se reenvían al bot, los lee un parser determinista y **siempre** pasan por revisión, porque un SMS se puede falsificar.
- **Privacidad antes de guardar datos ajenos:** consentimiento, guardar lo mínimo (nunca la cuenta completa), aislamiento por usuario, exportar y borrar. Bolivia no tiene una ley integral de datos personales; Codex recordó que igual existen la Constitución y el hábeas data.
- **No:** metas personales, presupuesto doméstico, lectura automática de SMS, que el LLM calcule montos, ni lanzar el «Wrapped» antes de saber si la gente usa el libro.

## Veredicto (hecho en el bot)
| Pedido | Cómo quedó en MORBEX |
|---|---|
| Movimientos / Inicio | `/gasto`, `/ingreso`, `/movimientos`, `/libro` |
| Idempotencia | Huella única por usuario + tabla de update_id procesados (test que reenvía el mismo mensaje) |
| SMS | Pegar o reenviar → `/revisar` → `/ok código categoría` o `/descartar` |
| Cola de revisión | `/revisar` |
| Galería de adjuntos | Foto del recibo con «/gasto …» escrito debajo → `/adjuntos`, `/adjunto código` |
| Importar | Enviar el extracto en CSV o Excel; no duplica al reimportar |
| Analytics | `/resumen` (mes) y `/resumen año` |
| Presupuesto | `/presupuesto combustible 3000`, con barra y aviso al pasar el tope |
| «Wrapped» | `/anio`: 5 tarjetas (su dólar promedio frente al oficial, lo que costó conseguir dólares, el mes más caro, dónde más gastó, totales) |
| Respaldos | Copia diaria automática en Parquet, se guardan 14 días; restauración siempre a un archivo nuevo |
| Seguridad | `/acepto` antes del primer dato, `/exportar`, `/borrarmisdatos`, cuentas enmascaradas, nada del SMS en el registro |
| Metas y notificaciones nuevas | No por ahora (las alertas del dólar ya existen) |

## El video del estacionamiento
- **Qué tiene de útil:** la gente quiere entender el dólar «a 10» y cuánto rinde comprar para revender.
- **Qué está mal:** «comprar dólares a tipo de cambio 10» no es comprar dólares. Es pagar bolivianos por un bien cotizado en dólares nominales, que habrá que vender. «Muy seguramente en 2029» es un pronóstico. «1 estacionamiento cada 3 departamentos» habla de la oferta, no de la demanda.
- **Lo que se hizo:** `/reventa compra 50000 venta 70000 años 2,5 costos 3000`. El usuario pone el precio de venta que supone. MORBEX calcula el rendimiento anual compuesto, lo compara con la inflación oficial pasada del INE, dice qué no sabe la cuenta y no recomienda nada.

## Bug que encontró Codex
Las respuestas de soporte (`/responder`) se escribían en el registro del bot. **Corregido:** ni `/responder` ni `/sms` dejan el texto en el registro.
