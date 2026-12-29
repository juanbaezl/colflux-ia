---
tipo: seguimiento
fecha: 2026-12-28
---
# Avances de William, semana del 28 de diciembre

## Actualización del 29 de diciembre

- **Preguntas:** William terminó de leer las 118. De las 47 que faltaban, 37 están bien y 10 quedan por corregir. El detalle está en [[Auditoría de las preguntas A0#Las 47 que el juez dio por buenas (29 de diciembre de 2026)]].
- **Bloque común:** se deja como lo propone Juan para `un-agente`. Quedan cuatro puntos para revisar juntos, más abajo.
- **Filtro de tema:** queda cubierto con lo que hizo Juan (JEV).
- **Bot de prueba:** `un-agente` corre en el servidor de pruebas de William, separado de la evaluación y de producción. Usa las llaves de William y todavía no está abierto al equipo.
- **Alcance:** hay un avance en la página de la reunión del 29, en `Plataforma / Inteligencia Artificial` de la carpeta del proyecto. El consumo se presenta en tokens y no en precios.
- **Primer mensaje y consentimiento:** hay una propuesta de texto en [[Insumos para lineamientos éticos#Propuesta de primer mensaje y consentimiento (29 de diciembre de 2026)]]. Juan debe confirmar si ya funcionan el borrado a pedido y la ubicación por zona.
- **Medición preliminar:** unos 7.400 tokens por pregunta con `un-agente`, contando el clasificador. Sale de siete preguntas.

### Para revisar entre Juan y William

1. El bloque común no menciona la protección de personas ni la resistencia a la manipulación, que pide el Anexo 2. ¿Qué parte ya la cumple el código?
2. Si un sitio no tiene nombre, el bloque pide dar su número. En la revisión se prefirió el nombre con vereda y municipio (B09 y B14).
3. El bloque pide no responder sobre el mercado de carbono y en la revisión se aceptó una definición corta (L06).
4. Al responder solo con las fuentes, las preguntas básicas del páramo (L01 y L03) dependen de que la wiki tenga esa página.

Además: ¿se cierra el prompt del agente orquestador, ahora que hay un solo agente?

### Propuesta para el equipo, sin acordar

Pruebas del 4 al 8 de enero con `un-agente`, en un servidor y con llaves de COLFLUX.

## Hecho

- Auditoría de 71 de las 118 preguntas: 16 sin problema y 55 con algo por corregir (20 graves, 19 medias y 32 bajas). El detalle está en [[Auditoría de las preguntas A0]].
- Inventario de los 10 prompts actuales, tomado de `main` (commit `633e716`). Sigue vigente: `main` no ha cambiado.
- Página «Prompts de los agentes», mostrada en la reunión del 22, lista para subir a la carpeta del proyecto.
- Propuestas de artículo sobre data lake y data warehouse, con sus artículos de apoyo.

## Esta semana

| Tarea | Fecha | OpenProject |
|---|---|---|
| Bloque común de los prompts (hecho: se usa el de Juan) | lunes 28 | 721 |
| Filtro de tema (hecho por Juan) | martes 29 | 722 |
| Agente de datos | miércoles 30 | 723 |
| Propuesta de secciones públicas de la wiki | martes 29 | 724 |
| Leer las 47 preguntas que el juez dio por buenas (hecho el 29) | martes 29 y miércoles 30 | 110 |

William escribe y audita los prompts; Juan los integra en el motor modular.

## Lo que necesita de Juan

- ~~La rama `feat/arquitectura-modular` en GitHub, para probar los prompts.~~ Ya está (29 de diciembre).
- El formato en que prefiere recibirlos.
- El orden de integración: el PR 21 de `ia-functions` tiene conflictos con `main` y cambia `agent_orchestrator.py`, igual que `feat/linea-base-bot`.
