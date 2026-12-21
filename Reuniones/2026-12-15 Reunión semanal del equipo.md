---
tipo: reunion
fecha: 2026-12-15
hora: "11:28 (aprox.)"
duracion: 1 h 3 min (grabados los últimos 52 min)
asistentes: ["[[Milena González]]", "[[William Herrera]]", "[[Jenny Díaz]]", "[[Martín Otálora]]", "[[Paola Lozano]]", "[[Andrea Chaparro]]", "[[Viviana Bautista]]", "Juan Baez"]
fuente: Grabación de Teams transcrita con Whisper (large-v3) + capturas de pantalla
---
# Reunión semanal del equipo — 15 de diciembre de 2026

Fue la reunión semanal del [[Objetivo 2]]. Cada frente contó sus avances y Juan presentó los primeros resultados de la evaluación del asistente.

> [!info] Límites de la grabación
> - **No se grabaron los primeros 11 minutos**, mientras la gente se conectaba (lo confirmó Juan). La grabación empieza cuando Milena ya hablaba de los consentimientos.
> - **El micrófono de Juan no quedó grabado.** Su presentación se registra por el documento que preparó, no por lo que dijo.
> - Los asistentes son los que se ven en pantalla. [[Daniel Ubaque]] no aparece.
> - Whisper no separa a los hablantes: se identificaron por las capturas y por el contexto.

## 1. Consentimientos: lo que salió de la reunión del 14 de diciembre

- **Milena:** hay que tener claro desde ya **qué uso se les dará a los datos y qué datos se van a usar**, para ponerlo en la cláusula de los formatos de autorización. Si después se les da un uso que no está ahí, toca volver a firmar todos los consentimientos.
- **William:** propuso aceptar **con un botón en el bot o en la plataforma**, con una advertencia clara, y avisar por el mismo bot cuando cambien los términos. El dato sería anónimo, aunque se guarda la ubicación.
- **Milena:** le pareció bien para la plataforma, pero la Javeriana necesita un respaldo físico o digital. También hay que **preguntar si la persona quiere ser anónima**: algunas quieren que su nombre aparezca, para crear redes de monitoreo.
- **Andrea:** con Dani había pensado algo parecido, tipo términos y condiciones, quizá con la persona identificada en la plataforma para tener trazabilidad.
- **La Vicerrectoría de Investigación tiene un formato base** y lo va a enviar. El equipo lo adapta, lo devuelve para que lo validen y pregunta si se puede aplicar igual en la plataforma.
- Milena y Dani quieren empezar a revisarlo con Andrea y después compartirlo con el equipo.
- **En lo grabado no se habló de cuánto tiempo se guardan las conversaciones.** La pregunta sigue abierta ([[Preguntas abiertas]]).

Lo que cambia para el frente de IA está en [[Insumos para lineamientos éticos#Lo que salió de jurídica (14 de diciembre de 2026)]].

## 2. Validación de la carga (Viviana)

- Revisó los flujos de validación. Le faltan los archivos del frente de datos con los **rangos permitidos y las clasificaciones de cada metodología**. Esta semana se dedica a eso.
- Cuando se suba un archivo, la plataforma avisará si un dato no corresponde.
- Tiene pendiente el metadato de las torres, que le envía Milena. La visualización de torres la va a trabajar con Paola.

## 3. Valores y límites por atributo (Martín)

- Mostró la hoja con los valores y límites de cada atributo de biomasa. Le falta **MOM**, que hace entre el 15 y el 16 de diciembre.
- **Ecosistemas:** el IDEAM publicó en 2025 un mapa con **91 categorías**, con datos de 2017. El equipo lo vio demasiado detallado. Además, Gerald ya había pedido categorías que no están en el catálogo, como "bosque húmedo" y "bosque andino".
- **Conclusión:** el ecosistema queda **abierto** por ahora, y el mapa del IDEAM puede servir para **validar por ubicación** (avisar si alguien reporta una costa en Boyacá). Detalle en [[Carga de datos y plantillas#Valores permitidos y ecosistemas (15 de diciembre de 2026)]].
- Queda pendiente hablar con el equipo de geografía, que trabaja en coberturas de alta montaña.

## 4. DTI, ETL y plantillas (Andrea)

- Con Dani revisó **punto por punto el correo de la DTI** y armó un documento con lo que puede hacer cada uno. Algunas cosas se dejan para más adelante.
- **ETL:** el 14 de diciembre se reunieron Dani, Martín y Andrea. Las bases de RENARE que eligieron son de **biomasa**, y desde el chat por ahora solo se podían cargar **flujos**. Dani lo está adaptando y podía quedar esa misma noche. Después siguen Andrea y Martín.
- Preparó la plantilla de **COS** con la descripción de cada campo, las opciones, otras formas aceptadas y los límites.
- Está revisando el **almacenamiento de Lightsail**: qué se deja, qué se borra y qué se mueve.
- **Presupuesto de la actividad 2.4 (hardware):** falta mostrárselo en detalle a [[Juan Carlos Benavides]]. La compra no se haría este año.

## 5. Flujos y ejercicio de Telegram (Jenny)

- Asoció las variables de flujos con las de la plataforma y agregó las definiciones en español de las coberturas IGBP.
- Presentó el **análisis del ejercicio de Telegram** con corte al 13 de diciembre. Las preguntas de biodiversidad animal y de agua son las que más reciben "no sé" o "no aplica".
- **No pudo comparar los audios con sus transcripciones, porque los audios se borran a los 5 días.** Dani va a revisar si se pueden recuperar. Jenny hará una muestra por usuario para comparar con la descripción de la IA.
- Las cifras y las prioridades están en [[Asistente IA y bot#Análisis del ejercicio de Telegram (corte del 13 de diciembre de 2026)]].
- **Ecopetrol:** se resolvió una parte. Faltan datos de Gerald, y Jenny le escribe.
- Los datos de los proyectos ya están en la carga, pero **no pasan a la plataforma hasta que exista la validación de rangos**.

## 6. Frente de IA (William y Juan)

- **William** contó la reunión que tuvo con Juan el **14 de diciembre**:
  - el mecanismo de evaluación ya está construido, así que ahora toca **auditarlo**: revisar la calidad y la representatividad de las 118 preguntas y el comportamiento del bot, pregunta por pregunta. Es el trabajo de esta semana;
  - lo que hizo Juan se va a subir a la **máquina de pruebas de William**, para que el equipo lo pueda usar sin tocar código;
  - falta revisar el **reconocimiento de voz**: cómo un audio se vuelve pregunta;
  - con todo eso se define el **nivel de confiabilidad** del bot.
- **Juan** presentó la línea base A0: el bot actual responde bien el **63,1 %** de las preguntas ([[Documentos#Presentación de la reunión del 15 de diciembre]]). Los resultados están en [[Motor de IA (ia-functions)#Línea base A0 (diciembre de 2026)]].
- **Reparto:** Juan programa y William documenta el **alcance funcional del bot**. De ese documento salen los requerimientos de infraestructura: tiempos, consumo y costos. Se espera un avance para la próxima reunión.
- **Compras:** si hacen falta servicios o herramientas, hay que avisar y no pagarlos del bolsillo propio. El proceso es lento ([[Infraestructura y proveedores de IA#Cómo pedir compras]]).
- **ETL:** cuando Dani termine lo de biomasa, Andrea y Milena quieren una reunión para que el frente de IA diga si se está haciendo de forma eficiente y qué implementaría.

## 7. Diseño (Paola)

- Se confirmó que [[Fabio Rodríguez]] **salió del proyecto**. Paola reorganizó el cronograma.
- Esta semana empieza con la **arquitectura de información**: el mapa del sitio actual frente al propuesto. Muestra avances el 22 de diciembre.
- Falta la reunión con Comunicaciones, que coordina Milena.

## 8. Próximas reuniones

| Fecha | Reunión |
| --- | --- |
| Viernes 18 de diciembre, 2:00 p. m. | **Presencial, en la Universidad**, con [[Juan Carlos Benavides]]. Milena envía el edificio y el salón |
| Martes 22 de diciembre | Reunión semanal, virtual |
| Primera semana de enero de 2027 | Una reunión, jueves o viernes antes del puente. Por confirmar |

Las demás reuniones del próximo mes son virtuales, porque los profesores salen a vacaciones.

## Compromisos

- **William y Juan:** auditar las 118 preguntas y llevar el flujo a la máquina de pruebas.
- **William:** avance del documento del alcance funcional del bot.
- **Martín:** valores y límites de MOM.
- **Viviana:** validación de rangos en la carga.
- **Dani:** carga de biomasa desde el chat y revisar si se recuperan los audios.
- **Jenny:** subir la presentación del análisis, escribirle a Gerald y hacer la muestra por usuario.
- **Paola:** primera versión de la arquitectura de información.
- **Milena:** metadato de torres para Viviana, reunión con Comunicaciones y datos de la reunión del 18.

Las tareas del frente de IA están en [[Pendientes]].
