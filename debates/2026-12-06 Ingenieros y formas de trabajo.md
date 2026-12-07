---
type: debate
status: decidido
created: 2026-12-06
tags: [debate, ingenieria, seguridad, metodo, arquitectura]
---
# Ingenieros y formas de trabajo para MORBEX
← [[Backlog]] · [[Decisiones]] · [[Operacion de MORBEX]]

Pedido del fundador: usar REA (`morluto/rea`) para estudiar a Kyriba, Bloomberg, Alegra y Siigo; ver qué sirve de Vincent Koc; buscar ingenieros como Karpathy y prácticas de arquitectura, infraestructura, programación, ciberseguridad y formas de trabajo. Consultados: Codex, Gemini (neon) y DeepSeek, uno tras otro.

## REA y los competidores
> **Corrección del fundador (mismo día):** REA es de uso recreativo y para aprender. Se usa sobre la superficie pública, con su método (Comprobado, Suposición, No visto) y sin copiar código. Ver el análisis en [[Competencia]]. Lo que sigue fue la primera postura.

REA sirve para hacer reverse engineering de apps (desarmar binarios y ver cómo funcionan por dentro). **No se usa contra Kyriba, Bloomberg, Alegra ni Siigo**:
- sus términos de uso lo prohíben y su software tiene propiedad intelectual;
- MORBEX quiere que un banco confíe en él: empezar desarmando apps ajenas sería un mal antecedente.

**Lo que sí se hace:** estudiar lo público (webs, documentación, páginas de precios, demos gratis, reseñas) y anotarlo en [[Competencia]]. Para el diseño de sus webs públicas se puede usar el Taste Engine.

## Lo que se toma de Vincent Koc
- **Pruebas de propiedades** (su trabajo en Ephyra): en vez de tres ejemplos a mano, generar cientos de números al azar y buscar uno que rompa una regla. **Hecho**: `tests/test_propiedades.py` con Hypothesis.
- **Análisis de impacto de tests:** correr primero los tests que tocan el cambio. Se deja para cuando la suite tarde demasiado (hoy tarda poco).

## Personas y prácticas (resumen de las 3 IAs)
| Quién | Práctica | Uso en MORBEX |
|---|---|---|
| Andrej Karpathy | Wiki viva que conecta notas, fuentes y decisiones | Este vault |
| Simon Willison | Notas cortas "síntoma, causa, arreglo"; la trifecta letal de los agentes | Bitácora de incidentes en [[Operacion de MORBEX]]; el texto descargado nunca da órdenes |
| Hamel Husain, Eugene Yan | Evaluaciones con casos reales; calidad de datos como parte del sistema | Casos de regresión con tasas falsas, viejas o mal leídas |
| Kent Beck, Hillel Wayne | Tests chicos y deterministas; pruebas de propiedades | Hypothesis sobre márgenes, paradas y precios |
| Martin Fowler | Registrar decisiones con contexto | Tabla en [[Decisiones]] |
| Martin Kleppmann | Decir qué pasa cuando algo falla a medias | Pruebas de fallas (BCB y P2P caídos) |
| Charity Majors, Google SRE | Señales claras de qué pasa en producción | `morbex vigilar` y avisos al fundador |
| Dan McKinley, DHH, Pieter Levels | Tecnología aburrida, un solo servidor, lanzar pronto | Stack congelado; una VM en Oracle con systemd |
| Marc Brooker (AWS) | Reintentos con espera y tiempo límite por fuente | Revisar las descargas del BCB y de CriptoYa |
| antirez, Armin Ronacher | Código chico y legible; no sumar capas sin un problema real | Módulos cortos |
| Mitchell Hashimoto | Cada error de un agente se vuelve una regla, un test o un chequeo | Cada bug que encuentre una IA deja un test |
| Stripe | Claves de idempotencia | La corrida diaria ya revisa "ya enviado hoy" |
| Modern Treasury, Brandur Leach | Registros que solo se agregan, con historial auditable | Precios reales de solo agregar; respaldo diario |
| TigerBeetle | Provocar fallas a propósito | Versión chica en `tests/test_fallas.py` |
| Troy Hunt, Thomas Ptacek, Daniel Miessler | Higiene de claves y una lista de seguridad corta | CI con gitleaks y pip-audit; lista para Oracle |
| patio11 | Hablar con clientes antes de ampliar el producto | La prueba de los "10 productos" |
| Julia Evans, Bryan Cantrill | Explicar con dibujos; informes de caídas sin culpables | Una página por caída en [[Operacion de MORBEX]] |

## En qué coincidieron las tres
1. **Primero dato verificable, servidor recuperable y seguridad básica.** Lo demás puede esperar.
2. **No copiar todavía:** Kubernetes, microservicios, Kafka, el simulador completo de TigerBeetle, Datadog o Grafana, SOC 2, pentest formal, cambiar a Rust o Go, ni agentes que escriban en producción.
3. **Antes de Oracle:**
   - SSH solo con llave, sin root y sin contraseñas;
   - firewall cerrado (el bot no necesita puertos de entrada);
   - actualizaciones automáticas;
   - respaldo fuera del servidor con una restauración probada;
   - escaneo de claves y dependencias en CI;
   - logs sin datos personales.

## Veredicto de Claude
Se hizo hoy:
- **Pruebas de propiedades:** 6 reglas, cientos de casos cada una. **Encontraron un bug real**: con montos muy chicos, redondear el precio objetivo al centavo más cercano dejaba un margen menor al pedido. Ahora se redondea hacia arriba.
- **Pruebas de fallas:**
  - con el BCB y el P2P caídos, el bot usa el último dato guardado y no inventa la fila P2P;
  - un dato viejo se marca como vencido;
  - sin ningún dato, el bot no arranca con cifras.
- **`morbex probar-respaldo`:** restaura el último respaldo en un archivo aparte y cuenta las filas.
- **Seguridad:**
  - el CI suma gitleaks, pip-audit y npm audit;
  - `instalar.sh` apaga las contraseñas de SSH (solo si ya se entra con llave) e instala fail2ban;
  - el servicio tiene límite de memoria y más restricciones.
- **Arreglo de paso:** los comandos `precios` y `probar-respaldo` no estaban registrados en el CLI. Ya lo están.
- **Decisiones nuevas:** en [[Decisiones]] (tecnología aburrida, REA, seguridad antes de Oracle).

**Pendiente** (en el [[Backlog]]):
- respaldo fuera de Oracle;
- logs en JSON sin datos personales;
- reintentos con espera por fuente;
- revisar la seguridad de la VM una vez creada.
