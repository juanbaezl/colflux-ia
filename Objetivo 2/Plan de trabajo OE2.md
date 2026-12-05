---
tipo: proyecto
fuente: "Plan_trabajo_OE2_Actualizado_Marzo.xlsx (carpeta compartida, OBJETIVO 2/Planeación/Plan de trabajo)"
revisado: 2026-12-02
---
# Plan de trabajo del Objetivo 2

Es el plan oficial de subactividades, en su versión actualizada de marzo de 2026. Asigna los perfiles a cada subactividad. **El perfil de Juan es "Ingeniero de integración IA/API".**

## Subactividades del perfil de integración IA/API

| Subactividad | Fechas del plan | Qué pide | Cómo está hoy |
| --- | --- | --- | --- |
| **2.1.8 Modelo lógico-físico** | sep. 2026 – feb. 2027 | Implementar el esquema SQL y PostGIS en la nube | Ya existe en Django ([[Backend y frontend (código)]]) |
| **2.2.7 Conexión de la API con la base de datos** | sep. 2026 – feb. 2027 | Asegurar la conexión entre la API y la base de datos en la nube | Ya existe |
| **2.2.8 Seguridad inicial** | nov. 2026 – abr. 2027 | Autenticación, autorización y roles básicos | **Hay brechas concretas**: ver [[Hallazgos de seguridad y calidad]] |
| **2.2.9 Prototipo de IA v0** | ene. 2027 – jul. 2027 | Un primer prototipo de IA con respuestas básicas | **Ya existe y va más adelantado** ([[Motor de IA (ia-functions)]]) |
| **2.2.10 Bot de WhatsApp v0** | mar. 2027 – sep. 2027 | Bot preliminar conectado al backend | Hay un bot en Telegram; **WhatsApp no existe** |
| **2.4.3 Integración del LICOR 7810** | sep. 2026 – feb. 2027 | Control automático del analizador de gases | ⚠️ Inesperado para un perfil de IA: hay que aclarar el alcance |
| **2.4.4 Prototipo de hardware v0** | dic. 2026 – may. 2027 | El primer prototipo de hardware para el laboratorio | ⚠️ Lo mismo |

**Ese perfil también aparece asignado, entre 2026 y 2029, a:**
- 2.1.4 catálogo técnico;
- 2.1.7 modelo conceptual;
- 2.1.14 documentación;
- 2.2.1 arquitectura del prototipo;
- 2.2.11 a 2.2.14 pruebas, ajustes, optimización y documentación;
- 2.3.2 a 2.3.14 arquitectura final, **motor de IA generativa**, **bot de WhatsApp final**, *pipeline* entre la IA y la API, pruebas integrales y documentación final, entre 2027 y 2029;
- 2.4.5 a 2.4.9 pruebas, integración del sensor con la plataforma y artículo científico.

## Otros perfiles de IA en el plan

El plan también menciona un **"Coordinador de integración de inteligencia artificial"** y un **"Experto en interfaz IA / UX conversacional"**. Hay que confirmar si alguno corresponde a [[William Herrera]] ([[Preguntas abiertas]]).

### Perfiles de IA en el presupuesto

Salen de la hoja de talento humano del Anexo 3 y del documento de perfiles de tecnología versión 2 (revisados el 3 de diciembre de 2026):

| Código    | Nombre                                                                                   | Función                                                                                                                                            | Dedicación              |
| --------- | ---------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------- |
| **TH082** | Especialista desarrollo AI                                                               | "Desarrollo acople base de datos con consulta AI y dashboard de consulta". La versión 2 de los perfiles lo reformula como "Arquitecto de software" | Media jornada, 24 meses |
| TH081     | Líder desarrollo AI (en la versión 2: coordinador de integración de IA)                  | Liderar el desarrollo de la plataforma de IA y su interfaz, según los hitos del comité científico                                                  | Media jornada, 24 meses |
| TH019     | Experto interface IA (en la versión 2: interfaz IA y UX conversacional)                  | Coordinar la base de datos con la interfaz de IA generativa; bot de WhatsApp y pertinencia cultural                                                | Media jornada, 30 meses |
| TH083     | Desarrolladores de software (en la versión 2: datos/ETL, backend/frontend y nube/DevOps) | Codificación y acople con las bases de datos                                                                                                       | 3 personas, 24 meses    |
| ST001     | Servicio de IA en la nube y mantenimiento                                                | Rubro de servicios tecnológicos                                                                                                                    | —                       |

Por la descripción, William encaja con el TH081 o con el TH019, pero no está escrito.

## Observaciones

- **El plan va atrasado frente a la realidad:** el prototipo de IA y el bot (en Telegram) ya existen desde septiembre de 2026, antes de las fechas del plan (2.2.9 y 2.2.10).
- Algunas fechas pasan del cierre del proyecto (2028). Por ejemplo, 2.3.12 "Implementación TRL6" está en enero de 2029.
- La estandarización de formatos (2.1.6) y los procesos ETL (2.1.9) se le asignan al "Ingeniero de datos ETL", no a Juan. Pero en la reunión le pidieron ayuda con el ETL al equipo de IA ([[2026-12-01 Reunión semanal OB2]]).
- También existen el plan de febrero, un plan del "Equipo de datos" y un plan "Colflux Plataforma Ing", este último organizado por microservicios: biomasa, información secundaria, monitoreo comunitario, geografía y carbono orgánico.

## Sprint de mayo de 2026 (Scrum)

Del 19 al 22 de mayo de 2026, el equipo (Andrea Chaparro, Daniel Ubaque, Alejandra Díaz y Martín Otálora, coordinados por Juan Carlos Benavides y Marian Cabrera) hizo un sprint que **dio origen al diccionario de campo y al primer prototipo**:

1. Transcribieron las entrevistas de campo del 9 al 13 de mayo e hicieron control de calidad de las transcripciones.
2. Armaron el diccionario de lenguaje local en CSV o JSON: término local, descripción e indicador científico con su umbral.
3. Compararon el diccionario con los datos de CH₄ del analizador Picarro.
4. Construyeron un prototipo web en Java y JavaScript (`PrototipoCOLFLUX`).

**Métodos que proponía y nunca se implementaron:** mapeo semántico con ontologías (Word2Vec o BERT), correlación espacio-temporal, análisis de sentimiento del "estado" del ecosistema y un **semáforo de concordancia** entre lo que dice la gente y los datos.

Los entregables de ese sprint son **material directo para el RAG y los embeddings**: transcripciones, glosario de términos de los audios, diccionario de términos de páramo y diccionario de Martín. Están en `OBJETIVO 2/Planeación/Plan de trabajo/Scrum/` (ver [[Recursos y accesos#Carpeta compartida (copia local)]]).

Relacionado: [[Anexo 2 - Documento técnico]]
