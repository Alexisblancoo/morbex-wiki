---
type: idea
status: borrador
created: 2026-12-05
estado: reposo
revisar_desde: 2026-12-19
origen: "Video de un sistema argentino de recibos de sueldo (fundador); evaluada por Codex"
tags: [idea, producto-nuevo, sueldos]
---
# Generador de papeletas de pago para pymes
Vuelve al [[Refrigerador de ideas]].

## La idea
Que una pyme suba su **planilla de sueldos** una sola vez y el sistema emita **todas las papeletas (boletas) de pago en PDF** de una vez. Cada papeleta trae un **gráfico de torta del costo laboral total**: lo que recibe el trabajador, sus aportes y lo que paga el empleador.

## El modelo que la inspiró (Argentina)
Un sistema de **pago único**, sin suscripción, que en 3 pasos:
1. **Sube la liquidación** y muestra los datos del empleador y del empleado, los conceptos remunerativos y no remunerativos, y los descuentos.
2. **Previsualiza el recibo y carga las contribuciones patronales** (de ley, sindicales, seguro de vida, ART), que allá deben figurar en el recibo con su gráfico.
3. **Emite los recibos**, uno por uno o todos juntos.

Allá lo exige el «Decreto 407/26». **Es una norma argentina, no boliviana:** en Bolivia no se asume una obligación igual.

## Cómo sería en Bolivia (conceptos a verificar, sin tasas)
Codex nombró las piezas, pero **cada concepto y su porcentaje debe confirmarse en la fuente oficial** antes de calcular nada:
- **Aportes laborales:** los gestiona la Gestora Pública de la Seguridad Social de Largo Plazo.
- **Aportes patronales:** la Caja Nacional de Salud (CNS), el riesgo profesional, la vivienda y el aporte solidario.
- **RC-IVA** para trabajadores en relación de dependencia (ver la ficha de la Biblioteca).
- **Aguinaldo** y, cuando corresponda, otros beneficios.
- **Planillas** que se presentan al Ministerio de Trabajo.

## Por qué podría servir
- **Ahorra tiempo:** cada mes, todas las papeletas de una vez en lugar de una por una.
- **Le muestra al dueño el costo laboral real** de cada trabajador, que suele ser mayor que el sueldo. Es educación financiera en un gráfico, como el resto de MORBEX.
- **Vende fácil:** el modelo de pago único es simple de explicar a una pyme.

## Lo que dijo Codex
- **No encaja directamente** con el nicho actual (importadores y tipo de cambio): **es una línea de producto distinta**.
- **Riesgos:**
  - maneja datos personales de los empleados, así que pide control de acceso y seguridad;
  - un cálculo mal hecho puede causar multas, pagos incorrectos o conflictos laborales;
  - no se pueden presentar como legalmente correctos sin validarlos con asesoría laboral y contable boliviana.
- **Veredicto: refrigerador.** Investigar y validar la necesidad por separado.

## Si algún día se hace (preguntas para la revisión)
- ¿Las pymes cruceñas ya usan un contador o un software para esto? ¿Cuánto pagan?
- ¿Qué formato exige el Ministerio de Trabajo y qué planillas se presentan, y cada cuánto?
- ¿Se puede hacer sin guardar datos de los empleados (procesar y borrar)?
- ¿Encaja como módulo de MORBEX para pymes o como producto aparte?

## Al revisarla (desde el 19 de diciembre)
- ¿Sigue pareciendo buena con la cabeza fría?
- Decisión: `evaluar`, `adoptada` o `descartada`.

Relacionado: [[RC-IVA (Régimen Complementario al IVA)|RC-IVA]] · [[Costos fijos y variables]] · [[Flujo de caja]]
