---
type: concepto
status: activo
id: limpieza-de-datos
titulo: "Limpieza de datos"
ingles: "Data cleaning"
tipo: concepto
area: "Ciencia de datos y Python"
nivel: básico
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Ciencia de datos y Python]]"
autores: []
obras: []
relacionados: ["valores-faltantes", "calidad-de-datos", "dataframe", "biblioteca-pandas"]
sinonimos: ["limpieza de datos", "depuracion de datos"]
fuentes: []
tags: [biblioteca, ciencia-de-datos-y-python]
---
# Limpieza de datos

## En una frase
Conjunto de revisiones y correcciones que hacen que una tabla sea coherente, completa y apta para un cálculo.

## Explicación
La limpieza de datos es el proceso de detectar y corregir problemas en una tabla antes de analizarla. Incluye revisar nombres de columnas, tipos, duplicados, espacios sobrantes, formatos de fecha, categorías escritas de varias maneras y valores fuera de rango. También implica documentar qué se cambió y por qué. No se trata de hacer que los datos luzcan bien, sino de reducir errores que alterarían conclusiones: dos registros del mismo cliente pueden inflar un total, y una fecha mal interpretada puede mover una venta de mes. La limpieza combina reglas automáticas con revisión humana de casos ambiguos. El proceso suele preservar el archivo original y trabajar sobre una copia, dejando un registro de transformaciones. Un dato atípico no siempre es un error; puede ser una anomalía real que merece investigación.

## Ejemplo
Un importador de repuestos en Santa Cruz recibe 500 registros de ventas. Detecta 20 duplicados y 30 filas sin fecha; conserva 450 registros completos. Si el total original era 10.000 dólares y los duplicados sumaban 400, el total depurado es 9.600.

## Para su negocio
Ayuda a preguntar qué registros son válidos, qué se corrigió y qué se descartó, de modo que un total no dependa de datos duplicados o incompletos.

## Relacionados
[[Valores faltantes]] · [[Calidad de datos]] · [[DataFrame]] · [[Biblioteca pandas]]
