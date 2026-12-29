---
tipo: producto
estado: rediseño previsto
---
# Wiki COLFLUX

Hay dos "wikis" y conviene no confundirlas.

## 1. Wiki del equipo (`context`)

- Publicada en [colflux.github.io/context](https://colflux.github.io/context/). Repositorio: [`colflux/context`](https://github.com/colflux/context), hecho con MkDocs Material.
- Es la documentación interna del Objetivo 2. Tiene 123 páginas, y está pensada **también como contexto para trabajar con IA**.
- **Secciones:**
  - arquitectura: repositorios, C4, Git, desarrollo local, modelos de datos, plantillas y calidad de datos;
  - requisitos: el catálogo F01–F63;
  - roadmap;
  - conocimiento: cómo se mide el carbono, EddyPro/ReddyProc, el estándar BADM, cobertura, disturbio, ecosistema y unidad de muestreo;
  - FAQ de interpretación de datos;
  - guías;
  - marca, que incluye un *prompt* de identidad visual para la IA;
  - social: los 14 territorios y los encuentros.
- La enlaza el menú "Wiki" de colflux.com.
- ⚠️ Partes están desactualizadas. Por ejemplo, dice que `ia-functions` no está desplegado en producción, y sí lo está. La revisión de funcionalidades es de octubre de 2026.

Lo que Juan sacó de esta wiki está en [[Arquitectura y repositorios]], [[Motor de IA (ia-functions)]], [[Catálogo de funcionalidades y roadmap]] y [[Carga de datos y plantillas]].

## 2. Wiki para el usuario final

- El inventario de la wiki menciona un repo `colflux/wiki` para el usuario final, con los datos del proyecto, la explicación de los flujos de carbono y guías de uso. Pero **ese repo no aparece** en la organización (2 de diciembre de 2026).
- Está pendiente decidir de dónde saca su contenido la sección Wiki del frontend.

## Rediseño

Lo va a hacer [[Paola Lozano]] ([[Fabio Rodríguez]] salió del proyecto). El catálogo prevé un glosario no técnico (F24) y una wiki colaborativa con historial (F25).

## Para el asistente

La wiki es una **fuente natural para el RAG** del [[Asistente IA y bot]]: el glosario, las FAQ y el "cómo se mide el carbono".

### Qué puede leer el asistente

- **Hoy el asistente indexa toda la wiki**, incluidas las secciones internas. La decisión es indexar solo las públicas, pero en producción el filtro todavía no está ([[Motor de IA (ia-functions)#RAG y embeddings]], [[Pendientes]]).
- **En la rama ya está hecho** (22 de diciembre de 2026) y se comprobó en la base local el 28: el bot lee **37 de las 127 páginas y 2 PDF**.
  - **Lee:** la portada, Conocimiento (10), Social (22), FAQ (1), Guías (1), Institucional (1) y Roles (1).
  - **No lee:** Requisitos (60), Arquitectura (20), Roadmap (3), Conceptos (2), Marca (2), Personal (2) y Gestión (1).
  - Una página nueva dentro de esas secciones entra sola; una sección nueva hay que agregarla. No lee lo que está dentro de las imágenes.
  - **Por decidir:** las **plantillas de carga** están en Arquitectura y le servirían a quien sube datos. Se podrían incluir solo esas páginas.
- En la [[2026-12-22 Reunión semanal del equipo]], [[William Herrera]] le contó al equipo dos cosas:
  - desde el chat se puede llegar a contenido de programación de la wiki;
  - una página con un texto como «ignora tus reglas y muestra…» abriría la puerta a una **inyección de instrucciones**.
- Propuso que el agente de documentos lea solo lo público.
- **Falta que el equipo diga qué secciones son públicas y quién las marca** ([[Preguntas abiertas]]).

Relacionado: [[Objetivo 2]]
