---
type: concepto
status: activo
id: variable-y-tipo-de-dato
titulo: "Variable y tipo de dato"
ingles: "Variable and data type"
tipo: concepto
area: "Ciencia de datos y Python"
nivel: básico
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Ciencia de datos y Python]]"
autores: []
obras: []
relacionados: ["python-como-lenguaje", "lista-y-diccionario", "limpieza-de-datos", "archivo-csv"]
sinonimos: ["variable", "tipo de dato", "tipos de datos"]
fuentes: []
tags: [biblioteca, ciencia-de-datos-y-python]
---
# Variable y tipo de dato

## En una frase
Una variable es un nombre que guarda un valor; el tipo de dato indica qué clase de valor es y qué operaciones admite.

## Explicación
Una variable es un nombre que hace referencia a un valor almacenado durante la ejecución de un programa. Ese valor pertenece a un tipo de dato, como número entero, número decimal, texto, valor lógico o fecha. El tipo importa porque determina qué operaciones tienen sentido: los números se suman, los textos se concatenan y los valores lógicos se combinan con operadores de verdad. En Python el tipo se asocia al valor y no se declara obligatoriamente al crear la variable, aunque el programa puede consultarlo. Mezclar tipos sin convertirlos produce errores o resultados engañosos; por eso es importante distinguir entre el nombre, el contenido y la clase del dato. Una misma variable puede cambiar de valor y hasta de tipo durante la ejecución, lo que exige cuidado al reutilizar nombres. Entender esta distinción es la base para leer planillas, validar entradas y evitar cálculos sin sentido.

## Ejemplo
Supongamos que una tienda en Los Pozos tiene 200 unidades de un producto a 25 bolivianos cada una; el inventario vale 5.000 bolivianos. Si registra 30 unidades como texto en lugar de número, la suma puede fallar. Al convertir el dato a entero, el sistema calcula 170 unidades disponibles y un valor de 4.250 bolivianos.

## Para su negocio
Ayuda a ordenar la información de stock, precios y códigos antes de automatizar reportes, y a detectar mezclas de datos que producen sumas o comparaciones incorrectas.

## Relacionados
[[Python como lenguaje]] · [[Lista y diccionario]] · [[Limpieza de datos]] · [[Archivo CSV]]
