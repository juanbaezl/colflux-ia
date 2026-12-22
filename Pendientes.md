---
tipo: seguimiento
---
# Pendientes

Las tareas usan el formato del plugin Tasks: `📅` es la fecha límite y `⏫` marca prioridad alta. Son las tareas del frente de IA; cada uno puede marcar las suyas.

## Arranque (diciembre 2026)

- [x] Reunión técnica de seguimiento con el equipo 📅 2026-12-02 ✅ 2026-12-02 → [[2026-12-02 Revisión de la plataforma]]
- [x] Leer la parte del Anexo 2 sobre herramientas de IA y llevar dudas concretas a la reunión técnica 📅 2026-12-02 ✅ 2026-12-02
- [x] **Armar el cuestionario de dudas para la reunión del lunes**, como hizo el equipo de diseño. Listo en [[2026-12-07 Cuestionario técnico]], con 27 preguntas ([[2026-12-02 Revisión de la plataforma#Acuerdos y logística]]) 📅 2026-12-07 ⏫ ✅ 2026-12-07
- [x] Leer la [[Documentos#Exploración del proyecto|Exploración del proyecto]] y elegir qué preguntas candidatas (sección 14) se llevan y a quién. Pasaron cinco al cuestionario (21 a 25) 📅 2026-12-07 ✅ 2026-12-03
- [x] Reunión de Juan con [[William Herrera]] para repartir los frentes y preparar las dudas. Material listo en [[2026-12-04 Integración con William]] 📅 2026-12-04 ✅ 2026-12-04
- [x] Pedirle a [[Daniel Ubaque]] las **recomendaciones de seguridad de la DTI** y su **anexo con el flujo de pruebas del modelo**. Las recomendaciones llegaron; el banco de preguntas y las pruebas siguen pendientes 📅 2026-12-04 ✅ 2026-12-07
- [x] **Flujo de evaluación:** banco versionado, corridas y modelo juez. La primera corrida (A0, el modelo actual) ya está: 63,1 % de precisión ([[Motor de IA (ia-functions)#Línea base A0 (diciembre de 2026)]]) 📅 2026-12-11 ⏫ ✅ 2026-12-15
- [ ] **Auditar el banco y el bot, pregunta por pregunta** (Juan y William): calidad y representatividad de las 118 preguntas y causas de las fallas. De ahí salen las tareas de mejora ([[2026-12-15 Reunión semanal del equipo]]) 📅 2026-12-18 ⏫
- [ ] Llevar el flujo de evaluación a la **máquina de pruebas de William**, para que el equipo lo use sin tocar código ([[2026-12-15 Reunión semanal del equipo]])
- [ ] [[William Herrera]]: **documento del alcance funcional del bot**, del que salen los requerimientos de infraestructura (tiempos, consumo y costos). Avance para la próxima reunión semanal ([[2026-12-15 Reunión semanal del equipo]]) 📅 2026-12-22
- [ ] Correr **A1** (filtro de tema), **A2** (agentes por intención) y **A3** (otros modelos, con la gráfica de precisión frente a costo) contra la línea base ([[Documentos#Comparación de arquitecturas]])
- [ ] Confirmar con [[Daniel Ubaque]] qué versión de `anyio` corre en producción ([[Hallazgos de seguridad y calidad#Hallazgos de la línea base A0]])
- [ ] Reunión sobre el **ETL** con [[Andrea Chaparro]] y [[Milena González]], cuando Dani termine la carga de biomasa: opinar si es eficiente y qué implementar ([[2026-12-15 Reunión semanal del equipo]])
- [ ] Reunión **presencial** con [[Juan Carlos Benavides]] en la Universidad, a las 2:00 p. m. Milena envía el salón ([[2026-12-15 Reunión semanal del equipo]]) 📅 2026-12-18
- [ ] Definir con [[Andrea Chaparro]] y Dani **qué datos usa el asistente y para qué**, para la cláusula del consentimiento, y cómo sería la aceptación con un botón en el bot ([[Insumos para lineamientos éticos#Lo que salió de jurídica (14 de diciembre de 2026)]])
- [ ] **Medición propia de tokens y costo:** leer el `usage` real de cada respuesta, sumar por conversación, guardar por llamada con precios en configuración, mostrar al equipo al cerrar el chat y alertar por umbral diario ([[Motor de IA (ia-functions)#Medición propia de tokens y costo]])
- [ ] Montar **Prometheus y Grafana livianos** (servidor, contenedores, URLs) con un tablero que incluya la tabla de tokens. Primero en el servidor de pruebas de William ([[Infraestructura y proveedores de IA#Monitoreo: Prometheus y Grafana frente a Langfuse]])
- [x] Mostrar el flujo de evaluación, el diagrama y la [[Documentos#Comparación de arquitecturas|comparación de arquitecturas]] (acordar la regla de decisión) en la reunión de todo el equipo; William muestra su servidor de contenedores ([[2026-12-07 Dudas COLFLUX]]) 📅 2026-12-09 ⏫ ✅ 2026-12-09 → todos aprobaron ([[2026-12-09 Reunión semanal del equipo]])
- [x] **Arrancar el desarrollo** en una rama nueva de `ia-functions`: el flujo de evaluación y la integración del orquestador propuesto, en el orden de [[Banco de evaluación#Para empezar el desarrollo]] ([[2026-12-09 Reunión semanal del equipo]]) ⏫ ✅ 2026-12-15 → rama `feat/linea-base-bot`, con la evaluación. La integración del orquestador sigue en A1 y A2
- [ ] Levantar el backend local con los datos de demostración (`seed_ghg_data`) y, cuando el equipo pase la copia de los datos reales, repetir las corridas con ella ([[2026-12-09 Reunión semanal del equipo]]). **Al 15 de diciembre:** A0 no usó los datos de demostración, sino una copia congelada de la API pública del 11 de diciembre. Falta la copia completa que pasa el equipo
- [ ] Reunión para conocer el ETL (por confirmar) ([[2026-12-09 Reunión semanal del equipo]]). No hay registro de que se haya hecho el 11 de diciembre; la nueva, sin fecha, está en la lista de arriba
- [ ] Llevar a la reunión del miércoles las preguntas del cuestionario que quedaron sin responder ([[2026-12-07 Cuestionario técnico]]) 📅 2026-12-09
- [x] Recibir de [[Daniel Ubaque]] el banco de preguntas y las pruebas ([[Batería de pruebas del asistente]]) ✅ 2026-12-09
- [x] Recibir de [[Daniel Ubaque]] el acceso a Cerebras y las claves que usa el equipo, para Juan y para William. Quedó en darlos entre el 9 y el 10 de diciembre; Juan se lo volvió a pedir esa tarde ([[2026-12-07 Dudas COLFLUX]], [[2026-12-09 Reunión semanal del equipo]]) 📅 2026-12-10 ✅ 2026-12-15 → la línea base se corrió en Cerebras. Falta confirmar si William también tiene el suyo
- [ ] Pedir a [[Daniel Ubaque]] los dos archivos que hacen falta para recargar localmente los documentos del bot (`document_chunks`). Ninguno está en `ia-functions`; Juan buscó en todas las ramas el 9 de diciembre de 2026 ([[Banco de evaluación#Para empezar el desarrollo]]):
	- `diccionario_terminos_paramo_v2.xlsx`, el que está cargado en producción. Se carga con `cargar_diccionario.py`. En la carpeta compartida solo está `diccionario_terminos_paramo.xlsx`, que es anterior: tiene 48 términos (38 con regla cuantitativa) y la v2 tiene 63. El documento de Dani solo trae la observación, la variable y la regla, sin las definiciones ni las interpretaciones;
	- ~~`entrevista_ejemplo.txt` (don Aurelio)~~, que usan B35, B36 y M08 para probar las citas. **No está en la wiki ni en la historia del repo**: según el documento de Dani, se cargó a mano cuando arrancó el bot. **Resuelto (9 de diciembre de 2026):** Juan la buscó en producción y sigue en la base. El bot devolvió el texto completo, con su fuente, y Juan lo guardó fuera del repo. Pasa a la rama nueva de `ia-functions` como archivo de prueba para la carga local. Solo falta confirmarle a Dani que es idéntico al original: en el texto que devolvió el bot, la última respuesta repite el final de la anterior. Aparte de esa, en producción también está `prueba-entrevista-paramo.pdf` (don Julio, Monquetiva), subida desde el chat.
- [x] Completar el banco con lo que le falta a la batería: preguntas mixtas, válidas que parecen fuera de tema, wiki, registro por chat, Excel, grupos y sesión, más la intención y la herramienta esperadas de cada pregunta ([[Batería de pruebas del asistente#Lo que falta para la comparación de arquitecturas]]) → [[Banco de evaluación]] ✅ 2026-12-09
- [ ] Revisar con el equipo qué recomendaciones de la DTI le tocan al frente de IA (1 tableros de consumo, 2 llaves restringidas, 3 términos de los proveedores) ([[Infraestructura y proveedores de IA#Recomendaciones de la DTI]]). Andrea y Dani ya repartieron los puntos en un documento: pedírselo ([[2026-12-15 Reunión semanal del equipo]])
- [ ] [[William Herrera]]: recuperar dónde anotó las claves accesibles desde internet ([[Hallazgos de seguridad y calidad]])
- [ ] Diseñar el flujo de validación de las **mediciones dictadas por chat**: quién valida, con qué reglas, cómo se marca el origen y cómo pasa a la plataforma ([[Motor de IA (ia-functions)#Mediciones dictadas por chat]])
- [ ] Cambiar el asistente para que muestre la **zona del reporte** y no las coordenadas del dispositivo, en archivos subidos y en mediciones por chat ([[Hallazgos de seguridad y calidad]], hallazgo 7)
- [ ] Diseñar la privacidad de los chats: anonimización, borrado a pedido, borrado periódico configurable y cifrado de lo sensible ([[Insumos para lineamientos éticos#Decisiones de diseño del frente de IA]])
- [ ] Hacer que el asistente indexe **solo las secciones públicas de la wiki**: filtrar por ruta en `wiki.py`, con las secciones permitidas en una variable de entorno, y borrar del índice lo interno que ya está cargado ([[Motor de IA (ia-functions)#RAG y embeddings]])
- [ ] Definir las validaciones que debe pasar el bot (TRL 6, comité científico, DTI) 📅 2026-12-18
- [ ] Revisar a fondo los procesos actuales del motor de IA y proponer mejoras, qué reutilizar y qué cambiar. Es lo primero que pidió Dani ([[Motor de IA (ia-functions)]])
- [ ] Hacer el **diagrama de flujo del orquestador**: detectar el tipo de entrada, filtrar el tema, clasificar y pasar a agentes especializados, con un auditor. Incluir el costo en tokens de cada paso ([[Motor de IA (ia-functions)#Propuesta de orquestador (2 de diciembre de 2026)]])
- [ ] Probar en el asistente, como anónimo, si muestra la lista de archivos subidos y la ubicación del dispositivo. Usar una foto de Juan, subida con sesión de reportador, para no tocar datos de otras personas ([[Hallazgos de seguridad y calidad]], hallazgo 7)
- [ ] Armar el conjunto de audios de referencia para evaluar Whisper (lo actual frente a `hotwords`, glosario por sitio, baja confianza y un modelo más grande) ([[Motor de IA (ia-functions)#Transcripción con Whisper]]). William también pidió revisar cómo el audio se vuelve pregunta ([[2026-12-15 Reunión semanal del equipo]]). Ojo: los audios se borran a los 5 días, hay que guardar la muestra antes
- [ ] Proponer una política de retención para `messages` y un vencimiento para `pending_confirmations`. En lo que se contó de la reunión del 14 de diciembre con jurídica no hubo un plazo ([[2026-12-15 Reunión semanal del equipo]]) ([[Motor de IA (ia-functions)#Lo que falta (verificado en el código)]])
- [ ] Proponer la CI en los PR: pruebas, Bandit y revisión con criterios OWASP ([[Arquitectura y repositorios#Flujo de trabajo con Git]])
- [ ] Revisar Graphify, CodeGraph y CocoIndex, que recomendó William para gastar menos tokens al programar con agentes
- [ ] Proponer la arquitectura de máquinas para el segundo prototipo (frontend, backend, IA y GPU), dentro de los créditos autorizados ([[Infraestructura y proveedores de IA#Infraestructura actual y próxima fase]])
- [ ] Aceptar la invitación a la organización `colflux` en GitHub, antes de que expire, y revisar los repositorios y los flujos de GitHub Actions ([[Recursos y accesos#GitHub]]) 📅 2026-12-09 ⏫
- [x] Revisar el **Anexo 2** (documento técnico general) y anotar dudas técnicas en [[Preguntas abiertas]] 📅 2026-12-15 ✅ 2026-12-02 → [[Anexo 2 - Documento técnico]]
- [x] ~~Pedirle a [[Milena González]] el Anexo 5~~: era el Anexo 2 ✅ 2026-12-02
- [x] Registrar a Juan en [colflux.com](https://colflux.com) y probar el asistente. Llevar preguntas puntuales a la reunión técnica ([[Asistente IA y bot]]) 📅 2026-12-02 ✅ 2026-12-02 → no tiene barreras de tema
- [ ] Proponer una herramienta o un enfoque para el ETL de archivos semiestructurados. El equipo pidió ayuda explícitamente ([[Retos técnicos#1. Estandarización y ETL de datos semiestructurados]])
- [ ] Investigar qué tan legal es que el bot tome la última ubicación registrada del dispositivo. Es una idea de [[William Herrera]], que le preguntó a Juan si sabía algo del tema ([[Retos técnicos#3. Geolocalización, privacidad y marco legal]])
- [ ] Evaluar opciones técnicas y legales para capturar la ubicación y los metadatos (EXIF, marca de tiempo) en cada tipo de entrada: fotos, audios, archivos y texto ([[Retos técnicos#3. Geolocalización, privacidad y marco legal]])
- [ ] Pedir la diapositiva con los sitios de trabajo de cada aliado ([[Aliados]])
- [ ] Revisar el mapeo manual en "Gestión de datos" antes de proponer el ETL. Los conjuntos de RENARE ya están en la carpeta compartida ([[Carga de datos y plantillas#Los conjuntos "fácil" y "difícil"]])
- [ ] Preguntarle a [[Viviana Bautista]] cómo funcionan las capas de la carga (pendiente → promovido, "bronce") y el modelo de datos ([[Carga de datos y plantillas]])
- [ ] Responder el ejercicio de fotos de Telegram (dos grupos más, cuatro fotos) ([[Asistente IA y bot#Monitoreo participativo (con el Objetivo 3)]])
- [ ] Confirmar que Milena agregó a Juan al grupo de WhatsApp del Objetivo 2
- [x] Probar el chat en `https://colflux.com` con la consola del navegador abierta ([[Motor de IA (ia-functions)#Hallazgos de riesgo]]) 📅 2026-12-03 ✅ 2026-12-03 → no falla en producción
- [ ] Clonar `backend`, `ia-functions` y `frontend`, y levantarlos en local con la guía de la wiki ([[Arquitectura y repositorios#Desarrollo local]])
- [x] Leer el código de `ia-functions`, `backend` y `frontend` ✅ 2026-12-02
- [ ] Reportar en privado a [[Daniel Ubaque]] y [[Viviana Bautista]] los hallazgos de seguridad 1 a 7 ([[Hallazgos de seguridad y calidad]]) 📅 2026-12-04 ⏫
- [x] Confirmar qué `EMBEDDING_MODEL` y qué `LLM_PROVIDER` corren en producción ✅ 2026-12-02 → e5 multilingüe y Cerebras ([[Motor de IA (ia-functions)]])
- [ ] Diseñar la búsqueda híbrida (pgvector + texto en español de PostgreSQL) y un índice vectorial, siguiendo el formato de las specs del repo ([[Motor de IA (ia-functions)#RAG y embeddings]])
- [ ] Proponer que el historial del chat se derive del token verificado y no del `usuario` que manda el cliente ([[Hallazgos de seguridad y calidad]])
- [ ] Proponer métricas agregadas de tokens y latencia, a partir de las trazas que ya existen. Es la base de un informe periódico de desempeño ([[Motor de IA (ia-functions)#Costo por llamada (tokens)]])
- [ ] Usar las transcripciones, los glosarios y el diccionario del sprint de mayo como conjunto de evaluación de embeddings y búsqueda híbrida ([[Plan de trabajo OE2#Sprint de mayo de 2026 (Scrum)]])
- [ ] Empezar el borrador de los lineamientos éticos a partir de las brechas identificadas ([[Insumos para lineamientos éticos]])

## Recurrentes

- Reunión semanal del Objetivo 2, los martes de 11:30 a. m. a 1:00 p. m., con los avances de la semana ([[Objetivo 2#Ritmo de trabajo]]).
