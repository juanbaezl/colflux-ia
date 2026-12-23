---
tipo: tecnico
---
# Catálogo de funcionalidades y roadmap

> [!info] Fuente
> Wiki del equipo: el catálogo de funcionalidades (F01 a F63) y el roadmap a 3, 6 y 12 meses, creado el 20 de septiembre de 2026. El catálogo original es `Funcionalidades.pdf` v1.0.0, del 7 de septiembre de 2026. El catálogo **todavía es un borrador sin validar**.

## Catálogo

Tiene 12 categorías. Cada funcionalidad tiene en la wiki su página con objetivo, lo que ya existe en el código y lo que falta.

| Categoría | Funcionalidades |
| --- | --- |
| Geoportal | F01–F08 (F08: geoportal con IA generativa) |
| Datos y carga | F09–F14 (F11: validación y semáforo de calidad) |
| Carbono y estimaciones | F15–F20 |
| Wiki y conocimiento | F24–F28 |
| Visualización y reportes | F29–F35 |
| Monitoreo de red y sensores | F36–F38 (IoT) |
| Alertas y notificaciones | F39–F40 (F40: notificaciones por WhatsApp) |
| Colaboración interinstitucional | F41–F46 |
| **Inteligencia artificial** | **F54** chatbot de WhatsApp territorial · **F55** ingesta multiformato (OCR, PLN, ML) · **F56** indexación y recomendación · **F63** extracción de observaciones cualitativas desde el chat |
| Acceso a la plataforma | **F57** control de acceso por roles (RBAC) · **F58** protección de datos personales (Habeas Data) |
| Addendum del prototipo | **F59** diccionario de campo inverso · **F60** semáforo de aceptación de términos · **F61** motor de inferencia dato↔diccionario · **F62** análisis estadístico exploratorio |

El estado de cada funcionalidad de IA está en [[Motor de IA (ia-functions)#Lo que falta (verificado en el código)]].

## Roadmap

**Criterio:** terminar lo que ya está empezado antes de abrir módulos nuevos.

| Periodo | Foco | Lo que le toca al frente de IA |
| --- | --- | --- |
| **0–3 meses (hasta dic. 2026)** | Cerrar lo empezado: seguridad de la API (**hoy hay endpoints que modifican datos sin autenticación real**), recuperación de contraseña, conectar el formulario "Reportar" (hoy solo guarda en memoria), manual de usuario, apagar la infraestructura que ya no se usa (Render) | **Decidir si se reactiva Insights IA**, que se apagó el 20 de septiembre de 2026 sin causa documentada |
| **3–6 meses (ene.–mar. 2027)** | Módulo de calidad (categorización y trazabilidad), wiki y glosario, GPS en formularios, metadatos metodológicos | **Evaluar si se porta el diccionario de campo inverso** (F59–F61). **Reactivar Insights de forma estable** |
| **6–12 meses (abr.–sep. 2027)** | Módulos nuevos: alertas y WhatsApp, IoT, colaboración interinstitucional, RBAC completo + Habeas Data | **IA ampliada: chatbot de WhatsApp, ingesta multiformato, recomendación** |

**Fuera de alcance:** bonos y mercado de carbono, cuentas institucionales y espacios educativos multimedia.

## Riesgos que pueden mover el roadmap

- **Login o datos abiertos:** el grupo de Nariño pidió que no se pueda acceder a nada sin iniciar sesión, lo que choca con el principio de datos abiertos. Mientras no se resuelva, no se pueden diseñar F19 ni F58.
- **Por qué se apagó Insights:** nunca usó IA. La página mostraba un texto de ejemplo escrito a mano. [[Viviana Bautista]] la deshabilitó el 20 de septiembre de 2026 (commit `9b82c53` del `frontend`) "para no exponer los datos de ejemplo mientras se define el análisis real". No condiciona la elección del proveedor de IA.
- No hay plan de mantenimiento para cuando termine la financiación.
- La meta del proyecto es llegar a **TRL 6 en 2028**.

## Roles de acceso (F57)

> [!important] Lo último decidido: dos roles (7 de diciembre de 2026)
> Según Dani, por solicitud de [[Juan Carlos Benavides]] habrá **solo dos roles: registrado y no registrado**. Cualquiera consulta; solo el registrado sube y descarga archivos completos, y falta un filtro que verifique en el registro si la persona es del proyecto o de los aliados. **Puede cambiar** ([[2026-12-07 Dudas COLFLUX]]). La tabla de abajo es lo que está construido hoy.

Cada nivel incluye los permisos del anterior:

| Nivel | Puede | Pestañas del menú |
| --- | --- | --- |
| Ciudadano | Ver mapas y datos públicos | Inicio, Mapas, Datos |
| Investigador | + Descargar datos | + Modelo de datos |
| Reportador | + Subir datos de campo | + Reportar, Gestión de datos |
| Administrador | + Administrar el equipo y los usuarios | + Equipo |

- El usuario pide su nivel desde el perfil y un administrador lo aprueba en Equipo.
- Hay además un sistema paralelo de **roles de proyecto**: coordinador, investigador y técnico.
- Falta la matriz completa de unos 18 actores territoriales.

> [!note] Registro de usuarios: hay que diseñarlo (22 de diciembre de 2026)
> En la [[2026-12-22 Reunión semanal del equipo]] se vio que los roles no están cerrados:
> - [[Daniel Ubaque]] propuso el flujo del inventario del laboratorio: la persona pide la cuenta con su correo y su entidad, un administrador la aprueba y le llega un correo para crear la contraseña.
> - [[Viviana Bautista]] recordó que hoy hay cuatro niveles, los de la tabla, y que hay que diseñar qué información ve cada uno.
> - [[Milena González]] recordó la decisión de dos roles, y que en el diseño original alguien con un cargo como el de Gerald validaba cada registro, como en AmeriFlux.
>
> **Dani coordina una reunión de diseño**, con [[Paola Lozano]] por la arquitectura de información. Mientras tanto, cualquiera puede inscribirse como ciudadano.

Relacionado: [[Motor de IA (ia-functions)]] · [[Arquitectura y repositorios]]
