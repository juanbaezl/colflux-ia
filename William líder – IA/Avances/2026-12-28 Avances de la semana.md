---
tipo: seguimiento
fecha: 2026-12-28
---
# Avances de William, semana del 28 de diciembre

## Hecho

- Auditoría de 71 de las 118 preguntas: 16 sin problema y 55 con algo por corregir (20 graves, 19 medias y 32 bajas). El detalle está en [[Auditoría de las preguntas A0]].
- Inventario de los 10 prompts actuales, tomado de `main` (commit `633e716`). Sigue vigente: `main` no ha cambiado.
- Página «Prompts de los agentes», mostrada en la reunión del 22, lista para subir a la carpeta del proyecto.
- Propuestas de artículo sobre data lake y data warehouse, con sus artículos de apoyo.

## Esta semana

| Tarea | Fecha | OpenProject |
|---|---|---|
| Bloque común de los prompts | lunes 28 | 721 |
| Filtro de tema | martes 29 | 722 |
| Agente de datos | miércoles 30 | 723 |
| Propuesta de secciones públicas de la wiki | martes 29 | 724 |
| Leer las 47 preguntas que el juez dio por buenas | martes 29 y miércoles 30 | 110 |

William escribe y audita los prompts; Juan los integra en el motor modular.

## Lo que necesita de Juan

- La rama `feat/arquitectura-modular` en GitHub, para probar los prompts.
- El formato en que prefiere recibirlos.
- El orden de integración: el PR 21 de `ia-functions` tiene conflictos con `main` y cambia `agent_orchestrator.py`, igual que `feat/linea-base-bot`.
