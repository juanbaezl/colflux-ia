---
tipo: tecnico
fuente: "OBJETIVO 2/Plataforma/Infraestructura (carpeta compartida)"
revisado: 2026-12-02
---
# Infraestructura y proveedores de IA

Son los análisis que hizo el equipo para decidir qué nube y qué servicios de IA comprar. Probablemente fueron la base de la reunión del 1 de diciembre de 2026 con la universidad ([[2026-12-01 Reunión semanal OB2]]), en la que se autorizaron recursos para el segundo prototipo (ver abajo). Las rutas y los servicios del servidor están en [[Arquitectura y repositorios]].

## Comparación de nubes (`COLFLUX proveedores cloud.docx`)

**Arquitectura de referencia:**
- almacenamiento crudo y no estructurado;
- PostgreSQL con PostGIS;
- una VM para el ETL;
- **dos VMs con GPU**: una para tareas y LLM, y otra para el chatbot;
- frontend y DNS.

| Proveedor | Total mensual estimado (precios de lista, 24/7) |
| --- | --- |
| AWS | USD 1.051 – 1.326 |
| GCP | USD 1.173 |
| Azure | USD 1.058 – 1.168 |

- **Las dos GPU son unos USD 760 de cada mes**, cerca del 65 % del total.
- La conclusión del documento es que los tres cuestan casi lo mismo, y que la diferencia la hacen los descuentos, los créditos académicos y el uso programado de las GPU.
- 💡 **Esto se cruza con la integración de proveedores de IA:** si los LLM se consumen por API (Bedrock, Groq, Cerebras o Gemini) en lugar de una GPU propia, ese costo cambia por completo. Hoy el asistente no usa GPU propia ([[Motor de IA (ia-functions)#Proveedores de LLM y capacidad]]).

## Amazon Bedrock (`Amazon Bedrock.docx`)

Es la evaluación de Bedrock como servicio de IA administrado y sin servidores en AWS:
- **102 modelos de 17 proveedores** bajo una misma API (`Converse`): Claude, Llama, Mistral, Nova, GPT, DeepSeek, Gemma, etc.;
- **embeddings** multilingües (Cohere Embed v3, Titan) y **reordenamiento de resultados** (Cohere Rerank);
- bases de conocimiento para RAG, Guardrails, caché de prompts, enrutamiento de peticiones, modo batch y agentes (AgentCore);
- **privacidad:** no guarda los datos ni los usa para entrenar;
- **ejemplo de costo:** 10.000 consultas al mes cuestan unos USD 1,50 con Ministral 3B y unos USD 12,50 con Mistral Large 3.

**Por qué importa:** encaja con la infraestructura en AWS y resolvería el problema de capacidad de las capas gratuitas, a un costo bajo. Habría que medir la latencia de las regiones de EE. UU. y la calidad en español.

## Modelos abiertos y herramientas (`IA.docx`)

- **Modelos para correr localmente:**
  - **Qwen3 8B**, recomendado por su español;
  - Llama 3.3 8B;
  - Mistral 7B;
  - DeepSeek R1 8B (con razonamiento);
  - Gemma 3 27B (requiere 24 GB de VRAM).
- **Herramientas:** Ollama, LM Studio, AnythingLLM, LlamaIndex, LangChain o código propio. `ia-functions` **escogió código propio** con soporte para Ollama.

## Infraestructura actual y próxima fase

Fuente: lo que explicó [[Daniel Ubaque]] en la [[2026-12-02 Revisión de la plataforma]].

- **Por qué Lightsail y no EC2:** tiene **costo fijo**. En la universidad es difícil justificar una factura que cambia cada mes. Además es fácil de montar y de escalar: se clona la máquina en una más grande.
- **Hoy hay una sola máquina** (`colflux-4gb`: 4 GB de RAM, 2 vCPU, 80 GB de SSD, Ubuntu, Virginia). Ahí corren el frontend, el backend, ia-functions y los modelos (Whisper y embeddings). **La memoria está al máximo y el disco se está quedando corto.**
- **Bases de datos administradas** (PostgreSQL, 40 GB cada una):
  - `colflux-DB` (16.14): mediciones y datos estructurados;
  - `COLFLUX-IA` (18.6): documentos, entrevistas e imágenes, con pgvector.
- **Se paga con créditos gratuitos de AWS:** empezaron con USD 100 y se ganan más haciendo actividades.
- **Próxima fase (segundo prototipo):** el **1 de diciembre de 2026 se autorizaron recursos**, en forma de créditos de AWS, para crear entre una y tres máquinas dentro de un tope de dinero.
  - El plan inicial eran **dos máquinas**: una para el frontend y otra, más potente, para el backend y la IA.
  - En la reunión se habló de tener **tres**: frontend, backend e IA.
  - Juan propuso servir el frontend en un hosting gratuito (tipo Vercel) y poner la IA en una máquina aparte, porque un modelo propio o Whisper grande van a pedir GPU. [[William Herrera]] cree que la GPU no está lejos.
  - Separar el frontend del backend está previsto para **comienzos de enero de 2027**.
- **DTI de la Javeriana:** envió un concepto técnico con 17 recomendaciones (resumen en [[#Recomendaciones de la DTI]]). La plataforma también debe pasar por el programa de revisión de vulnerabilidades de la Javeriana, Se hará más adelante; no hay fecha exacta ([[2026-12-07 Dudas COLFLUX]]).
- **Bedrock** sigue en evaluación, para enrutar entre modelos y monitorear tokens.
- **Almacenamiento:** [[Andrea Chaparro]] está revisando qué se deja, se borra o se mueve en Lightsail ([[2026-12-15 Reunión semanal del equipo]]).

## Cómo pedir compras

De la [[2026-12-15 Reunión semanal del equipo]]:

- El Objetivo 2 tiene presupuesto para servicios. Si hace falta una herramienta, se avisa; **no hay que pagarla del bolsillo propio**.
- Se puede pedir en cualquier momento, pero el proceso es lento: la cotización actual empezó en octubre. Conviene pedir **con uno o dos meses de anticipación**.
- Los requerimientos del bot salen del documento de alcance funcional que prepara [[William Herrera]].

## Recomendaciones de la DTI

Fuente: informe final de la DTI "Concepto tecnológico de software", solicitud SISSO 596. [[Daniel Ubaque]] lo reenvió por correo el 7 de diciembre de 2026 ([[2026-12-07 Dudas COLFLUX]]). Aquí va un resumen propio; el PDF y el correo los tiene Juan, fuera del repo.

**Datos de la solicitud:**
- **Estado:** concepto favorable, emitido el **1 de diciembre de 2026** y vigente hasta el **1 de febrero de 2027**. Se emitió por el cierre de compras de 2026, para cotizar y comprar en 2027.
- **Qué se compra:** servicios de nube de AWS, compra nueva, licenciamiento comercial temporal, con un distribuidor nacional (Geo Oil Energy). **Presupuesto asignado: $266.642.349.**
- **Quién la pidió:** la solicitud la radicó [[César Melo]] desde el Departamento de Ecología y Territorio; el responsable del software es [[Juan Carlos Benavides]].
- **Para qué:** un servidor virtual permanente con los tres componentes: la base PostgreSQL con PostGIS (sitios, mediciones y variables ambientales), el servicio de datos (API para consultar, exportar y cargar archivos de campo) y la interfaz web pública (mapas, tableros, reportes). Incluye IP fija, transferencia de datos mensual, **respaldos periódicos con instantáneas del servidor** y control de acceso por reglas de red. La justificación es el **costo mensual fijo** sin comprar hardware.

> [!note] Corrección (7 de diciembre de 2026)
> El 2 de diciembre se anotó, por lo que contó Dani, que la DTI pedía "decidir entre APIs externas o un modelo propio". El concepto no dice eso: pide revisar los términos de los proveedores de IA. Según Dani, **esa decisión la toma el equipo** ([[2026-12-07 Dudas COLFLUX]]).

| # | Recomendación | Qué hay hoy y qué hacer |
| --- | --- | --- |
| 1 | **Tableros y alertas del consumo de IA** (uso y costo, con alertas ante picos) | No hay métricas agregadas. Es la propuesta P4 de la [[Documentos#Exploración del motor de IA\|Exploración del motor de IA]] |
| 2 | **Proteger las API keys** y restringirlas para que solo se usen desde los servidores del proyecto | Revisar llave por llave qué proveedor permite restringir por IP. Relacionado con [[Hallazgos de seguridad y calidad]] |
| 3 | **Revisar los términos de los proveedores de IA:** tratamiento, almacenamiento y retención de los datos, y uso de lo que se les envía | Nadie lo ha hecho. Va con los [[Insumos para lineamientos éticos\|lineamientos éticos]] y con las capas gratuitas (Cerebras, Groq, Gemini) |
| 4 | **Subdominio `.javeriana.edu.co`:** requiere aprobación previa de la Dirección de Comunicaciones | Hoy el dominio es colflux.com |
| 5 | **WAF y protección contra DDoS** para la web y las API | Dani ya evaluaba cambiar nginx por un WAF. **22 de diciembre de 2026:** lo implementa esta semana, con un costo adicional ([[2026-12-22 Reunión semanal del equipo]]) |
| 6 | **Red y comunicaciones:** puertos restringidos, base de datos aislada, cifrado en tránsito y en reposo, HTTPS con certificado válido | HTTPS ya está activo en colflux.com (Dani lo contó como implementado el 22 de diciembre de 2026) |
| 7 | **Autenticación:** MFA, CAPTCHA y roles y permisos bien definidos para cargar, consultar y modificar | Ver los dos roles en [[Asistente IA y bot]] y los hallazgos de endpoints sin autenticación. **22 de diciembre de 2026:** Dani trabaja el CAPTCHA esta semana, con apoyo de Andrea. El diseño del registro de usuarios va en una reunión aparte ([[Catálogo de funcionalidades y roadmap#Roles de acceso (F57)]]) |
| 8 | **Gestión de secretos:** proteger credenciales, llaves y demás secretos | Hoy las llaves viven en la máquina |
| 9 | **Vulnerabilidades y monitoreo:** aplicar parches según los análisis y registrar los eventos de seguridad | — |
| 10 | **Continuidad:** respaldos, frecuencia, retención, pruebas de restauración | La solicitud solo menciona instantáneas del servidor. No se sabe si hay respaldos hoy ni si se han probado. Ver [[Preguntas abiertas]] |
| 11 | **Parches periódicos** de sistema operativo, Docker, nginx, React, Django, FastAPI, PostgreSQL, PostGIS y pgvector, validados antes | — |
| 12 | **Escaneos periódicos** de servidores, imágenes Docker, dependencias, bases de datos, puertos y aplicaciones web. Los hallazgos se documentan, se clasifican por criticidad y llevan un plan de remediación | Encaja con la propuesta P8 (pruebas y Bandit en cada pull request) |
| 13 | **Respaldos de todas las capas,** no solo de la base de datos: código, imágenes, archivos del bucket, configuraciones, DNS y certificados, integraciones (Telegram, GitHub, proveedores de IA) y repositorios. Política diaria, semanal, mensual y anual; **respaldos inmutables** (S3 Object Lock) en una cuenta aparte | — |
| 14 | **Accesos:** MFA en las cuentas de AWS, mínimo privilegio, nada de credenciales compartidas, solo los puertos necesarios, HTTPS/TLS | — |
| 15 | **Monitoreo y alertas:** disponibilidad, CPU, RAM, disco, bases de datos, errores de los contenedores, integraciones externas, eventos de seguridad y URLs | No hay monitoreo. El Anexo 2 planeaba Prometheus y Grafana |
| 16 | **Punto único de falla:** todo está en una sola instancia de Lightsail. Evaluar los riesgos, definir RTO y RPO, documentar la recuperación y evaluar redundancia | La separación en dos o tres máquinas ayuda, pero no resuelve la redundancia |
| 17 | **Gestión de cambios:** revisión y aprobación antes de desplegar, **pruebas en un ambiente distinto al de producción**, escaneo de imágenes, rollback y registro de cambios | Hoy se despliega solo al aprobar el pull request. El servidor de pruebas de William podría servir de ambiente de pruebas ([[2026-12-07 Dudas COLFLUX]]) |

La DTI pide además que todo esto quede en **procedimientos documentados**, con responsables, periodicidad y evidencias, y que se socialice con los aliados externos.

## Monitoreo: Prometheus y Grafana frente a Langfuse

Comparación hecha el 7 de diciembre de 2026, a pedido de Juan, para cumplir las recomendaciones 1 y 15 de la DTI ([[#Recomendaciones de la DTI]]). Los requisitos de Langfuse salen de su documentación de *self-hosting*.

| | **Prometheus + Grafana** | **Langfuse** |
| --- | --- | --- |
| Qué es | Monitoreo general: métricas numéricas en el tiempo (Prometheus) y tableros (Grafana) | Observabilidad específica para aplicaciones con LLM |
| Qué mide | CPU, RAM, disco, contenedores, bases de datos, URLs, tiempos de respuesta. Los tokens y el costo solo si el código los publica como métricas | **Cada llamada al modelo**: entrada, salida, tokens, costo por modelo, latencia y las herramientas que usó, agrupadas por conversación y usuario |
| Alertas | Sí, con reglas (Alertmanager o Grafana) | Limitadas; no es su fuerte |
| Evaluación | No | **Sí:** conjuntos de datos (el banco de preguntas), puntajes, modelo como juez y comparación entre versiones de prompts y modelos |
| Prompts | No | Gestión y versiones de prompts |
| Recomendaciones de la DTI | **La 15** completa (servidor, bases de datos, contenedores, URLs) y la 1 si se instrumenta el código | **La 1** (consumo y costo de IA), pero no la 15 |
| Datos personales | Solo números; no guarda conversaciones | **Guarda las preguntas y respuestas completas.** Hay que alojarlo nosotros, enmascarar lo personal y fijarle retención |
| Peso | Liviano: un par de contenedores con poca RAM | **Pesado:** web y worker (2 CPU y 4 GB cada uno), PostgreSQL, ClickHouse (2 CPU y 8 GB como mínimo), Redis y almacenamiento tipo S3 |
| Licencia | Abierta (Apache 2.0 y AGPL) | Núcleo MIT. Algunas funciones empresariales necesitan licencia al alojarlo |
| Alternativa en la nube | — | Langfuse Cloud, pero mandaría las conversaciones a un tercero. Choca con la recomendación 3 de la DTI y con la privacidad |

**No compiten, se complementan:** Prometheus y Grafana vigilan la infraestructura; Langfuse vigila y evalúa la IA.

> [!important] Decisión del frente de IA (decisión de Juan, 7 de diciembre de 2026)
> Se prioriza la eficiencia: **no se usa Langfuse**.
> 1. **Medición propia de tokens y costo** en el motor, con la evaluación de precisión en la misma tabla. Cubre la recomendación 1 de la DTI y el riesgo del Anexo 2 sobre respuestas poco precisas. Diseño en [[Motor de IA (ia-functions)#Costo por llamada (tokens)]] y [[Motor de IA (ia-functions)#Evaluación con banco de preguntas y modelo juez]].
> 2. **Prometheus y Grafana en versión liviana** para la infraestructura: Prometheus con exportadores pequeños (servidor, contenedores y chequeo de URLs) y Grafana, unos pocos cientos de MB de RAM. Cumplen la fila de monitoreo del Anexo 2 y la recomendación 15 de la DTI, y ayudan a demostrar el TRL 6 (la plataforma funcionando en condiciones reales).
> 3. **Grafana también lee la tabla de tokens** en PostgreSQL: un solo tablero para la infraestructura y el consumo de IA.
>
> Como la máquina actual está al límite de RAM, Prometheus y Grafana van en la máquina nueva cuando se separe la infraestructura, o en el servidor de pruebas de William mientras tanto.

## Decisiones pendientes

- **¿En qué máquinas se van a gastar los $266.642.349** del concepto de la DTI? ¿Dos o tres? ¿Alguna con GPU? La compra se hace en 2027 y el concepto vence el 1 de febrero de 2027. Ver [[Preguntas abiertas]].
- **¿APIs externas o modelo propio?** Lo decide el equipo, con métricas de precisión y costo ([[2026-12-07 Dudas COLFLUX]]).
- **¿Quién responde por cada recomendación de la DTI?** Andrea y Dani ya las repartieron en un documento; falta que el frente de IA lo revise ([[2026-12-15 Reunión semanal del equipo]]). Muchas son de infraestructura (Dani) y otras del frente de IA (1, 2, 3 y parte de la 12).
- **¿Qué proveedor de LLM queda como principal** cuando se pase a un plan de pago? Hoy es Cerebras, con créditos ([[Motor de IA (ia-functions)#Proveedores de LLM y capacidad]]). En la consola de Cerebras se veían estos precios por millón de tokens: `gpt-oss-120b` a USD 0,35 de entrada y 0,75 de salida; Qwen 3.8 27B a 0,99 y 1,49.

Relacionado: [[Stack técnico]] · [[Anexo 2 - Documento técnico#Lo planeado frente a lo que existe]]
