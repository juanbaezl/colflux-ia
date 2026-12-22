---
tipo: objetivo
coordinacion: "[[Milena González]]"
---
# Objetivo 2 — Desarrollo tecnológico

Centraliza, estandariza y pone a disposición toda la información científica e histórica de COLFLUX en una plataforma tecnológica. Lo coordina [[Milena González]].

**Meta ampliada:** reunir en una sola plataforma toda la información de carbono que exista en Colombia, no solo la de los [[Aliados]], y ponerla a disposición de todos los usuarios.

## Frentes del equipo

| Frente | Personas conocidas |
| --- | --- |
| **Datos** | [[Andrea Chaparro]], [[Jenny Díaz]], [[Martín Otálora]] |
| **Inteligencia Artificial** | [[William Herrera]], Juan Baez |
| **Desarrollo** | [[Daniel Ubaque]] (nube, GitHub e infraestructura), [[Viviana Bautista]] (carga y validación de datos) |
| **Diseño** | [[Paola Lozano]]. [[Fabio Rodríguez]] salió del proyecto ([[2026-12-15 Reunión semanal del equipo]]) |

> [!note] Cómo se ha trabajado hasta ahora
> El organigrama está desactualizado. Hasta diciembre de 2026 todos trabajaban en todo, porque no había profesionales para cada frente. Con la llegada del equipo de IA y de diseño, la idea es repartir mejor el trabajo. (Fuente: [[2026-12-01 Reunión de inicio]].)

## Actividades

1. **Actividad 2.1 — Base de datos.** Recopilar y estructurar:
   - los datos históricos de carbono del laboratorio de la PUJ, de proyectos anteriores como Ecopetrol y SWAMP;
   - los nuevos monitoreos de los [[Aliados]];
   - fuentes externas como IDEAM y RENARE.

   **Estado:** la carga por plantillas ya funciona, pero la mayoría de las fuentes siguen pendientes (3 de 29 completas) y falta la validación de calidad. Ver [[Carga de datos y plantillas]]. Los aliados todavía no han enviado datos.
2. **Actividades 2.2 y 2.3 — Prototipo y despliegue.** Construir la plataforma `colflux.com` y ponerla en producción. Aquí trabajan juntos diseño, IA y datos.

**Requisitos generales:**
- Ingesta multiformato: audios, archivos e imágenes. La plataforma está pensada para uso territorial.
- Diseño intuitivo e información accesible, para que a los actores territoriales les interese usarla.

## Productos

Están en rediseño con [[Paola Lozano]].

- [[Geoportal]]: el producto principal.
- [[Dashboard]]
- [[Wiki COLFLUX]]
- [[Asistente IA y bot]]: es el centro del trabajo del frente de IA.

## Técnico

- [[Stack técnico]]
- [[Arquitectura y repositorios]]
- [[Motor de IA (ia-functions)]]: el punto de partida del frente de IA
- [[Backend y frontend (código)]]
- [[Hallazgos de seguridad y calidad]]
- [[Plan de trabajo OE2]]: subactividades y fechas oficiales
- [[Infraestructura y proveedores de IA]]
- [[Catálogo de funcionalidades y roadmap]]
- [[Carga de datos y plantillas]]
- [[Diseño y accesibilidad]]
- [[Retos técnicos]]

## Ritmo de trabajo

- **Reunión semanal del Objetivo 2:** martes de 11:30 a. m. a 1:00 p. m., en Teams, hasta el 31 de diciembre de 2026. Cada persona cuenta sus avances de la semana. Hay que firmar la lista de asistencia.
- Las próximas fechas, incluida la reunión presencial del 18 de diciembre, están en [[2026-12-15 Reunión semanal del equipo#8. Próximas reuniones]]. Las de la última semana de diciembre, en [[2026-12-22 Reunión semanal del equipo#Próximas reuniones]].
- **Acta semanal (desde el 22 de diciembre de 2026):**
  - [[Milena González]] la llena durante la reunión, con lo acordado, si se cumplió, qué lo impidió y lo de la semana siguiente;
  - todos la firman al final, y queda en la carpeta «Actas de reunión» del OneDrive;
  - las reuniones se graban para que [[Juan Carlos Benavides]] pueda verlas ([[2026-12-22 Reunión semanal del equipo#1. Nuevo formato de acta (Milena)]]).
- Hay un grupo de WhatsApp del equipo para dudas rápidas.
- **Inducción del frente de IA (diciembre de 2026):** las dos primeras semanas son para tomar contexto. Las dudas se llevan en forma de **cuestionario** y se responden punto por punto en reuniones, como hizo el equipo de diseño. La primera es el lunes 7 de diciembre ([[2026-12-02 Revisión de la plataforma]]).
