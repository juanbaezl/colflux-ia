---
tipo: seguimiento
---
# Preguntas abiertas

Son dudas detectadas al armar la base. Cuando una se resuelve, el dato pasa a su nota y la pregunta se tacha aquí, indicando de dónde salió la respuesta.

## Técnicas

Las que van a la reunión del lunes 7 de diciembre están ordenadas por persona en [[2026-12-07 Cuestionario técnico]]. El 3 de diciembre de 2026 Juan revisó la lista y decidió cuáles se preguntan.

### Abiertas

- ¿Qué dicen exactamente las recomendaciones de seguridad y de IA de la DTI? ¿Cuándo es la revisión de vulnerabilidades? **Hay que pedirlas** ([[Infraestructura y proveedores de IA#Infraestructura actual y próxima fase]]).
- ¿**De qué depende** usar un modelo local (con GPU propia) o un LLM por API? La decisión no depende del equipo sino de lineamientos de más arriba. Lo que sirve saber es qué criterios pesan: costo, privacidad de los datos, capacidad u otros ([[Infraestructura y proveedores de IA#Infraestructura actual y próxima fase]]).
- ¿Qué modelo de Whisper corre en producción? Juan sabe que es `small`; se deja por si acaso ([[Motor de IA (ia-functions)#Transcripción con Whisper]]).
- ¿Qué versión del **diccionario de campo** está cargada en producción? Es el diccionario del asistente, no el glosario de Whisper; la v2 trae las reglas cuantitativas ([[Motor de IA (ia-functions)#RAG y embeddings]]).
- **Pedir el banco de preguntas** con que se ha probado el asistente (`pruebas-ia/bateria.py`) y las bases de reentrenamiento y de fallos. Dani dice que la evaluación ha sido manual y va a compartir un anexo con el flujo ([[Motor de IA (ia-functions)]]).
- ¿Conviene **separar lo público de lo interno** en la wiki que indexa el asistente? ([[Motor de IA (ia-functions)#RAG y embeddings]])
- ¿Sigue en pie **vincular la cuenta de la plataforma con Telegram**, para subir archivos y registrar mediciones desde el bot? ([[Motor de IA (ia-functions)#Bot de Telegram y grupos de observación]])
- **¿Es intencional que el asistente le muestre a cualquiera lo que otros suben?** Hoy cualquier persona, incluso sin sesión en la web o por Telegram, puede:
  - pedir la lista de **todos** los archivos subidos;
  - ver la **ubicación desde donde se subió cada uno**, incluidas las coordenadas del dispositivo con su precisión en metros.

  Además del tema de privacidad, listar todo sin filtro puede generar carga innecesaria en el servidor y gastar tokens. Si no es intencional: ¿se limita la lista a quien subió el archivo o a reportadores, se quitan del índice las coordenadas del dispositivo y se pagina la lista? ([[Motor de IA (ia-functions)#Subida de archivos desde el chat]])
- **¿Cuánto tiempo se deben guardar las conversaciones del chat?** Hoy `messages` guarda el texto completo de cada turno para siempre, sin forma de pedir que se borre. ¿Se define un plazo (por ejemplo, 90 días) o se anonimiza después de un tiempo? Hay que decidirlo con el equipo de ética y con jurídica ([[Motor de IA (ia-functions)#Lo que falta (verificado en el código)]], [[Insumos para lineamientos éticos]]).
- ¿La rama `feature/test-vivi` (mapeo de columnas con IA) se va a integrar? ¿Quién la retoma y qué le falta? ([[Carga de datos y plantillas#Dónde entra la IA]])
- ¿Cómo y cuándo pasan a la plataforma las **mediciones dictadas por chat** (`mediciones_chat`, estado `pendiente_etl`)? ¿Quién las valida? Falta un endpoint de escritura con campo de origen en el backend. Confirmar también que, si alguien sube una foto de una medición, **la foto se guarda pero el valor no se registra como medición**: son flujos separados ([[Backend y frontend (código)]]).
- **¿Cómo funciona hoy el ETL?** Es para informarnos, porque nuestro foco es el bot: el recorrido de una carga (bronce → promoción), qué se implementó de verdad en `/etl/upload-bronce`, cómo corre la importación (hoy en hilos), si ya se probó el caso de Excel con varias hojas (posible bug de `hoja` vacía en `ia-carga`) y si llegan coordenadas planas, en metros ([[Carga de datos y plantillas]], [[Hallazgos de seguridad y calidad]]).
- **¿Qué unidades se usan en cada tipo de dato, y son estándar?** Sin una unidad canónica por tipo, el geoportal promedia unidades distintas. Las preguntas por tipo están en [[2026-12-07 Cuestionario técnico]] ([[Motor de IA (ia-functions)]]).
- **RENARE:** a qué plantilla y hojas se lleva cada conjunto, si hay un mapeo manual para comparar, cómo se ubican los sitios y si son solo prueba del ETL. Están en [[2026-12-07 Cuestionario técnico]], preguntas 17 a 20 ([[Carga de datos y plantillas#Los conjuntos "fácil" y "difícil"]]).
- El Anexo 2 planeaba Google Cloud, Prometheus y Grafana, Redis y WhatsApp. Hoy hay AWS Lightsail, Telegram, y no hay monitoreo, Redis ni gestor de tareas. ¿Hay que justificar esas diferencias en el documento técnico de la actividad 2.2? ([[Anexo 2 - Documento técnico#Lo planeado frente a lo que existe]])
- ¿Qué **nombre y qué tono** va a tener el asistente: más formal o más cercano, de tú o de usted, con o sin emojis, respuestas cortas o detalladas? Quedó pendiente con comunicaciones el 24 de septiembre ([[Infraestructura y proveedores de IA]]).
- **WhatsApp:** ¿con qué opción (API de Meta directa o proveedor autorizado: Twilio, Vonage o 360dialog), de qué rubro sale el costo y en qué fecha? ¿Quién es dueño de la cuenta de Meta Business? Opciones en [[Asistente IA y bot#Opciones para WhatsApp]].

### Para más adelante

- ¿Hay presupuesto para pasar de las capas gratuitas a APIs de pago? Primero hay que hacer las pruebas y tener métricas; después se pregunta. Dani dijo que un gasto así, por ejemplo USD 20 al mes en tokens, se aprueba más rápido si está documentado ([[2026-12-02 Revisión de la plataforma]]).

### Resueltas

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
- ~~¿Quiénes componen el frente de Datos?~~ [[Andrea Chaparro]] y [[Jenny Díaz]]. ¿Martín también? ([[2026-12-01 Reunión semanal OB2]])
- ¿Quiénes son **Gerald, Alejo, Jonas, Edna, María y Juliana**, que se mencionaron en la reunión semanal? Ver [[Directorio#Otras personas mencionadas]]. (Martín ya está identificado: [[Martín Otálora]].)
- El plan de trabajo tiene los perfiles "Coordinador de integración IA" y "Experto en interfaz IA / UX conversacional". ¿Alguno es [[William Herrera]]? ¿Quién ocupa el otro? En el presupuesto son el TH081 (líder de IA) y el TH019 (interfaz IA y UX conversacional) ([[Plan de trabajo OE2#Perfiles de IA en el presupuesto]]).
- ~~En la reunión semanal, ¿quién preguntó por el certificado SSL?~~ Fue [[William Herrera]] (lo confirmó Juan).
- ~~¿Cuál es el nombre exacto de "la corporación del medio ambiente"? ¿En qué zonas trabaja cada aliado?~~ Es la **CDA** (corporación ambiental de Guainía, Guaviare y Vaupés), según el Anexo 2 y las actas de comité. Las zonas están en [[Aliados#Zonas de trabajo]] (revisado el 3 de diciembre de 2026).
- De las 15 preguntas candidatas de la sección 14 de [[Documentos#Exploración del proyecto|Exploración del proyecto]], pasaron al cuestionario las 5, 7, 9, 12 y 14, reformuladas como las preguntas 21 a 25 de [[2026-12-07 Cuestionario técnico]]. La 4 quedó resuelta (hay que migrar a WhatsApp). Las 3 y 6 tampoco se preguntan, como el resto, por ahora (3 de diciembre de 2026).
