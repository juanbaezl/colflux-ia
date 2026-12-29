---
tipo: seguimiento
---
# Preguntas abiertas

Son dudas detectadas al armar la base. Cuando una se resuelve, el dato pasa a su nota y la pregunta se tacha aquí, indicando de dónde salió la respuesta.

## Técnicas

Las que van a la reunión del lunes 7 de diciembre están ordenadas por persona en [[2026-12-07 Cuestionario técnico]]. El 3 de diciembre de 2026 Juan revisó la lista y decidió cuáles se preguntan.

### Abiertas

- ~~**Banco de preguntas** con que se ha probado el asistente (`pruebas-ia/bateria.py`)~~ **Resuelta (9 de diciembre de 2026):** Dani compartió el documento con la batería de 55 preguntas y sus criterios ([[Batería de pruebas del asistente]]). Siguen pendientes las bases de reentrenamiento y de fallos que mencionó el 7 de diciembre ([[2026-12-07 Dudas COLFLUX]]).
- **¿Cuánto tiempo se deben guardar las conversaciones del chat?** Se define en la reunión con jurídica del **14 de diciembre de 2026** ([[2026-12-07 Dudas COLFLUX]]). Hoy `messages` guarda el texto completo de cada turno para siempre, sin forma de pedir que se borre. ¿Se define un plazo (por ejemplo, 90 días) o se anonimiza después de un tiempo? Hay que decidirlo con el equipo de ética y con jurídica ([[Motor de IA (ia-functions)#Lo que falta (verificado en el código)]], [[Insumos para lineamientos éticos]]).
  - **Sigue abierta después del 14 de diciembre de 2026:** la reunión se centró en el uso de los datos y los formatos de autorización. En lo que se contó al equipo no hubo un plazo ([[2026-12-15 Reunión semanal del equipo]]).
  - **Decisión del frente de IA (Respuesta de Juan, 7 de diciembre de 2026):** sin esperar a jurídica, se diseña con **anonimización**, **borrado de chats e información a pedido del usuario**, **borrado periódico configurable** (para ajustarlo a lo que digan los abogados) y el criterio de que **si se roban la base de datos, no se vean datos relevantes**. Detalle en [[Insumos para lineamientos éticos#Decisiones de diseño del frente de IA]].
- **¿Qué versión de `anyio` corre en producción?** La 4.16 tumbó el servidor MCP en el entorno de pruebas ([[Hallazgos de seguridad y calidad#Hallazgos de la línea base A0]]).
- **Validaciones del bot** para darse por aceptado (TRL 6, comité científico, DTI): queda para la semana del 14 de diciembre. **22 de diciembre de 2026:** [[Andrea Chaparro]] va a documentar qué requisitos se cumplen y cuáles faltan para el TRL 5 o 6 ([[2026-12-22 Reunión semanal del equipo]]).
- **¿Qué secciones de la wiki son públicas, y quién las marca?** La decisión técnica ya está (indexar solo lo público), pero falta que el equipo lo confirme sección por sección y defina quién decide. La planteó [[William Herrera]] el 22 de diciembre de 2026 ([[Wiki COLFLUX#Qué puede leer el asistente]]).
- **¿Qué texto de consentimiento usa el bot, desde cuándo se pide y dónde queda guardada la respuesta?** Hay una maqueta para discutir ([[Insumos para lineamientos éticos#Lo que salió de jurídica (14 de diciembre de 2026)]]), y el director pidió además un registro con firma ([[2026-12-22 Reunión semanal del equipo]]). **29 de diciembre de 2026:** hay una propuesta de texto, sin validar ([[Insumos para lineamientos éticos#Propuesta de primer mensaje y consentimiento (29 de diciembre de 2026)]]).
- **¿Cuántos roles va a tener la plataforma, y quién aprueba cada registro?** Lo último decidido eran dos roles, pero el 22 de diciembre de 2026 se vio que hay que diseñarlo de nuevo ([[Catálogo de funcionalidades y roadmap#Roles de acceso (F57)]]).

- **¿Cuánto tiempo guarda TypeSafe las preguntas que recibe JEV?** Según sus condiciones, consultadas el 21 de diciembre de 2026, no entrena modelos con ellas sin permiso, pero el plazo no está publicado. Hay que resolverlo antes de usar `un-agente` con personas reales.
- **¿Qué se exige en RC1.1, RC2.2 y L08 del banco?** Fallan por la regla y no claramente por el bot. En RC2.2, por ejemplo, el banco espera que «3,2 umol» se tome como µmol/m²/s, y el bot vuelve a preguntar la unidad completa (28 de diciembre de 2026).
- **¿Se incluyen las plantillas de carga de la wiki en lo que lee el bot?** Están en una sección interna ([[Wiki COLFLUX#Qué puede leer el asistente]]).

### Para más adelante

- ¿Hay presupuesto para pasar de las capas gratuitas a APIs de pago? Primero hay que hacer las pruebas y tener métricas; después se pregunta. Dani dijo que un gasto así, por ejemplo USD 20 al mes en tokens, se aprueba más rápido si está documentado ([[2026-12-02 Revisión de la plataforma]]).
- **Cuando arranque el ETL** (Respuesta de Juan, 7 de diciembre de 2026): por ahora el frente de IA no entra ahí. Quedan abiertas:
  - la rama `feature/test-vivi` (mapeo de columnas con IA): si se integra, quién la retoma y qué le falta ([[Carga de datos y plantillas#Dónde entra la IA]]);
  - cómo funciona hoy el ETL: el recorrido de bronce a la promoción, la importación en hilos, el Excel con varias hojas (`hoja` vacía en `ia-carga`) y las coordenadas planas ([[Carga de datos y plantillas]], [[Hallazgos de seguridad y calidad]]);
  - qué unidad canónica tiene cada tipo de dato y si se sigue el IPCC o FLUXNET (detalle en [[2026-12-07 Cuestionario técnico]]);
  - los conjuntos de RENARE: plantilla y hojas, mapeo manual de referencia, ubicación de los sitios y propósito ([[Carga de datos y plantillas#Los conjuntos "fácil" y "difícil"]]);
  - las bases armonizadas del Objetivo 1, los datos de los aliados y los estándares para que el IDEAM los oficialice.

### Resueltas

- ~~¿El bot puede responder con conocimiento general o solo con sus fuentes?~~ **Resuelta (28 de diciembre de 2026):** solo con sus fuentes, por decisión de Juan. Si no traen la respuesta, lo dice ([[Motor de IA (ia-functions)#Un solo agente (28 de diciembre de 2026)]]).
- ~~¿Prometheus y Grafana van o no?~~ Sí, en versión liviana para la infraestructura; el consumo de IA se mide con un flujo propio, sin Langfuse (decisión de Juan, 7 de diciembre de 2026). Ver [[Infraestructura y proveedores de IA#Monitoreo: Prometheus y Grafana frente a Langfuse]].
- ~~¿Conviene separar lo público de lo interno en la wiki que indexa el asistente?~~ Sí: **el asistente indexa solo lo público** (`conocimiento/`, `social/`, `faq/`, `guias/`, `institucional/`, `roles/`) (decisión de Juan, 7 de diciembre de 2026). Ver [[Motor de IA (ia-functions)#RAG y embeddings]].
- ~~¿Qué modelo de Whisper corre en producción?~~ `small` (Respuesta de Juan, 7 de diciembre de 2026).
- ~~¿Qué versión del diccionario de campo está cargada?~~ La **v2**, con las reglas cuantitativas (Respuesta de Juan, 7 de diciembre de 2026).
- ~~¿Es intencional que el asistente le muestre a cualquiera lo que otros suben?~~ **Todos pueden consultar, pero sin las coordenadas del dispositivo:** se muestra la zona del reporte (por ejemplo, Chingaza) y no el punto exacto donde se tomó (Respuesta de Juan, 7 de diciembre de 2026). Ver [[Hallazgos de seguridad y calidad]], hallazgo 7.
- ~~¿Cómo y cuándo pasan a la plataforma las mediciones dictadas por chat, y quién las valida?~~ **Lo decide el frente de IA:** hay que diseñar el flujo. Cómo está hoy en el código: [[Motor de IA (ia-functions)#Mediciones dictadas por chat]] (Respuesta de Juan, 7 de diciembre de 2026).
- ~~¿Qué nombre y qué tono va a tener el asistente?~~ Por ahora se mantiene el actual (Respuesta de Juan, 7 de diciembre de 2026).
- ~~¿Con qué opción se hace WhatsApp?~~ Con la **API de Meta directa**. La implementación empieza cuando [[Juan Carlos Benavides]] dé acceso a la cuenta (Respuesta de Juan, 7 de diciembre de 2026).
- ~~¿Hay que justificar las diferencias con el Anexo 2?~~ Por ahora no. Cambios confirmados: **AWS en lugar de Google Cloud**, y se van a implementar **Redis** (al menos en la parte del frente de IA) y **WhatsApp** (Respuesta de Juan, 7 de diciembre de 2026). Ver [[Anexo 2 - Documento técnico#Lo planeado frente a lo que existe]].
- ~~¿Qué ve cada rol en el bot?~~ **Los dos pueden consultar todo;** con sesión se puede además descargar y reportar (Respuesta de Juan, 7 de diciembre de 2026).
- ~~¿El bot traduce el dato científico al lenguaje de la comunidad?~~ Sí: hoy se está entrenando para que después el bot tenga el **lenguaje propio de cada comunidad y zona** (Respuesta de Juan, 7 de diciembre de 2026).
- ~~¿Para qué se usan las fotos que sube cualquiera por el chat?~~ Por ahora, para **entrenar cómo ve y cómo interpreta** el asistente (Respuesta de Juan, 7 de diciembre de 2026).
- ~~¿Qué dicen las recomendaciones de la DTI y cuándo es la revisión de vulnerabilidades?~~ Son 17; resumen en [[Infraestructura y proveedores de IA#Recomendaciones de la DTI]]. La revisión se hará más adelante, sin fecha exacta ([[2026-12-07 Dudas COLFLUX]]).
- ~~¿De qué depende usar un modelo local o un LLM por API?~~ **Lo decide el equipo**, siempre que funcione y se solicite. Corrige lo anotado antes ("no depende del equipo") ([[2026-12-07 Dudas COLFLUX]]).
- ~~¿Sigue en pie vincular la cuenta de la plataforma con Telegram?~~ Sí: el inicio de sesión desde WhatsApp o Telegram va a existir; falta definir cómo (quizás por correo) ([[2026-12-07 Dudas COLFLUX]]).
- ~~¿Cuánto se autorizó el 1 de diciembre para el segundo prototipo y en qué máquinas?~~ No se pregunta: se mencionaron unos créditos específicos y falta ver cómo repartirlos; ya se habló suficiente (3 de diciembre de 2026).
- ~~¿Quiénes son el diseñador y la programadora que entraron al frontend hace un mes?~~ [[Fabio Rodríguez]] y [[Paola Lozano]].
- ~~¿Por qué se apagó Insights IA?~~ Nunca usó IA: era un texto de ejemplo. Se deshabilitó para no exponer datos de ejemplo. El commit es `9b82c53` del `frontend`, no `7acfa13` como decía antes ([[Catálogo de funcionalidades y roadmap]]).
- ~~¿El chat falla en `https://colflux.com` por la ruta `http:/ia`?~~ No: funciona en producción (3 de diciembre de 2026).
- ~~¿Qué valor tiene `VITE_API_URL` en el `.env` del servidor?~~ No importa por ahora: con todo en una sola máquina apunta a ese mismo servidor, y cambiará cuando se separen las máquinas.
- ~~¿Quién debe revisar una carga mapeada por IA antes de importarla?~~ Hoy el mapeo se hace a mano. La idea es automatizar el flujo y dejar una aprobación manual ([[Carga de datos y plantillas]]).
- ~~¿Se reproyectan los sitios que vienen en EPSG 4686 o 4674?~~ No hace falta preguntarlo: la diferencia con 4326 es de centímetros. Lo que importa es si llegan coordenadas planas, y eso quedó dentro de la pregunta del ETL ([[Carga de datos y plantillas#Listas de valores]]).
- ~~¿Cuál es el conjunto "difícil" de RENARE?~~ Lo dicen las carpetas: el fácil es La Clara y Suebrá, y el difícil es Recuperación de suelos degradados (Finagro) ([[Carga de datos y plantillas#Los conjuntos "fácil" y "difícil"]]).
- ~~¿Qué modelo se usa para analizar imágenes, y qué `LLM_PROVIDER` está activo?~~ Gemini Flash para las imágenes; Cerebras como principal y Groq de respaldo (lo dijo Dani en la [[2026-12-02 Revisión de la plataforma]]).
- ~~¿Dónde se guarda la información no estructurada (fotos)?~~ Los archivos del chat van a un bucket de Lightsail, y los documentos indexados a Postgres + pgvector ([[Motor de IA (ia-functions)]]).
- ~~¿Se puede cambiar el modelo de embeddings por uno multilingüe?~~ El código ya soporta `multilingual-e5-base` y reindexa solo (spec `embeddings-espanol.md`). ~~¿Cuál `EMBEDDING_MODEL` corre en producción?~~ `multilingual-e5`, con fragmentos de unos 900 caracteres (Dani, [[2026-12-02 Revisión de la plataforma]]).
- ~~¿Quiénes son "los chicos" con los que se trabajó la estructura de datos la mañana del 1 de diciembre?~~ Probablemente el frente de datos: [[Andrea Chaparro]] y [[Jenny Díaz]] presentaron sus pruebas de carga en la [[2026-12-01 Reunión semanal OB2]].
- ~~¿Qué stack tiene el backend?~~ Django + DRF + PostGIS en AWS Lightsail ([[Stack técnico]], según la wiki).
- ~~¿En qué repositorios están el asistente y el bot de Telegram?~~ Los dos en [`ia-functions`](https://github.com/colflux/ia-functions) ([[Motor de IA (ia-functions)]]).
- ~~¿Ya existe un modelo de datos unificado?~~ Sí: hay entidades y plantillas por metodología. Ver [[Carga de datos y plantillas]] ([[2026-12-01 Reunión semanal OB2]]).
- ~~¿La carga usa capas tipo medallion?~~ Es una propuesta escrita en la wiki (bronce, plata, oro), todavía no decidida. Lo que se implementó de verdad entra en la pregunta del ETL ([[Carga de datos y plantillas]]).
- ~~¿Qué es la plantilla "MOM"?~~ Materia orgánica muerta (wiki).
- ~~¿Qué es RENARE?~~ El Registro Nacional de Reducción de Emisiones de GEI ([[Carga de datos y plantillas#RENARE y datos externos]]).
- ~~¿Qué servicios de nube se decidió comprar el 1 de diciembre?~~ Se autorizaron créditos de AWS para el segundo prototipo, para crear entre una y tres máquinas ([[Infraestructura y proveedores de IA#Infraestructura actual y próxima fase]]).
- ~~¿Qué proveedor de WhatsApp?~~ El Anexo 2 define la API oficial de WhatsApp Business de Meta a través de un proveedor autorizado (Twilio, Vonage o 360dialog) ([[Anexo 2 - Documento técnico]]). Cuál de ellos sigue abierto, arriba.
- ~~¿Hay restricciones para usar herramientas abiertas o gratuitas?~~ No. Depende de lo que defina la arquitectura (Milena, [[2026-12-02 Revisión de la plataforma]]).

## Personas y aliados

- ¿Cuál es el correo de [[Juan Carlos Benavides]]?
- ~~¿Cuáles son los apellidos de Paola y Fabio?~~ Lozano y Rodríguez, según los nombres en Teams. Faltan sus correos.
- ~~¿Quiénes componen el frente de Datos?~~ [[Andrea Chaparro]], [[Jenny Díaz]] y [[Martín Otálora]], que define los valores y límites de cada atributo ([[2026-12-15 Reunión semanal del equipo]]).
- ¿Quiénes son **Gerald, Alejo, Jonas, Edna, María y Juliana**, que se mencionaron en la reunión semanal? Ver [[Directorio#Otras personas mencionadas]]. (Martín ya está identificado: [[Martín Otálora]].)
- El plan de trabajo tiene los perfiles "Coordinador de integración IA" y "Experto en interfaz IA / UX conversacional". ~~¿Alguno es [[William Herrera]]?~~ Sí, es el coordinador, TH081 (confirmado por Juan, 17 de diciembre de 2026). ¿Quién ocupa el otro? En el presupuesto son el TH081 (líder de IA) y el TH019 (interfaz IA y UX conversacional) ([[Plan de trabajo OE2#Perfiles de IA en el presupuesto]]).
- ~~En la reunión semanal, ¿quién preguntó por el certificado SSL?~~ Fue [[William Herrera]] (lo confirmó Juan).
- ~~¿Cuál es el nombre exacto de "la corporación del medio ambiente"? ¿En qué zonas trabaja cada aliado?~~ Es la **CDA** (corporación ambiental de Guainía, Guaviare y Vaupés), según el Anexo 2 y las actas de comité. Las zonas están en [[Aliados#Zonas de trabajo]] (revisado el 3 de diciembre de 2026).
- De las 15 preguntas candidatas de la sección 14 de [[Documentos#Exploración del proyecto|Exploración del proyecto]], pasaron al cuestionario las 5, 7, 9, 12 y 14, reformuladas como las preguntas 21 a 25 de [[2026-12-07 Cuestionario técnico]]. La 4 quedó resuelta (hay que migrar a WhatsApp). Las 3 y 6 tampoco se preguntan, como el resto, por ahora (3 de diciembre de 2026).
