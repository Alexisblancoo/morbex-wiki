---
type: debate
status: decidido
created: 2026-12-08
tags: [debate, arquitectura, agro, salud, sectores]
---
# Arquitectura, agro y salud con 7 IAs

Sigue a [[2026-12-08 Nuevos rubros y guiones por sector]].

## Quién hizo qué
- **Arquitectura:** Codex (alto, leyó el código), DeepSeek (xhigh), Gemini Neon (alto), Nemotron Ultra (alto).
- **REA, solo IAs chinas, páginas públicas:** DeepSeek → Unión Agronegocios; MiMo (Xiaomi) → Agropartners; Hunyuan (Tencent) → salud en el 3er anillo. GLM no pudo buscar en la web (Vibe exige aprobación).
- **Verificación:** Codex (alto, con búsqueda web) y Gemini Neon (alto). Aprobación: Claude Code.

## Hechos verificados
- **Unión Agronegocios:** web oficial con 7 sucursales y 9 unidades de negocio, desde 1983. Crédito o canje por grano: **no se pudo ver** en su web.
- **Agropartners:** catálogo de agroinsumos vendidos bajo prescripción agronómica, Partners Lab, Certero y cámara fría para semillas. Crédito o canje: no se vio.
- **Salud:** Gedesa (catálogo dental con precios) y Jansor (insumos médicos e importación) verificados. Que compren en USD es una hipótesis.
- **AGEMED:** fija precios máximos y referenciales para **listas** de medicamentos (por ejemplo LINAME), no para todos. El texto anterior estaba mal y se corrigió.

## Descartado
- Cifras inventadas (diferencial del 40 %, umbrales, plazos, cantidad de pilotos).
- Grafana, Kubernetes, una base de datos por usuario: demasiado para un fundador solo.
- Nemotron dijo que DuckDB tiene seguridad por fila y llamó «obra social» a AGEMED: falso.
- Todo lo de GLM sobre salud (sin fuentes).

## Aprobado e implementado
- **Arquitectura (Codex, con tests):** paridad de cálculo bot = API en `/precio`, `/cuanto`, `/importar`; aislamiento por `chat_id` (consultar, exportar, borrar); contrato OpenAPI reproducible (`python -m morbex.contrato` → `webapp/src/data/openapi.json`, test que avisa si cambia); esquema de `sectores.json` validado. Pytest limitado a `tests/`.
- **Agro:** cuenta por la unidad en que se vende (bolsa, bidón), «qué aplicar lo decide su agrónomo», y un ejemplo de **caja de campaña** con `/caja` (se paga antes de sembrar, se cobra a la cosecha).
- **Salud:** primer candidato = distribuidoras de insumos médicos y dentales (hipótesis, se valida con datos inventados, sin contactar a nadie). Farmacias y clínicas siguen en evaluación.
- **Página /sectores como plan de negocios, 6 bloques:** problema y público; un mismo motor (6 cuentas); cómo elegimos cada rubro (4 criterios + tabla generada desde datos); fichas; cómo vamos a comprobar que sirve (uso, decisión cambiada, cuentas que cuadran; ingresos sin precios); lo que MORBEX no hace; en evaluación.

## Queda para después
- Partir `bot/respuestas.py` (1.744 líneas) por comando, de a un handler con test de regresión.
- `/health`, logs JSON sin datos sensibles y respaldos probados en Oracle.
- Costo por hectárea como cálculo propio (dosis × área × precio), con datos que ponga el usuario.
