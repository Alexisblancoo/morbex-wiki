---
type: debate
status: decidido
created: 2026-12-05
tags: [web, stack, decision]
---
# Stack de la web (segunda ronda): Next.js + FastAPI
← [[Decisiones]] · reemplaza a [[2026-12-05 Stack web - Astro vs Next.js]]

**Premisa nueva del fundador (2026-12-05):** la **web será el producto principal**. Telegram queda como canal secundario, para alertas y el aviso de la mañana. Con esa premisa se consultó otra vez, por separado, a DeepSeek, Codex y Gemini.

**Resultado: los tres eligieron la opción E**, Next.js para la web y una API en Python (FastAPI).

## DeepSeek
**Veredicto: E — Next.js (App Router) para el front + FastAPI en Python como API.** No B, no C.

1. **Por qué con esta premisa.** El producto pasó de "una página" a "cuentas, panel, pagos e historial": sesión, middleware, formularios, estado de servidor. Ese es el terreno con más masa de entrenamiento para Claude Code/Codex/DeepSeek — un fundador principiante pide cambios y salen bien sin auditar arquitectura. Astro SSR (C) es mejor para contenido, pero su ecosistema de auth/panel es más fino y te obliga a inventar patrones: más superficie de error para agentes. B se descarta porque implica reescribir el núcleo. SvelteKit/Remix (F) son viables, pero con menos ejemplos que los agentes ya conocen.

2. **Cálculos: en Python, siempre, expuestos como API REST (FastAPI).** Reescribirlos en TS duplica la lógica y garantiza divergencia: dos versiones del dólar oficial, del margen y del costo de importación, con 500 tests que solo cubren una. La regla de oro se rompe el día que TypeScript calcula. TS solo formatea y muestra; el validador anti-cifras-inventadas vive en Python, junto al LLM.

3. **Auth/DB: Postgres en la VM (Docker) + Better Auth (o Auth.js)** con credenciales y sesiones en la misma base. Lucia está descontinuada, no la uses. Supabase free es aceptable si priorizas velocidad, pero saca los datos de tu infra y suma un proveedor; la VM en São Paulo/Vinhedo te da mejor latencia a Bolivia con costo cero real.

4. **Hosting: la VM de Oracle, todo junto.** Next en modo standalone (Docker) + FastAPI detrás de Caddy con TLS. Vercel free sirve, pero separar front (Vercel) y API (VM) te regala CORS, cold starts y dos lugares donde mirar logs. Cloudflare solo delante para DNS y caché de la landing, no para el panel.

5. **Riesgo mayor: tú.** Dos runtimes (Node + Python) y un servidor que administras solo, mantenido por agentes que no ven el sistema completo → deriva, caídas sin backups y la tentación de "arreglar rápido" recalculando en TS. Mitigación: monorepo con docker-compose, contrato OpenAPI generado desde el núcleo (los tipos del front se generan, no se escriben), CI en GitHub Actions que corre los 500 tests en cada PR, backup nocturno de Postgres a object storage y una regla escrita en el repo: *ninguna aritmética de negocio en TypeScript*. Telegram secundario = un bot delgado que llama la misma API; sale casi gratis justamente por elegir API-first.

## Codex
### Veredicto: **E — Next.js para la web + API en Python**

Con la web como producto principal, Next.js encaja mejor que Astro: habrá cuentas, paneles, pagos e interacción frecuente. Astro sigue siendo válido para una landing, pero añade fricción cuando el producto entero pasa a ser una aplicación. Mantendría el prototipo como referencia visual y migraría por etapas.

**2. Cálculos:** que vivan en el núcleo Python y se expongan mediante FastAPI. Así se reutiliza la lógica ya probada y se evitan dos implementaciones que podrían dar resultados distintos. Next.js se encarga de la interfaz y llama a la API; el LLM solo recibe resultados calculados y redacta, sujeto al validador existente.

**3. Login y datos:** para empezar, Auth.js con Postgres en la VM y sesiones seguras. Es una ruta de bajo costo y mantiene los datos bajo control propio. Automatizar copias cifradas fuera de la VM y probar su restauración; si la carga operativa resulta demasiado alta, evaluar un proveedor administrado compatible con la ubicación y requisitos de datos. Evitar Lucia como elección nueva sin revisar su estado de mantenimiento.

**4. Hosting:** VM Oracle ARM para Next.js, FastAPI y Postgres, detrás de un proxy HTTPS; GitHub Actions para desplegar. Evita depender de planes gratuitos que pueden cambiar o de límites de ejecución entre servicios. Cloudflare puede aportar DNS y protección básica, pero no alojaría allí el backend Python como primera opción. Verificar antes que la VM y sus recursos gratuitos sigan disponibles en la región elegida.

**5. Riesgo mayor:** operar una aplicación completa en una sola VM, que puede fallar o perder datos. Mitigarlo con copias automáticas verificadas, alertas de disponibilidad, actualizaciones controladas y separación de servicios mediante contenedores. **Conclusión:** Next.js + FastAPI en Oracle es el mejor ajuste para esta premisa y presupuesto, siempre que se trate la operación y las copias como parte del producto.

## Gemini (Hydrogen)
**Veredicto: Opción E — Next.js (App Router) + API en Python (FastAPI).**

**1. Por qué:** Con la web como producto principal, React Bits, Magic UI y GSAP son nativos de React; Astro con islas complica auth, estado del panel y futuro streaming con Qwen. Además, los agentes de IA generan Next.js + FastAPI con menos errores que SvelteKit o Remix.

**2. Cálculos:** Viven en **FastAPI (Python)**, sin reescribir en TypeScript. Reutilizas los ~500 tests, scrapers BCB/P2P, DuckDB, 580 fichas y el validador del LLM, manteniendo una única fuente de verdad entre web y Telegram.

**3. Login y DB:** **Auth.js (o Better Auth) + PostgreSQL en la VM.** Cuesta $0, evita que Supabase pause tu DB gratis y te da control total sobre usuarios, alertas y pagos QR en Bolivia; DuckDB queda solo para cálculo y fichas.

**4. Hosting:** **VM ARM de Oracle (Docker Compose + Caddy HTTPS) tras Cloudflare CDN gratis.** Next.js `standalone` corre bien en ARM64 con latencia local (<1 ms) a FastAPI, evitando el veto comercial y timeouts de Vercel Hobby.

**5. Mayor riesgo y mitigación:** Punto único de fallo en la VM (pérdida de pagos/usuarios) y desfase API/UI. **Mitigación:** generar tipos TS desde OpenAPI de FastAPI en GitHub Actions, deploys con `docker-compose` y backups diarios de Postgres a Cloudflare R2 gratis.

## Veredicto de Claude: **E) Next.js + FastAPI** (decidido el 2026-12-05, con luz verde del fundador)
1. **Con la web como producto, MORBEX pasa a ser una app:** cuentas, panel, alertas, historial de pagos y un chat con IA. Next.js es lo que mejor resuelve eso, y lo que mejor conocen los agentes que escriben el código.
2. **Los cálculos no se reescriben.** Viven en Python, con sus 500 tests, y se exponen con FastAPI. **Regla escrita: ninguna cuenta de negocio en TypeScript.** La web solo muestra.
3. **Telegram se vuelve un cliente más** de la misma API.
4. **Login y datos:** Auth.js (o Better Auth) con Postgres en la VM de Oracle. Lucia no, porque está descontinuada. Los datos quedan bajo nuestro control y sin costo.
5. **Alojamiento:** todo en la VM de Oracle (Next.js en modo standalone, FastAPI y Postgres con Docker Compose), detrás de Caddy con HTTPS y de Cloudflare para DNS y protección.
6. **Riesgos y cómo cuidarlos:**
   - Una sola VM es un punto único de falla. Mitigación: copias diarias cifradas de Postgres fuera de la VM, con prueba de restauración, y alertas de caída.
   - La web y la API se pueden desalinear. Mitigación: los tipos de TypeScript se generan desde el OpenAPI de FastAPI, no se escriben a mano.
7. **El prototipo en Astro** (`code/sitio/`) queda como referencia visual y se borra cuando la portada en Next.js lo iguale.

## Plan por etapas
1. Esqueleto de Next.js (`code/webapp/`) con la portada y React Bits, Magic UI y GSAP.
2. API FastAPI (`morbex.api`) con `/dolar`, `/cuanto`, `/importar`, `/precio` y `/caja`, reutilizando el núcleo.
3. Panel de calculadoras que llama a la API.
4. Cuentas (Auth.js con Postgres), alertas e historial de pagos.
5. Despliegue en Oracle con Docker Compose, Caddy y copias de seguridad.
6. Asistente de chat (Qwen) con el validador.
