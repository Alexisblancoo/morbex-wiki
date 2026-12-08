---
type: debate
status: decidido
created: 2026-12-07
tags: [debate, web, diseno]
---
# Imagen del cierre y revisión de las mejoras de hoy

**Pregunta del fundador:** nos quedamos con el cierre de DeepSeek, pero ¿no sería mejor otra imagen?

## Imagen del cierre: las tres dicen que se queda Rembrandt
| IA | Alternativas que propuso | Veredicto |
|---|---|---|
| Codex | La Tour, *El pago de los impuestos*; De Hooch, *Mujer pesando oro* | Rembrandt. La Tour es la única sustituta, si se quiere hablar de pagos |
| DeepSeek | Vermeer, *Mujer con una balanza*; La Tour, *Magdalena*; Dou, *Astronomía a la luz de una vela* | Rembrandt: es la única que junta moneda, mirada y llama. Plan B: Vermeer |
| Gemini | Vermeer; La Tour, *El pago de los impuestos*; Caravaggio, *La vocación de San Mateo* | Rembrandt: la vela justifica la luz que se abre |

**Veredicto de Claude:** se queda Rembrandt. Las demás eran religiosas, de día (sin un punto de luz para la animación) o con demasiadas figuras para media columna. **Corrección:** la llama está detrás de la mano del anciano, así que el origen de la luz pasó de 46 % · 47 % a 45 % · 41 %. Como `object-position` usa el mismo punto, la luz cae sobre la llama en cualquier pantalla.

## Revisión de las mejoras
| Punto | Quién lo dijo | Qué se hizo |
|---|---|---|
| «Verificado hoy» decía «hoy» aunque el BCB no hubiera publicado | DeepSeek y Gemini | **Corregido.** `calidad.al_dia()` compara la vigencia del BCB con la fecha de hoy. Si ya venció, dice «Último dato del BCB … vigente hasta el …» y no usa azul. Tiene pruebas |
| Acceso a las calculadoras en 1 clic desde la portada | Gemini | Ya estaba: botón «Calcular mi pago» en la portada |
| La luz del cierre se despega de la vela en el celular | Gemini | Corregido con el mismo punto en la imagen y en la luz |
| Dos botones de pausa confunden (cinta y general) | DeepSeek | **Decidido:** queda solo «Pausar movimiento»; la cinta sigue corriendo |
| La cinta que corre parece de bolsa o cripto | Gemini | **Decidido por el fundador:** la cinta sigue corriendo |
| Quevedo compite con el botón del cierre | Gemini | **Hecho:** más chico y debajo del botón |
| Hora del corte junto a «Verificado» | Codex y DeepSeek | Idea para después |

## Seguimiento
- [[debates/2026-12-08 Cierre con Caravaggio y arquitectura de la portada]]: Caravaggio reemplaza a Rembrandt en el cierre.
