---
id: QWDlg2A8vYDvl1MCZzcF
title: Motor de coordenadas y lienzo
excerpt: Cómo se organiza el código, cómo se proyectan los minutos a píxeles y qué hay implementado y qué no.
status: draft
order: 1
tags: [arquitectura, rust, egui]
---

## Módulos

El código está en `src/` y se divide por responsabilidad. El motor no depende de la interfaz, por eso se prueba por
separado en `tests/`.

```mermaid
flowchart LR
  app[app.rs<br/>estado y barra superior] --> canvas[ui/canvas<br/>rejilla, cámara, dibujo]
  app --> vp[viewports<br/>opciones, edición, exportación]
  canvas --> engine[engine<br/>coordenadas, LOD, solapes]
  canvas --> model[model<br/>actividad, rango, agenda]
  vp --> export[export<br/>PDF, SVG, encuadre]
  export --> engine
  export --> model
  app --> config[config<br/>ajustes y tema]
```

## Espacio de coordenadas

El eje X reparte el ancho útil en siete columnas iguales (lunes a domingo). El eje Y usa los minutos del día como
número real en `[0, 1440)`, sin casillas de 15, 30 o 60 minutos. `TimelineTransform` guarda el minuto de origen
visible y el factor de escala vertical `sy` (píxeles por minuto), y con ellos convierte minutos a posición y altura.

## Nivel de detalle y solapes

La altura en píxeles de una actividad decide qué se dibuja: barra y hora (LOD 0), título, hora y lugar (LOD 1), o el
detalle con notas, tareas y enlaces (LOD 2). Las actividades que coinciden en un mismo día se ordenan por inicio y se
reparten en carriles; cada una recibe su carril y el total de carriles del grupo.

## Ventanas

La agenda y las opciones usan ventanas nativas (viewports de eframe). La edición de actividades es un diálogo. La
exportación calcula el encuadre automático 16:9 (`ExportFraming`): desde la primera hasta la última actividad, más 30 minutos.

## Estado

- Implementado: lienzo con zoom y desplazamiento, límite de alejamiento, F11, LOD, carriles, edición, exportación a PDF
  y SVG, y pruebas de coordenadas, LOD, solapes y exportación.
- No implementado: guardar la agenda en disco. Las actividades viven en memoria y se parte de una semana de ejemplo.
- Pendiente de mantenimiento: egui/eframe 0.29 y rfd 0.15 están atrasadas respecto a sus últimas versiones.
