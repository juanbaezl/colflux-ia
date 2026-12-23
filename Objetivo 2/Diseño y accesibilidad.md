---
tipo: tecnico
---
# Diseño y accesibilidad

Esto lo lleva [[Paola Lozano]], que empezó con la arquitectura de información y los referentes. El sistema visual y la accesibilidad los trabajó [[Fabio Rodríguez]], que salió del proyecto ([[2026-12-15 Reunión semanal del equipo]]).

**Qué sigue (15 de diciembre de 2026):** primero la arquitectura de información, comparando el mapa del sitio actual con el propuesto, antes de que empiece el desarrollo del frontend. Falta la reunión con Comunicaciones.

## Wireframe y mockup del home (22 de diciembre de 2026)

[[Paola Lozano]] mostró la versión 0.01 en la [[2026-12-22 Reunión semanal del equipo]]. Todavía puede cambiar, y se valida con el equipo en una reunión de diseño el 23 de diciembre.

- **Referentes:**
  - de Climate TRACE toma la jerarquía centrada en el dato, las pestañas del geoportal y los filtros en lenguaje cotidiano y técnico;
  - de Alianza por los Bosques, el enfoque humano centrado en los pueblos, la navegación por ecosistemas, la lectura progresiva y las descargas con transparencia metodológica.
- **Estructura:**
  - rejilla de 12 columnas a 1.280 px;
  - menú fijo;
  - hero con fotografía;
  - contadores animados de impacto, por ahora con los datos que tiene la plataforma: sitios monitoreados, datos recolectados y usuarios;
  - pestañas de pilares con ventanas modales;
  - historias o blog de la comunidad;
  - franja de aliados;
  - newsletter y footer.
- **Bot:** un **botón flotante** que se queda visible al hacer scroll y al cambiar de pestaña. Lo preguntó [[William Herrera]].
- **Tokens accesibles** según WCAG 2.1 y 2.2 y la **Resolución 1519 de 2020 de MinTIC**. Se aplica lo mínimo, porque el proyecto trabaja con entidades públicas, y **solo al diseño nuevo**, no al actual.
- **Paleta:** viene del manual de marca, con colores más vivos. A [[Milena González]] le pareció intensa. Hay que informarle a Comunicaciones de los ajustes.
- **Tipografía:** Montserrat Bold para títulos, cifras y botones; SemiBold para subtítulos; y Regular para el texto.
- **Móvil:** por debajo de 768 px.
- **Mapa:** una barra de íconos por sector y el mapa con su panel de gráficas, en 6 + 6 columnas.
- **Lo que sigue:**
  - elegir las fotos e íconos que mandó Comunicaciones;
  - responderles el correo con los requisitos de MinTIC;
  - definir si se contrata una empresa o un diseñador.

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
