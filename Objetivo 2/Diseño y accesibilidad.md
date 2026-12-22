---
tipo: tecnico
---
# Diseño y accesibilidad

Esto lo lleva [[Paola Lozano]], que empezó con la arquitectura de información y los referentes. El sistema visual y la accesibilidad los trabajó [[Fabio Rodríguez]], que salió del proyecto ([[2026-12-15 Reunión semanal del equipo]]).

**Qué sigue (15 de diciembre de 2026):** primero la arquitectura de información, comparando el mapa del sitio actual con el propuesto, antes de que empiece el desarrollo del frontend. Falta la reunión con Comunicaciones.

## Normas de accesibilidad

- Se evalúa con los **56 criterios de MinTIC** y con **WCAG 2.1 y 2.2**. Hay un Excel que indica, por criterio, si se cumple y quién es responsable.
- Muchos colores de marca **no pasan el contraste**. Se propusieron ajustes pequeños, por ejemplo usar `#147A69` en vez de `#198A77`. Falta decidir si los aprueba comunicaciones (Camilo Chica).
- Zonas táctiles de **mínimo 44 px**.
- Hay una **guía para quien publica contenido** (3 páginas, 7 criterios y una lista de chequeo): subtítulos en videos y audios, texto alternativo en imágenes, buen uso de iconos y gráficas.

## Sistema de diseño

- **Versión v0.0.1:** documentación en HTML de los componentes botón, campo de formulario, selector y alerta. Incluye modo claro y oscuro y todos los estados.
- El modo oscuro se activa con la clase `dark` en `<html>`. La idea es conectar los tokens a Tailwind.
- La documentación va a crecer a medida que se rediseñen los flujos.

## Referentes

- **Alianza por los Bosques, Mapa Pueblos:** fichas territoriales, cajas de herramientas interactivas, descargables, cápsulas sonoras, piezas audiovisuales y mapa interactivo.
- **Propuesta:** organizar por territorios, diferenciados con colores, iconos, plantas y animales.

## Para el asistente y el bot

Las respuestas y los componentes del [[Asistente IA y bot]] deben usar estos tokens y cumplir los mismos criterios: contraste, texto alternativo y subtítulos en audios y videos.

## Dónde están los entregables

- Carpeta `Objetivo 2 > Plataforma > Diseño` del SharePoint (ver [[Recursos y accesos]]).
- Dónde publicar la documentación del sistema de diseño se va a definir con [[Daniel Ubaque]].

Fuente: [[2026-12-01 Reunión semanal OB2]].
