---
tipo: preparacion
fecha: 2026-12-07
estado: en curso
---
# Cuestionario técnico (lunes 7 de diciembre de 2026)

Son las preguntas para la reunión del lunes, como hizo el equipo de diseño ([[2026-12-02 Revisión de la plataforma#Acuerdos y logística]]). Salen de [[Preguntas abiertas]], donde quedan el contexto y las respuestas, y de la revisión del código ([[Documentos#Exploración del motor de IA|Exploración del motor de IA]]). Juan las revisó el 3 de diciembre de 2026 y dejó solo las que él no puede responder.

## Qué se respondió el 7 de diciembre

Solo estuvo Dani, así que se cubrió una parte ([[2026-12-07 Dudas COLFLUX]]). **Las demás (3, 4, 6, 8, 10, 11, 13, 15 a 23, 25, 26 y 27) pasan a la reunión de todo el equipo del miércoles 9 de diciembre**, junto con lo que quedó a medias.

| # | Respuesta | Qué falta |
| --- | --- | --- |
| 1 | Dani reenvió las 17 recomendaciones ([[Infraestructura y proveedores de IA#Recomendaciones de la DTI]]). La revisión de vulnerabilidades será más adelante | Fecha de la revisión |
| 2 | **Lo decide el equipo**, siempre que funcione y se solicite | — |
| 5 | Dani va a compartir el banco de preguntas y las pruebas | Recibirlos |
| 7 | El inicio de sesión desde WhatsApp o Telegram va a existir | Cómo (quizás por correo) |
| 9 | Lo reportado queda en la base no estructurada y no sale en el mapa hasta validarse (mínimos: latitud, longitud y una medida) | Quién valida y lo de las fotos |
| 12 | Se define con jurídica el 14 de diciembre | El plazo |
| 14 | Se pueden tener Telegram y WhatsApp a la vez | Opción, rubro, fecha y cuenta de Meta Business (se verá con Juan Carlos Benavides) |
| 24 | Lo último decidido son dos roles, registrado y no registrado; puede cambiar | Qué muestra el bot en cada caso, en detalle |

### Lo que respondió Juan después de la reunión

| # | Respuesta |
| --- | --- |
| 3 | Sí, `small` |
| 4 | La v2 |
| 6 | Falta decidir; se explicó qué páginas son internas ([[Preguntas abiertas]]) |
| 8 | Todos consultan, pero con la zona del reporte, no las coordenadas del dispositivo |
| 9 | El flujo de validación lo diseña el frente de IA ([[Motor de IA (ia-functions)#Mediciones dictadas por chat]]) |
| 10, 11, 16 a 23 | Quedan para cuando arranque el ETL |
| 12 | El frente de IA diseña anonimización, borrado a pedido y borrado periódico configurable ([[Insumos para lineamientos éticos#Decisiones de diseño del frente de IA]]) |
| 13 | Se mantiene el actual |
| 14 | API de Meta directa, cuando Juan Carlos Benavides dé acceso |
| 15 | No hay que justificar por ahora. AWS en vez de Google Cloud; Redis y WhatsApp sí; Prometheus y Grafana por decidir |
| 24 | Los dos consultan todo; con sesión se descarga y se reporta |
| 25 | Queda para la semana del 14 de diciembre |
| 26 | Sí: se entrena para que el bot tenga el lenguaje de cada comunidad y zona |
| 27 | Por ahora, para entrenar cómo ve e interpreta el asistente |

## Para Dani ([[Daniel Ubaque]]): motor de IA e infraestructura

1. **Recomendaciones de la DTI:** ¿nos las puedes compartir? ¿Cuándo es la revisión de vulnerabilidades?
2. **Modelo local o por API:** ~~ya sabemos que no lo decide el equipo~~ (corregido el 7 de diciembre: sí lo decide el equipo). ¿De qué depende la decisión: costo, privacidad de los datos, capacidad, otra cosa? Así preparamos las métricas que la sustenten.
3. **Whisper:** ¿en producción corre el modelo `small`?
4. **Diccionario de campo:** ¿qué versión está cargada en producción? ¿La v2, la que trae las reglas cuantitativas?
5. **Evaluación:** ¿nos compartes el banco de preguntas con el que se ha probado el asistente, las bases de reentrenamiento y de fallos, y el anexo con el flujo de pruebas?
6. **Wiki:** el asistente indexa toda la wiki, incluidas las páginas internas del equipo. ¿Conviene separar lo público de lo interno?
7. **Telegram:** ¿sigue en pie vincular la cuenta de la plataforma, para que desde el bot se puedan subir archivos y registrar mediciones?
8. **Archivos subidos (también para Viviana):** hoy cualquiera, incluso sin sesión, puede pedirle al asistente la lista de todos los archivos subidos y ver desde dónde se subió cada uno, con las coordenadas del dispositivo. ¿Es intencional? Además de la privacidad, listar todo sin filtro puede generar carga innecesaria en el servidor. Si no lo es, proponemos:
   - limitar la lista a quien subió el archivo o a los reportadores;
   - quitar del índice las coordenadas del dispositivo;
   - paginar la lista.
9. **Mediciones dictadas por chat (también para Viviana):** ¿cómo y cuándo pasan de `pendiente_etl` a la plataforma, y quién las valida? Y para confirmar: si alguien sube la foto de una medición, ¿la foto se guarda pero el valor no queda registrado como medición?

## Para Viviana ([[Viviana Bautista]]): backend y ETL

Nuestro foco es el bot, así que estas son para entender cómo funciona hoy.

10. **Mapeo con IA:** ¿la rama `feature/test-vivi` se va a integrar? ¿Quién la retoma y qué le falta?
11. **El ETL hoy:**
    - ¿cuál es el recorrido de una carga, de bronce a la promoción, y qué quedó implementado de verdad?
    - la importación corre en hilos dentro del servidor: ¿se ha perdido alguna carga por un reinicio?
    - ¿ya se probó un Excel con varias hojas mapeado desde el chat? En el código vimos que los mapeos de `ia-carga` se guardan sin la hoja;
    - ¿llegan archivos con coordenadas planas, en metros (por ejemplo CTM12, EPSG 9377)? Hoy solo se aceptan coordenadas en grados.

## Para Milena ([[Milena González]]): coordinación y decisiones

12. **Retención de las conversaciones:** hoy el chat guarda todo para siempre. ¿Cuánto tiempo se deben conservar? ¿Se borran o se anonimizan después de un plazo? ¿Lo vemos con ética y con jurídica?
13. **Nombre y tono del asistente:** ¿ya hay definición de comunicaciones? Por ejemplo: más formal o más cercano, de tú o de usted, con o sin emojis, respuestas cortas o detalladas.
14. **WhatsApp:** ¿con qué opción se haría, de qué rubro sale el costo, en qué fecha y quién es dueño de la cuenta de Meta Business? Las opciones son la API de Meta directa o un proveedor autorizado como Twilio, Vonage o 360dialog ([[Asistente IA y bot#Opciones para WhatsApp]]).
15. **Diferencias con el Anexo 2:** el documento planeaba Google Cloud, Prometheus y Grafana, Redis y WhatsApp. Hoy hay Lightsail y Telegram, y no hay monitoreo, Redis ni gestor de tareas. ¿Hay que justificar esas diferencias en el documento técnico de la actividad 2.2?

## Para el equipo científico y de datos: unidades

16. **¿Qué unidades se usan en cada tipo de dato, y son estándar?** ¿Cuál debería ser la unidad canónica para mostrar y promediar? ¿Se convierten al cargar o se guardan como vienen?
    - **Flujos de gases (CO₂, CH₄ y, si aplica, N₂O):** el asistente acepta µmol/m²/s, nmol/m²/s y g/m²/h, y el backend tiene un catálogo configurable por equipo. ¿Se reportan en otras, como mg/m²/h? ¿Cuál es la de referencia?
    - **Biomasa:** ¿t/ha, Mg/ha o kg por individuo? ¿Siempre en materia seca?
    - **Carbono orgánico del suelo:** ¿porcentaje, g/kg o t C/ha? ¿A qué profundidad y con qué densidad aparente?
    - **Materia orgánica muerta (MOM):** ¿t/ha o kg/m²?
    - **Variables ambientales y clima:** temperatura (°C), humedad (%), precipitación (mm), radiación (W/m² o PAR en µmol/m²/s), nivel freático (cm). ¿Son esas?
    - ¿Se sigue algún estándar o protocolo, como las guías del IPCC o FLUXNET para las torres? ¿Hay una tabla de conversiones oficial? El diccionario de campo tiene una hoja de conversiones.

## Para el equipo de datos ([[Milena González]]): conjuntos de RENARE

Son los dos conjuntos de biomasa que eligieron para probar la adaptación automática a la plantilla ([[Carga de datos y plantillas#Los conjuntos "fácil" y "difícil"]]).

17. **Plantilla destino:** ¿cada conjunto se lleva a la plantilla de biomasa? ¿Solo la hoja del inventario árbol por árbol o también los resúmenes (lotes, ecuaciones, carbono por año)?
18. **Referencia para comparar:** ¿existe un mapeo hecho a mano de alguno de los dos, para medir qué tan bien lo hace la IA?
19. **Ubicación:** el conjunto fácil (La Clara y Suebrá) no trae coordenadas, solo la finca, y el difícil trae departamento y municipio. ¿Cómo se ubican los sitios en la plataforma?
20. **Propósito:** son plantaciones forestales y COLFLUX trabaja en ecosistemas no forestales. ¿Se usan solo como prueba del ETL, o también se van a mostrar en la plataforma?

## Para Milena ([[Milena González]]) y el equipo de datos: datos del proyecto y alcance del bot

Salen de la sección 14 de la [[Documentos#Exploración del proyecto|Exploración del proyecto]].

21. **Bases armonizadas del Objetivo 1:** revisando las carpetas encontramos que los flujos llegan de dos formas:
    - **Archivos de cada fuente** (carpeta de datos del Objetivo 2):
      - cada uno trae sus propias unidades (µmol, nmol, g/m²/h);
      - los de metano del IDEAM tienen el flujo vacío: traen la concentración de los viales medida con FID, y falta calcular el flujo.
    - **Bases armonizadas del Objetivo 1:** unos 4.439 flujos de CO₂ y 1.800 de CH₄, con las unidades unificadas, una marca de calidad por dato y el metano del IDEAM ya calculado.

    Si la plataforma carga los archivos de cada fuente, tiene que repetir ese trabajo, y el asistente podría promediar unidades distintas o datos que el Objetivo 1 ya marcó como dudosos. Entonces:
    - ¿la plataforma debería cargar los flujos desde las bases armonizadas?
    - ¿esas bases son definitivas o siguen cambiando, y quién las mantiene?
    - si se carga desde las dos, ¿cuál manda cuando no coinciden?
22. **Datos de los aliados:** ¿cuándo empiezan a llegar y en qué formato? ¿Hay una fecha acordada?
23. **Estándares de datos:** ¿qué estándares deben cumplir los datos (formato, metadatos, vocabularios, unidades) para que el IDEAM los oficialice y para el resto de entidades que los van a usar?
24. **Niveles de acceso y bot:** la plataforma tiene cuatro niveles: ciudadano, investigador, reportador y administrador ([[Catálogo de funcionalidades y roadmap#Roles de acceso (F57)]]).
    - ¿Esos son los definitivos? Falta la matriz de unos 18 actores territoriales.
    - ¿Qué debe mostrarle el bot a cada persona cuando consulta algo? Por ejemplo, qué datos, con qué detalle de ubicación y qué archivos.
25. **Validaciones del bot:** ¿qué validaciones o pruebas tiene que pasar el bot para darse por aceptado? Por ejemplo, para el TRL 6, para el comité científico o para la DTI. Queremos diseñar desde ya con esos criterios.

## Para Milena ([[Milena González]]) y Dani ([[Daniel Ubaque]]): propósito del bot

26. **Cómo responde el bot:** en la entrada, el diccionario de campo convierte lo cualitativo en cuantitativo ("huele a huevo podrido" → metano). ¿En la respuesta se hace el camino inverso? Es decir, ¿el bot traduce el dato científico a algo que la comunidad entienda?
    - El catálogo ya tiene el "diccionario de campo inverso" (F59 a F61), y las comunidades pidieron que la plataforma "narre" la información ([[Asistente IA y bot#Especificación]]).
    - ¿Eso es para todos, o el bot responde en lenguaje científico o comunitario según quién pregunta?
    - Si se traduce, ¿se muestra también el valor con su unidad, para no perder precisión?
27. **Para qué sirven las fotos:** en el ejercicio de Telegram el propósito está claro: cada foto tiene una medición de la misma hora, y se busca aprender el vocabulario local, asociar lo que la gente describe con lo medido y, a futuro, estimar emisiones donde no hay sensores ([[Asistente IA y bot#Monitoreo participativo (con el Objetivo 3)]]).
    - Pero cualquiera puede subir una foto por el chat: Gemini la valida, la interpreta ("está soleado") y la guarda. ¿Para qué se usan esas fotos?
    - ¿Se cruzan con las mediciones de los sensores del mismo sitio y hora?
    - ¿La interpretación de Gemini cuenta como dato, o solo como apoyo para el monitoreo participativo?


## Preguntas de William (líder – IA) al equipo

Son las preguntas que William, como líder – IA, propone al equipo para el lunes. No repiten las 27 de arriba. Cada una trae una respuesta propuesta para confirmar o corregir. Se numeran W1 a W18.

### Canal y arquitectura del bot

**W1. ¿El motor debe quedar atado a Telegram o a un canal genérico?**
Propuesta: el motor (`ia-functions`) recibe un mensaje normalizado. Cada canal (Telegram, WhatsApp, Instagram) es un adaptador que solo traduce. Así un canal nuevo no toca el motor. Ver `William líder – IA/Arquitectura/Arquitectura IA v0.1.md`.

**W2. ¿Instagram entra en el alcance del Anexo 2 o es una decisión nueva?**
Propuesta: no se compromete fecha. Se deja el adaptador previsto. Instagram Messaging requiere cuenta profesional de Meta y permisos, así que se decide con el mismo proveedor que WhatsApp.

**W3. ¿Hay una cuenta de Meta Business a nombre de la PUJ o del proyecto?**
Propuesta: si no existe, es el primer trámite de WhatsApp e Instagram. Sin esa cuenta no hay canal, y el registro toma semanas.

**W4. ¿Quién mantiene el webhook de Telegram y con qué secreto se valida?**
Propuesta: el webhook debe validar un token secreto en cada petición. Hoy no está confirmado. Lo listamos como hallazgo y no como pregunta de fondo.

**W5. ¿El chat web tiene memoria persistente por usuario?**
Hoy el historial del chat web vive solo en memoria del navegador o del servidor, según las notas. Propuesta: definir si la memoria es por sesión, por persona registrada o por número de teléfono, porque eso cambia la retención (ver pregunta 12 de Juan).

**W6. ¿Hay dos asistentes distintos (backend y ia-functions)?**
Las notas del cronograma hablan de dos copias. Propuesta: confirmar cuál es el oficial y retirar la otra antes del piloto.

### Consentimiento, privacidad y comunidades

**W7. ¿Qué texto de consentimiento informado va a ver la persona antes de enviar una foto, un audio o su ubicación?**
Propuesta: redactar el texto con jurídica. Debe decir qué se guarda, para qué, quién lo ve y cómo se borra. Hoy no existe. Es prerrequisito del WhatsApp comunitario.

**W8. ¿Cómo se atiende la consulta previa con comunidades indígenas, por ejemplo en La Chorrera?**
Propuesta: el piloto no empieza en territorio indígena hasta tener un acuerdo de consulta. El bot puede funcionar en otro piloto mientras tanto.

**W9. ¿Qué pasa con menores de edad que envían fotos o audios?**
Propuesta: regla de no capturar imágenes de personas identificables y avisar al usuario antes de enviar. Lo define jurídica.

**W10. ¿Quién puede pedir que se borre un dato que envió una persona?**
Propuesta: un procedimiento de supresión con plazo, aunque el borrado de `messages` no esté implementado todavía.

### Calidad y evaluación

**W11. ¿Qué significa "respuesta correcta" para cada tipo de pregunta?**
Propuesta: tres clases. Datos (la cifra existe y la unidad es correcta), contexto (la fuente se cita) y conceptos (la explicación es fiel a la fuente). Cada clase tiene su criterio en la línea base de evaluación.

**W12. ¿Qué porcentaje de alucinación es aceptable antes de un piloto?**
Propuesta: meta inicial de cero cifras inventadas en el banco de pruebas, y revisión humana de todas las respuestas que citen un número.

**W13. ¿Quién, del lado científico, firma la validez de un banco de preguntas?**
Propuesta: un ecólogo y un científico de datos por comité. Sin esa firma la evaluación no cuenta para el hito.

**W14. ¿Se puede comparar el asistente con un modelo sin RAG para medir cuánto aporta el RAG?**
Propuesta: sí, como control. Es barato y dice si la recuperación sirve. Ver línea base.

### Costo, capacidad y operación

**W15. ¿Cuál es el tope mensual de gasto en tokens y en servicios?**
Propuesta: fijar un techo por mes con alerta al 80%. Sin techo no se puede pedir presupuesto con respaldo.

**W16. ¿Qué hace el servidor cuando se queda sin memoria?**
El servidor tiene 1,9 GB de RAM y la IA ya se cayó por falta de memoria, según la propuesta previa. Propuesta: medir antes de cualquier decisión de máquina. Hay que pedir el informe de la prueba de carga con 15, 50 y 100 usuarios.

**W17. ¿Hay conectividad en los páramos?**
Propuesta: si no la hay, el bot necesita carga diferida. Se pregunta a Milena qué sitios del piloto tienen señal.

### Seguimiento del contrato y del proyecto

**W18. ¿Hay alguna reunión mensual de seguimiento con el comité, y cómo se reporta la actividad al supervisor?**
Propuesta: el informe mensual de contrato usa el formato "Informe para equipo técnico", que incluye un balance financiero del contrato. Confirmar fecha de corte y quién firma el visto bueno.
