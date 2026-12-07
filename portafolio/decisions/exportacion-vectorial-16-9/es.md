---
id: wS6i3VImCN9Bgl0c7bef
title: Exportación vectorial en 16:9 con encuadre automático
excerpt: PDF y SVG sin imágenes rasterizadas, en una lámina 16:9 que cubre solo las horas con actividad.
status: draft
order: 2
tags: [decisión, exportación, pdf, svg]
---

## Contexto

La agenda debe poder compartirse o imprimirse sin perder nitidez. Un día completo de 24 horas deja mucho espacio vacío
si solo hay actividades por la tarde.

## Decisión

Se exporta a una lámina 16:9 de una página, solo con vectores. El PDF usa `printpdf` con Helvetica estándar; el SVG
mide 1920×1080 y se recorta al área visible. El encuadre va desde la primera hasta la última actividad de la semana,
con 30 minutos de margen y un rango mínimo de una hora.

## Consecuencias

- La salida es nítida a cualquier tamaño y no incrusta fuentes ni imágenes.
- Con Helvetica estándar no se incrustan fuentes propias.
- En la versión 0.2.0 se migró a `printpdf` 0.13, lo que cerró un aviso de seguridad de `lopdf`. Los textos se recortan
  por caracteres y no por bytes, para que los títulos con tildes no provoquen un pánico.
- Una prueba escribe el PDF en disco y verifica la cabecera `%PDF`, el tamaño y la fuente.
