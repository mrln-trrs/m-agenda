---
id: dV87AgBMP0ywj7KVOWf6
title: M-Agenda — planificador semanal de escritorio en Rust con lienzo vectorial y zoom
excerpt: Planificador semanal de escritorio con lienzo vectorial continuo, nivel de detalle por zoom y exportación 16:9 a PDF y SVG. Estado experimental.
status: draft
name: M-Agenda
summary: Agenda semanal de escritorio en Rust, con lienzo vectorial continuo, zoom con nivel de detalle y exportación 16:9.
projectStatus: active
stack: [Rust, egui, eframe, printpdf, chrono, serde]
repoUrl: https://github.com/mrln-trrs/m-agenda
startedAt: 2026-09-04
sections: [architecture, decisions]
---

Una agenda con casillas fijas obliga a redondear la hora. **M-Agenda** (Chronovex) dibuja la semana sobre un lienzo
continuo: los siete días en el eje X y los minutos del día en el eje Y, como valor real. Al acercar o alejar el zoom,
cada actividad muestra más o menos detalle.

El proyecto es **experimental** (v0.2.0). La interfaz, el motor de coordenadas y los exportadores funcionan y tienen
pruebas. La agenda todavía no se guarda en disco: al cerrar la aplicación se pierden las actividades.

- **Lienzo:** minutos continuos, rejilla adaptativa y actividades simultáneas repartidas en carriles.
- **Zoom:** tres niveles de detalle (LOD 0, 1 y 2) con histéresis de ±3 px para evitar parpadeo.
- **Exportación:** PDF vectorial con `printpdf` y SVG de 1920×1080, con encuadre automático 16:9.
- **Ventanas:** agenda y opciones en ventanas nativas de eframe; edición de actividades en un diálogo.
- **Pruebas:** coordenadas, LOD, solapamientos y exportación vectorial. Sin integración continua.
