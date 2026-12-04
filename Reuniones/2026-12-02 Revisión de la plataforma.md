---
tipo: reunion
fecha: 2026-12-02
hora: "15:00"
duracion: 67 min
asistentes: ["[[Daniel Ubaque]]", "[[Milena González]]", "[[William Herrera]]", "Juan Baez"]
fuente: Grabación de Teams transcrita con Whisper (large-v3) + capturas de pantalla
---
# Revisión de la plataforma (2 de diciembre de 2026)

Es la reunión técnica de seguimiento que se acordó en la [[2026-12-01 Reunión de inicio]]. [[Daniel Ubaque]] compartió pantalla y mostró la infraestructura, GitHub, la wiki y el asistente. Lo preparado para la reunión está en [[2026-12-02 Preparación reunión técnica]].

> [!info] Sobre la transcripción
> Whisper no separa a los hablantes. Juan los atribuyó por el contexto y por el recuadro de Teams que se resalta cuando alguien habla. Hay nombres que Whisper escribió mal; los que no pudo deducir quedan marcados como "no claro".

## 1. Barreras del bot (preguntó Juan)

- Juan le preguntó al bot en qué año fue la Segunda Guerra Mundial y le pidió código en Python, y respondió las dos cosas. **No tiene barreras de tema.**
- Dani confirmó que **no las hay todavía**. Solo existe un filtro al subir archivos: si el documento o la imagen no tiene que ver con el proyecto, no lo deja subir.
- Estuvo de acuerdo en que hacen falta, porque además de salirse del tema, cada respuesta así gasta tokens.

## 2. Infraestructura (Dani)

Detalle consolidado en [[Infraestructura y proveedores de IA#Infraestructura actual y próxima fase]].

- **Por qué Lightsail:** es fácil de montar, escala fácil y, sobre todo, tiene **costo fijo**. En la universidad es difícil justificar un costo que cambia cada mes.
- **Hoy hay una sola máquina** (`colflux-4gb`: 4 GB de RAM, 2 vCPU, 80 GB de SSD, Ubuntu). Ahí corren el backend, el frontend, todos los contenedores y los modelos. **La memoria ya está al máximo y el disco se está quedando corto.**
- **nginx:** están evaluando cambiarlo por un WAF, por seguridad.
- **Dos bases de datos PostgreSQL administradas** (40 GB cada una):
  - `colflux-DB` (PostgreSQL 16.14): datos estructurados, es decir, las mediciones de campo;
  - `COLFLUX-IA` (PostgreSQL 18.6): información del proyecto, entrevistas, imágenes y documentos.
  - La IA debería consultar una u otra según la pregunta.
- **Bucket:** archivos, fotos de campo, videos, documentación, entrevistas. La IA también lo consulta.
- **HTTPS ya está activo.**
- **Próxima fase:** el 1 de diciembre se **autorizaron recursos para el segundo prototipo**, en forma de créditos de AWS. Con esos créditos se pueden crear una, dos o tres máquinas sin pasarse del presupuesto. Lo primero será **separar el frontend del backend**, idealmente a comienzos de enero de 2027.
- **DTI de la Javeriana:** el 1 de diciembre envió **recomendaciones de seguridad**. Algunas son de IA: monitorear los tokens y decidir si se sigue con APIs externas o se monta un modelo propio. Además, la plataforma tiene que pasar por un programa de la DTI que revisa vulnerabilidades. **Dani nos va a compartir esas recomendaciones.**
- Están investigando **Amazon Bedrock**, para cambiar de modelo según la pregunta y para monitorear tokens.

## 3. GitHub y flujo de trabajo (Dani)

- `ia-functions` es el repo más importante para nosotros. `backend` lo lleva [[Viviana Bautista]]. En `frontend` había trabajado casi todo el equipo; **hace un mes entraron un diseñador y una programadora** que lo van a ajustar para las comunidades.
- `context` es la wiki. La sección **Tecnología** tiene los requerimientos de cada funcionalidad, sacados del documento técnico (el [[Anexo 2 - Documento técnico|Anexo 2]]; Dani lo llamó "Anexo 5"). En la pantalla se vio la página de requerimientos SMART, en borrador y sin ningún REQ activo, y las funcionalidades F54, F55, F56 y F63.
- La guía de [[Viviana Bautista]] sirve para montar todo en local ([[Arquitectura y repositorios#Desarrollo local]]).
- **Flujo:** cambio → pull request → **el equipo lo revisa** → se aprueba → se despliega solo por SSH. Las llaves están en la máquina, y no todos tienen acceso a ella. **Dani es el responsable de que cada cambio quede desplegado.**

## 4. El asistente hoy (Dani)

- **Dos canales:** el chat de la página y Telegram. Comparten el mismo motor, pero en Telegram el bot guarda la información y las conversaciones ([[Asistente IA y bot#Canales]]).
- **Qué hace:**
  - consulta las mediciones de los proyectos cargados (Ecopetrol, IDEAM, SWAMP);
  - entiende expresiones de campo: una misma planta puede tener nombres distintos según el lugar;
  - recibe archivos y verifica que tengan que ver con la descripción;
  - recibe mediciones por el chat, solo de usuarios registrados;
  - **devuelve archivos**: por ejemplo, un Excel con las mediciones de Guatavita de 2020.
- **Modelos** (se mostró la consola de Cerebras):
  - **Cerebras**, por API, es el principal. El consumo arrancó hace un mes con el ejercicio de Telegram y ha tenido picos.
  - Si a Cerebras se le acaban los tokens, el código cambia solo a **Groq** y luego a otro proveedor.
  - **Gemini Flash** analiza las imágenes con su capa gratuita. **Mira la foto antes de que la persona la describa**, para tener una conclusión propia con qué contrastar.
  - **Embeddings: `multilingual-e5`**, con fragmentos de unos 900 caracteres.
  - **Whisper:** según Dani, usan "el modelo más básico", pero el código dice `small` (ver [[Motor de IA (ia-functions)#Bot de Telegram y grupos de observación]]). Habrá que mejorarlo, porque se van a transcribir entrevistas de campo.
- **Herramientas MCP:** cada una es una función, como consultar mediciones, buscar en documentos o buscar en el diccionario, y el modelo escoge cuál usar. Al principio, revisar todas las herramientas gastaba tantos tokens que una sola pregunta agotaba la cuota. Tuvieron que cambiar de modelo y recortar herramientas.

## 5. Preguntas y propuestas

### Arquitectura (William y Juan)

- **William** preguntó si el motor se hizo desde cero o con alguna herramienta de bots con reglas (el nombre no quedó claro en la grabación). También preguntó si es un monolito o son microservicios, propuso un contenedor por servicio con balanceo de carga y ofreció ayuda con el diseño.
- **Dani:** está hecho desde cero, con herramientas MCP, y todo vive en el mismo Docker, que se reconstruye con cada cambio.
- **Juan propuso:**
  - servicios separados en una red interna: es mejor tener varias máquinas pequeñas que una grande;
  - más adelante, la IA en su propia máquina, porque un modelo local o Whisper van a terminar pidiendo GPU;
  - el frontend en un hosting gratuito tipo Vercel;
  - pedir créditos de un programa de AWS para startups (unos USD 300). Dani contestó que ya usan créditos gratuitos: empezaron con USD 100 y van ganando más con actividades.
- **Dani:** tenían pensadas dos máquinas: el frontend en una, y el backend con la IA en otra, más potente. Se abrió la opción de tener tres. Lo autorizado se puede ajustar a lo que definamos.
- **William:** no estamos lejos de necesitar una máquina con GPU. Él desarrolla en una máquina con GPU.

### Seguridad y CI (Juan)

- Agregar a los GitHub Actions **pruebas en cada PR**: pruebas de CI y **análisis de seguridad con Bandit**.
- Hacer revisiones de seguridad con una skill de **OWASP** en Claude o Codex. Cuanto antes se automatice, menos código habrá que revisar después.

### Herramientas para ahorrar tokens al desarrollar (William)

- **Graphify:** arma un grafo del proyecto para que los agentes de código gasten menos tokens. Es gratis y se instala como skill.
- **CodeGraph:** algo parecido, para código, con archivos `.md`.
- **CocoIndex:** indexa el código y resume qué hace cada función.
- Los compartió en el chat de la reunión. Más tarde mencionó otra herramienta gratuita que mantiene una memoria compartida entre Claude y Codex y corre en Docker (el nombre no quedó claro).

### Wiki y evaluación (preguntó Juan)

- **¿Se indexa toda la wiki?** Sí, toda.
- **¿Hay un flujo de evaluación?** Solo **manual**: un banco de preguntas, se revisan las respuestas y se ajusta el contexto. Con Whisper, igual: cuando no reconoce una palabra, como "llovizna", se agrega al glosario. **Las pruebas no están documentadas.**
- **Juan propuso:**
  - una **evaluación automática** en la que un modelo fuerte genera unas 20 preguntas, Cerebras las responde y el mismo modelo califica las respuestas;
  - para Whisper, tomar transcripciones de referencia de buena calidad (reuniones, comités) y sacar de ahí, de forma automática, las palabras que Whisper no reconoce.
- **[[Milena González]]:** hay que empezar a **documentar los desarrollos y las pruebas**, porque el proyecto los exige y porque deben quedar en la wiki.
- **Dani:** tiene un anexo con el flujo básico de pruebas que se hizo, y unos documentos sobre los repos. Los va a compartir.

### Orquestador de agentes (William y Juan)

- **William propuso:**
  - un **orquestador** que identifique si lo que llega es audio, imagen o texto y se lo pase a un subagente especializado;
  - una regla estricta de responder **solo sobre COLFLUX**;
  - un **agente auditor** que revise las conversaciones y reporte las fallas al equipo. Por ejemplo: "en la conversación N preguntaron por 'aguacero' y no supe responder".
- **Juan respondió:**
  - el tipo de entrada se detecta **por código** (MP4, MP3, PDF, DOCX), sin gastar modelo;
  - **un agente con muchas funciones pierde precisión**, así que conviene usar agentes especializados;
  - hay que medir la precisión **por tipo de entrada** (texto, audio, video) y priorizar lo que más llega;
  - **el primer paso es un diagrama de flujo:** un filtro decide si la pregunta es del proyecto y, si no lo es, responde que no puede ayudar con eso; si lo es, la clasifica y sigue el paso a paso. Así sube la precisión y se facilita el reentrenamiento.
- **Dani:** ojo, que esos flujos gastan tokens.
- **Juan:**
  - **indexar las descripciones de las herramientas MCP**, para no mandarlas todas en cada llamada;
  - usar un **clasificador barato**, que no es un LLM sino una especie de "if inteligente", para decidir si algo es del tema o qué tipo de entrada es: **JEV, de Typesafe** (nombre que Juan confirmó después de la reunión).
- **Dani:** documentar todo esto sirve también para justificar un gasto, por ejemplo pagar USD 20 al mes en tokens.

### Licencias y herramientas abiertas

- **Milena** preguntó si necesitamos licencias de software, porque comprarlas es un proceso largo. Por ahora no.
- **William** preguntó si hay alguna restricción para usar herramientas gratuitas de repositorios. **Milena:** no la hay. Depende de lo que definamos en la arquitectura; vale lo que sea más fácil y más efectivo.

## 6. Prioridades

- Juan preguntó si debían empezar por el bot o por el ETL.
- **Milena:** el ETL lo están trabajando Dani y [[Andrea Chaparro]]. Mientras William y Juan revisan la arquitectura del bot, ellos les consultan sobre el ETL y se hacen algunas reuniones.
- **Dani:** está de acuerdo. **Lo primero es revisar todos los procesos actuales** y proponer mejoras, reutilizar lo que sirva o cambiar partes. Él va a analizar las respuestas que se obtuvieron en el ejercicio.
- **ETL, la prioridad que viene:** subir un documento desde el chat y que se organice en las plantillas, por ejemplo un archivo de la Universidad del Rosario que viene en otro formato. Debe exigir unos mínimos: **sin latitud y longitud, el dato no se puede mostrar en el geoportal**. Lo que el archivo traiga de más debe quedar consultable. Se mostró `plantilla_flujos.xlsx`, con las hojas *Flujos Metadato*, *Flujos Dato* y *Diccionario de datos* ([[Carga de datos y plantillas#Dónde entra la IA]]).
- **Las dos primeras semanas son para tomar contexto.**

## Acuerdos y logística

- **El viernes 4 de diciembre** por la mañana es la reunión de cierre de año, así que ese día no hay reunión técnica.
- **El lunes 7 de diciembre**, llegar con todas las dudas posibles, en forma de cuestionario, como hizo el equipo de diseño. Se responden punto por punto.
- **William y Juan** pueden reunirse entre ellos, quizás el viernes.
- Para dudas: WhatsApp, interno o grupo. Se puede pedir acceso a las instancias o a cualquier documento.
- **Anexo 5:** Milena mandó al grupo de WhatsApp el documento técnico. **Era el Anexo 2.**

Las tareas que salieron de aquí están en [[Pendientes]].
