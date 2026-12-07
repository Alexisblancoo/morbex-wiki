---
type: concepto
status: activo
id: arquitectura-hexagonal
titulo: "Arquitectura hexagonal (puertos y adaptadores)"
ingles: "Hexagonal architecture (ports and adapters)"
tipo: concepto
area: "Arquitectura de software"
nivel: intermedio
verificado: "Gemini y Codex, 2026-12-07"
arriba: "[[Mapa - Arquitectura de software]]"
autores: ["Alistair Cockburn"]
obras: ["Hexagonal Architecture (2005)"]
relacionados: ["arquitectura-por-capas", "diseno-guiado-por-el-dominio", "pruebas-automatizadas"]
sinonimos: ["puertos y adaptadores", "arquitectura de puertos y adaptadores", "hexagonal"]
fuentes: []
tags: [biblioteca, arquitectura-de-software]
---
# Arquitectura hexagonal (puertos y adaptadores)

## En una frase
Coloca las reglas del negocio en el centro y las conecta con el exterior mediante puertos y adaptadores intercambiables.

## Explicación
La arquitectura hexagonal, también llamada de puertos y adaptadores, separa el núcleo del negocio de todo lo externo: pantallas, bases de datos, servicios de pago, mensajería. El núcleo contiene las reglas y no sabe quién lo llama. Los puertos son contratos o enchufes que describen qué necesita o qué ofrece; los adaptadores son las piezas concretas que conectan esos enchufes con el mundo real. La imagen es una máquina registradora antigua: el mecanismo interno es el mismo y se le pueden acoplar distintos cajones, lectores o impresoras. El beneficio es que se puede cambiar un canal o una base de datos sin reescribir las reglas, y probar el núcleo sin depender de sistemas externos, lo que reduce el costo de cada cambio futuro.

## Ejemplo
Un importador de repuestos arma un bot que cotiza precios. Las reglas de márgenes y equivalencias están en el núcleo. Un adaptador responde por WhatsApp y otro por la web; si mañana se suma un tercer canal, el núcleo no se toca.

## Para su negocio
Le permite ver si su sistema depende de una herramienta puntual, como una planilla o un proveedor de mensajería. Cuando el núcleo está aislado, cambiar de herramienta es una decisión comercial y no una reconstrucción.

## Referencias
- Autor: Alistair Cockburn
- Obra: Hexagonal Architecture (2005)

## Relacionados
[[Arquitectura por capas]] · [[Diseño guiado por el dominio (DDD)]] · [[Pruebas automatizadas]]
