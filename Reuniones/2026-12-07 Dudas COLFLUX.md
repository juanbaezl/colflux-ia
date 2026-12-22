---
tipo: reunion
fecha: 2026-12-07
hora: "15:03"
duracion: 32 min
asistentes: ["[[Daniel Ubaque]]", "[[William Herrera]]", "Juan Baez"]
fuente: Grabación de Teams transcrita con Whisper (large-v3) + capturas de pantalla
---
# Dudas COLFLUX (7 de diciembre de 2026)

Es la reunión de dudas que se acordó en la [[2026-12-02 Revisión de la plataforma#Acuerdos y logística]]. Llevaban el [[2026-12-07 Cuestionario técnico]], pero **Milena no estuvo**: respondió Dani y solo se cubrieron algunas preguntas. Las demás pasan a la reunión de todo el equipo del miércoles 9 de diciembre.

> [!info] Sobre la transcripción
> Whisper no separa a los hablantes. Juan los confirmó después de la reunión. Las respuestas de cada pregunta del cuestionario quedan marcadas en el [[2026-12-07 Cuestionario técnico]].

## 1. Servidor de pruebas de William

- William montó un **entorno de pruebas en su servidor personal**, con 4 GB de RAM (Juan va a confirmar el dato) y **Dockhand** para administrar los contenedores. Lo mostró en pantalla. Ya creó los usuarios del equipo de IA (`colflux-lider-ia` para él y `desarrollador-ia` para Juan) y tiene servidor de correo para mandar las claves.
- **Será de uso del equipo.** La idea es montar ahí lo del frente (el ETL, el bot) como contenedores, separar servicios y hacer pruebas **sin tocar la máquina de producción**. Cuando exista la máquina definitiva, se migra. Se le puede subir la RAM si hace falta.
- Ofreció montarle los servicios a quien lo necesite: basta con indicarle el repositorio. Quedaría configurado para que, al hacer *push* a la rama, la aplicación detecte el cambio y se actualice sola.
- **Dani:** le pareció muy bien. Varias personas del equipo no han podido correr todo en sus equipos por falta de recursos, y [[Viviana Bautista]] ha hecho el ETL en local. Hay que hablarlo el miércoles con todos, sobre todo con ella.
- Sirve además para la recomendación 17 de la DTI: probar en un ambiente distinto al de producción ([[Infraestructura y proveedores de IA#Recomendaciones de la DTI]]).

## 2. Telegram y WhatsApp (preguntó William)

- William propuso seguir con **Telegram** mientras se pueda y sumar **WhatsApp sin apagar Telegram**, como canal de respaldo. Preguntó si al llegar WhatsApp había que dejar solo ese.
- **Dani:** no hay problema en tener los dos. El documento técnico habla de "un canal de mensajería" y menciona mucho WhatsApp porque es el más usado en Colombia. La intención sí es migrar a WhatsApp, pero no han investigado bien cómo; en Telegram crear bots y conectarse es muy sencillo.
- William mostró la consola de Meta for Developers: para WhatsApp hay que crear la aplicación, activar el caso de uso de WhatsApp y hacer toda la configuración. Si el proyecto tiene Instagram y Facebook, se pueden **amarrar con WhatsApp** en la misma cuenta de Meta Business.
- **Dani:** el proyecto ya tiene Facebook. Para conectarse hacen falta el **ID de usuario y el token** de la cuenta. **Se verá con [[Juan Carlos Benavides]]**, a quien el equipo de IA aún no conoce.
- **Webhook de Telegram** (preguntó William): la conexión y las claves ya están dentro de las máquinas.

## 3. Seguridad

- **William** contó que en un estudio de seguridad que hizo **aparecían claves accesibles desde internet**, pero no recuerda dónde lo anotó. Lo va a buscar ([[Hallazgos de seguridad y calidad]]).
- **Dani:** conviene reunirlo todo, porque la plataforma tiene que pasar por el **programa de revisión de seguridad de la Javeriana** antes de lanzar los servicios. Se hará más adelante; no se dio una fecha exacta.
- **Recomendaciones de la DTI:** Juan las pidió para aplicarlas desde el inicio, porque después cuesta más cambiar todo el proyecto. Dani las reenvió por correo durante la reunión: son 17 puntos, desde el monitoreo de tokens hasta la gestión de las bases de datos. Resumen en [[Infraestructura y proveedores de IA#Recomendaciones de la DTI]].

## 4. Acceso a IA generativa y modelos

- **William** preguntó si habrá acceso a una IA generativa comercial para su trabajo (mantener los prompts). Recordó que Milena había preguntado en la reunión anterior si se necesitaba algún software.
- **Dani:** en **Cerebras se asignaron USD 10**, y después les comparten ese acceso. La idea es estudiar qué modelo conviene a partir de lo que se consumió en el ejercicio de Telegram (que fue corto) y de los planes de cada proveedor. Ese análisis se pasa para que lo aprueben: "necesitamos este modelo y esta cantidad de tokens, que cuesta tanto, por esto".
- **Modelo local o por API (preguntó Juan): lo decide el equipo.** No hay una limitación; si un modelo local es más fácil o más implementable, se considera, siempre que funcione y se solicite. *Esto corrige lo que se había anotado antes ("no lo decide el equipo").*
- **Banco de preguntas y pruebas:** Dani las va a compartir, junto con las preguntas que han usado para ajustar los modelos.

## 5. Roles e inicio de sesión (preguntó Juan)

- Juan preguntó si sigue en pie vincular la cuenta desde Telegram y si el bot debe responder distinto a quien tiene sesión y a quien no, porque hoy le responde igual a cualquiera.
- **Dani:** primero se pensó en varios roles (investigador, monitoreo y otros). **Lo último decidido es que haya solo dos: registrado y no registrado**, por solicitud de Juan Carlos Benavides. **Puede cambiar.**
  - **Cualquiera** puede hacer preguntas del proyecto y consultar la información de un punto que vio en el geoportal.
  - **Solo el registrado** puede descargar archivos más completos y subir datos, fotos o información del proyecto.
  - Falta un **filtro en el registro** que verifique si la persona hace parte del proyecto (investigadores y aliados). Solo ellos deberían subir y descargar la información puntual.
- **Herramientas MCP:** ya hay una que consulta si el usuario tiene la sesión iniciada. Por ahora solo eso: con sesión puede subir y descargar archivos; sin sesión, no.
- **Inicio de sesión desde WhatsApp o Telegram: tiene que existir y va a existir.** Falta definir cómo, por ejemplo por correo.
- Detalle en [[Asistente IA y bot]] y [[Catálogo de funcionalidades y roadmap#Roles de acceso (F57)]].

## 6. Retención de las conversaciones (preguntó Juan)

- Juan preguntó si ya se habló con jurídica: hoy el chat guarda todo para siempre, y probablemente haya que borrar las conversaciones cada cierto tiempo. El equipo lo programa, pero necesita saber qué se puede guardar, qué no y por cuánto tiempo.
- **Dani:** ese mismo día, a las 2 p. m., había reunión con jurídica para revisar los permisos y consentimientos, pero no se conectó la abogada de la Javeriana. **Quedó para el 14 de diciembre.** Se va a definir:
  - cuánto tiempo y cómo se guardan las conversaciones;
  - qué consentimientos hacen falta, por ejemplo un formulario al inscribirse en el que la persona acepte que lo que publica es de uso común y lo puede consultar cualquiera.

## 7. Reportes y plantillas (preguntó Juan)

- **Plantilla:** se usa la que está en "Reportar" en la plataforma. Le falta una **última revisión de los científicos** que van a campo.
- **La plantilla es la misma; lo que cambia es la información.** Por ejemplo, la Universidad del Rosario puede no medir la radiación fotosintética, que la Javeriana siempre mide. Ese dato no se desecha: se acomoda al modelo si cumple unos **mínimos**, y lo que traiga de más también se guarda bien.
- **Lo que se reporta hoy queda en la base no estructurada**, no en las tablas de la plantilla. Por eso **no aparece en el mapa**. La idea es que, a futuro, se valide y, si cumple los mínimos (**latitud, longitud y una medida**, por ejemplo de carbono), se vea en el mapa.
- Detalle en [[Carga de datos y plantillas]].

## 8. Flujo de evaluación (Juan)

- **Primera tarea de Juan esta semana:** un flujo de evaluación rápido. Se toman todos los modelos de los que se consigan llaves y se grafican **precisión frente a costo**. Eso justifica directamente qué modelo comprar: el más preciso al menor costo, sin perder calidad.
- Juan mostró en pantalla el **diagrama de flujo** que preparó con William la semana pasada ([[2026-12-04 Integración con William]]). Falta definir bien la imagen y el video, que usan los modelos más pesados.
- La primera medición compara ese flujo con el modelo actual, en costo y en precisión. A los dos se les aplican las mismas métricas y un **auditor fuera de línea**, que entrega el informe. Ese informe es la **línea base** para medir las mejoras ([[Motor de IA (ia-functions)#Propuesta de orquestador (2 de diciembre de 2026)]]).
- **Dani:** le parece muy bien. El miércoles hay que mostrarlo a todos, sobre todo a Viviana.

## Acuerdos y próximos pasos

- **Miércoles 9 de diciembre:** reunión de todo el equipo.
  - Juan muestra el flujo de evaluación y el diagrama.
  - William muestra su servidor de contenedores, para ver qué opinan y si se monta ahí.
  - Se llevan las preguntas del cuestionario que quedaron sin responder.
  - Después de la reunión, Dani explica la parte administrativa.
- **Dani comparte:** las pruebas, el banco de preguntas y el acceso a Cerebras.
- **14 de diciembre:** reunión con jurídica sobre retención y consentimientos.
- **Pendiente con Juan Carlos Benavides:** el acceso a las redes del proyecto (Facebook) para conectar WhatsApp.

Las tareas que salieron de aquí están en [[Pendientes]].
