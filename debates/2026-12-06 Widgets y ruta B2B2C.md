---
type: debate
status: decidido
created: 2026-12-06
tags: [producto, distribucion, widget]
---
# Widgets y otra ruta: B2B2C con despachantes
← [[Qué es MORBEX - posicionamiento]] · [[Automatizaciones]] · [[Dossier para bancos]]

**Pregunta del fundador:** ¿podemos hacer widgets? ¿Conviene tomar otra ruta?

## Codex
- **Widgets útiles:**
  1. **Dólar verificado** para insertar en webs de terceros (cámaras, despachantes, comercios).
  2. **Calculadora de importación embebible.**
  3. **Botón de Telegram.**
- **Riesgo:** si el dato se atrasa, la web ajena pierde confianza. Siempre con hora y fuente visibles.
- **Ruta:** **probar con un solo despachante o cámara**, con una página que compartan con sus clientes. Primero validar el interés a mano.
- **No ahora:** tres widgets a la vez, API pública, WhatsApp.

## DeepSeek
- **Los tres widgets salen de una sola pieza:** un dato verificado con hora y fuente.
  1. Recuadro insertable.
  2. **Modo inline de Telegram:** escribir el monto en cualquier chat.
  3. **Tarjeta-imagen** para reenviar por WhatsApp.
- **El widget de pantalla de inicio por PWA no existe en iOS.** No hacerlo.
- **Ruta:** **piloto con 3 a 5 despachantes de aduana de Santa Cruz**, con la calculadora con la marca de ambos, gratis y citando a MORBEX. Medir 4 semanas y cortar si no mueve.

## Veredicto (Claude)
- **Hecho hoy:** el widget del dólar verificado (`/widget/dolar`) y su página de instrucciones (`/widget`). En el servidor, **solo esa ruta** puede insertarse en otra web. Si el recálculo no coincide, el recuadro deja de decir «verificado».
- **Ruta:** las dos IAs coinciden, así que **se agrega el piloto con despachantes** como canal, sin reemplazar el plan de la beta. Es el mismo cliente, pero llegando por alguien en quien ya confía.
- **Siguiente, cuando haya despachante interesado:** la calculadora de importación embebible, con la marca del despachante.
- **Descartado por ahora:** el widget de pantalla de inicio, WhatsApp y una API pública con promesas de disponibilidad.
