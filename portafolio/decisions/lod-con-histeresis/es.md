---
id: MNrgNxCDPQhT9lbsomQm
title: Nivel de detalle con histéresis
excerpt: Tres niveles de detalle según la altura en píxeles, con una banda de ±3 px al cambiar de nivel.
status: draft
order: 1
tags: [decisión, zoom, interfaz]
---

## Contexto

Una actividad de 30 minutos mide pocos píxeles con poco zoom y muchos con mucho zoom. Dibujar siempre el mismo
contenido ocultaría datos o los amontonaría.

## Decisión

El contenido depende de la altura en píxeles: menos de 38 px es LOD 0, de 38 a 85 px es LOD 1 y desde 85 px es LOD 2.
Al cambiar de nivel se exige pasar el umbral por 3 px, según el nivel anterior.

## Consecuencias

- Al hacer zoom en el umbral, la tarjeta no cambia de contenido en cada cuadro.
- Los umbrales son constantes en el código (`src/engine/lod.rs`); no son ajustables por el usuario.
- La función `from_height_with_hysteresis` recibe el nivel anterior como parámetro opcional.
