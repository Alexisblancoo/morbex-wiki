---
type: debate
status: decidido
created: 2026-12-06
tags: [debate, estrategia, sectores, web, bot]
---
# Sectores de MORBEX
← [[Backlog]] · [[2026-12-06 MORBEX para clínicas y otros sectores]]

Aclaración del fundador: no se cambia de rubro. Se quiere un **apartado «Sectores»** que ofrezca el mismo servicio a varios rubros, como una multinacional que atiende varias industrias con un mismo producto.

## Lo que dijo cada IA
- **Las tres:** sí, pero como **vitrina**: una página por rubro, ejemplos y vocabulario del gremio. **No** se hacen módulos de código distintos, software de gestión, inventario ni facturación. Un solo motor.
- **Cuántos:** las tres dicen **3** para empezar.
  - Codex: repuestos, ferretería, agroinsumos.
  - DeepSeek: repuestos, agroinsumos, ferretería.
  - Gemini: repuestos, ferretería y celulares (o agroinsumos si hay contactos en el agro).
- **Siguientes:** dentistas (Codex, DeepSeek). Farmacias y clínicas, después (AGEMED, datos sensibles).
- **Ficha de sector:** insumos típicos en USD, ejemplo de `/precio` y `/importar`, riesgo típico, pregunta frecuente, plazo de cobro, aviso de que no es asesoría.
- **Lo que se puede copiar de una multinacional:** páginas por industria con la misma plantilla, casos de uso con la jerga del rubro, presets editables, un referente beta por sector.
- **Lo que es humo:** equipos por industria, integraciones con sistemas grandes, precios por rubro, 8 verticales sin clientes, casos de éxito inventados.
- **DeepSeek:** no abrir un sector sin un usuario beta que lo use dos semanas. La señal es que vuelvan, no las visitas.

## Veredicto (Claude)
Se hizo la vitrina con **repuestos, ferretería y agroinsumos**. En evaluación quedaron:
- celulares y tecnología;
- dentistas y laboratorios chicos;
- farmacias y clínicas.

Por qué:
- Los tres elegidos aparecen en al menos 2 de las 3 listas.
- Agroinsumos pesa mucho en la economía de Santa Cruz.

Lo construido:
- **Bot:** `/sector` (lista con botones) y `/sector repuestos|ferreteria|agroinsumos` (ficha). Los botones ejecutan el `/precio` y el `/importar` de ejemplo con el código de siempre.
- **Datos:** `src/morbex/sectores.json`. Los montos son ilustrativos y van rotulados como inventados.
- **Web:** página `/sectores`, con la ficha a la izquierda y la respuesta real del bot a la derecha. La genera `web/generar.py`.
- **Tests:** `tests/test_sectores.py` comprueba que cada ejemplo lo calcula el bot, el límite de 64 bytes de los botones de Telegram y que no haya frases de promesa ni de pronóstico.

Regla que se mantiene: en salud, MORBEX solo ve costos de insumos y nunca datos de pacientes.

## Siguiente
- Buscar 1 negocio real por sector para el piloto manual «10 insumos». Se mide si vuelve.
- Sumar un sector de «en evaluación» solo cuando haya un caso real.
