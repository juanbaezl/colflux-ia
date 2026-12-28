# Graph Report - colflux-ia  (2026-12-28)

## Corpus Check
- 71 files · ~100,304 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 3 file(s) not represented in the graph (top: (none) 3)

## Summary
- 611 nodes · 1063 edges · 46 communities (39 shown, 7 thin omitted)
- Extraction: 87% EXTRACTED · 13% INFERRED · 0% AMBIGUOUS · INFERRED: 133 edges (avg confidence: 0.86)
- Token cost: 866,901 input · 0 output

## Graph Freshness
- Built from commit: `610f7e15`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Objetivo 2.md
- Cuestionario técnico (2026-12-07)
- Hallazgos de seguridad y calidad.md
- Exploración y diagnóstico del motor de IA (Anexo 1)
- Carga de datos y backend
- Reunión semanal del equipo — 9 de diciembre de 2026
- Aliados.md
- Paquete de trabajo 2: la plataforma (actividades 2.1 a 2.4)
- Documento de lineamientos éticos y técnicos para el uso de IA en COLFLUX
- Monitoreo comunitario y bot
- ETL y mapeo de columnas
- Vault y documentos
- Exploración del proyecto COLFLUX (Anexo 2, v0.1)
- Preparación reunión técnica (2026-12-02)
- Arquitectura y repositorios
- Base armonizada de flujos del OE1
- Factores de emisión
- OE2, actividades y acceso
- Anexo 3 presupuesto (talento humano)
- Reunión semanal OB2 (2026-12-01)
- Exploración del proyecto COLFLUX (Anexo 2, v0.1)
- Búsqueda y evaluación
- Apoyo administrativo
- Catálogo de funcionalidades y roadmap
- Cuestionario del lunes 7 de diciembre (27 preguntas)
- Mapa de responsabilidades
- Tareas de William (líder – IA)
- Viviana Bautista
- Decisiones.md
- README.md
- Lo que falta.md
- Auditoría de las preguntas del bot (línea base A0)
- Arquitectura de IA (borrador v0.1)
- Línea base de evaluación (borrador v0.1)
- Hoja de ruta del frente de IA (borrador)
- Mapa de responsabilidades
- Tareas de William (líder – IA)
- Tema de la reunión
- Decisiones.md
- Avances de William, semana del 28 de diciembre
- Proyecto COLFLUX (Sistema Integrado de Observación y Cuantificación de Carbono)
- Urgentes.md
- Lo que falta.md
- William líder – IA/README.md
- Canal WhatsApp (requerido por el Anexo 2; Telegram no cuenta como cumplimiento)
- Objetivo 2/README.md

## God Nodes (most connected - your core abstractions)
1. `Reto 3: geolocalización, privacidad y marco legal` - 10 edges
2. `Cuestionario del lunes 7 de diciembre (27 preguntas)` - 9 edges
3. `ia-functions (motor de IA)` - 9 edges
4. `Repositorio ia-functions (motor de IA)` - 9 edges
5. `Copia local de la carpeta compartida` - 8 edges
6. `Frentes del equipo del Objetivo 2` - 8 edges
7. `AgentOrchestrator (agente conversacional único)` - 8 edges
8. `Documento de lineamientos éticos y técnicos para el uso de IA en COLFLUX` - 8 edges
9. `FailoverProvider (cerebras -> groq -> gemini)` - 7 edges
10. `Ventanas (sitios piloto) del Anexo 2` - 7 edges

## Surprising Connections (you probably didn't know these)
- `Requisitos del asistente con IA generativa` --conceptually_related_to--> `Asistente IA y bot de mensajería`  [INFERRED]
  Proyecto/Anexo 2 - Documento técnico.md → Objetivo 2/Asistente IA y bot.md
- `Viviana Bautista` --references--> `Plantillas por metodología (flujos, biomasa, COS, MOM, torres)`  [INFERRED]
  Personas/Viviana Bautista.md → Reuniones/2026-12-01 Reunión semanal OB2.md
- `Fabio Rodríguez` --references--> `Tabla de accesibilidad MinTIC / WCAG 2.1-2.2`  [INFERRED]
  Personas/Fabio Rodríguez.md → Reuniones/2026-12-01 Reunión semanal OB2.md
- `Búsqueda híbrida e índice vectorial` --semantically_similar_to--> `Búsqueda híbrida (pgvector + texto en español de PostgreSQL)`  [INFERRED] [semantically similar]
  Reuniones/2026-12-02 Preparación reunión técnica.md → Objetivo 2/Motor de IA (ia-functions).md
- `Tarea: derivar el historial del chat del token verificado` --semantically_similar_to--> `Derivar el usuario del token verificado`  [INFERRED] [semantically similar]
  Pendientes.md → Objetivo 2/Hallazgos de seguridad y calidad.md

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **Flujo del agente del motor de IA (orquestador, enrutador, LLM con respaldo, RAG y herramientas)** — objetivo_2_motor_de_ia__ia_functions__agent_orchestrator, objetivo_2_motor_de_ia__ia_functions__toolrouter, objetivo_2_motor_de_ia__ia_functions__failoverprovider, objetivo_2_motor_de_ia__ia_functions__ragservice, objetivo_2_motor_de_ia__ia_functions__toolregistry [EXTRACTED 1.00]
- **Flujo propuesto: filtro de tema, agentes por intención y métricas** — documentos_exploracion_motor_ia_flujo_propuesto, documentos_exploracion_motor_ia_p1_filtro_tema, documentos_exploracion_motor_ia_p2_agentes_intencion, documentos_exploracion_motor_ia_p4_metricas, documentos_exploracion_motor_ia_agentorchestrator [EXTRACTED 1.00]
- **Hallazgos que exponen datos personales (Habeas Data)** — objetivo_2_hallazgos_de_seguridad_y_calidad_hallazgo_3_usuarios_y_responsables_públicos_sin_login, objetivo_2_hallazgos_de_seguridad_y_calidad_hallazgo_4_historial_del_chat_no_protegido, objetivo_2_hallazgos_de_seguridad_y_calidad_hallazgo_7_archivos_subidos_y_ubicación_expuestos [EXTRACTED 1.00]
- **Ideas para verificar la ubicación de los reportes en campo** — objetivo_2_retos_técnicos_trazabilidad_por_marca_de_tiempo_exif, objetivo_2_retos_técnicos_plausibilidad_con_la_última_ubicación_registrada, objetivo_2_retos_técnicos_foto_anclada_al_punto_con_consentimiento_explícito [EXTRACTED 1.00]
- **Proceso administrativo de pago a contratistas de la PUJ** — personas_césar_melo, personas_liana_padilla, personas_yeraldin_roa [EXTRACTED 1.00]
- **Recorrido del dato: plantilla de carga, mapeo de columnas y normalización** — documentos_exploracion_proyecto_flujo_dato, documentos_exploracion_proyecto_plantilla_carga, documentos_exploracion_proyecto_mapeo_columnas, documentos_exploracion_proyecto_normalizar_antes_mapear, documentos_exploracion_proyecto_etl_cuello_botella [EXTRACTED 1.00]
- **Privacidad, ubicación y datos personales en el bot** — reuniones_2026_12_01_reunión_de_inicio_plausibilidad_de_la_ubicación, reuniones_2026_12_02_preparación_reunión_técnica_consentimiento_y_habeas_data, reuniones_2026_12_07_cuestionario_técnico_archivos_subidos_con_coordenadas, reuniones_2026_12_07_cuestionario_técnico_retención_de_conversaciones [INFERRED 0.75]
- **Mapeo de columnas asistido por IA entre ia-functions, backend y frontend** — objetivo_2_carga_de_datos_y_plantillas_mapeo_asistido_ia, objetivo_2_backend_y_frontend__código__ia_carga_endpoints, objetivo_2_carga_de_datos_y_plantillas_pantalla_mapeo, objetivo_2_carga_de_datos_y_plantillas_cargaarchivo [INFERRED 0.85]
- **Migración del bot a WhatsApp** — objetivo_2_asistente_ia_y_bot_whatsapp, objetivo_2_asistente_ia_y_bot_opciones_whatsapp, proyecto_anexo_2_documento_técnico_requisitos_del_bot_de_whatsapp_api_business_vía_bsp, objetivo_2_catálogo_de_funcionalidades_y_roadmap_f54, objetivo_2_plan_de_trabajo_oe2_st_2_2_10 [INFERRED 0.85]
- **Brechas de privacidad y datos personales del asistente** — objetivo_2_motor_de_ia__ia_functions__archivos_abiertos, objetivo_2_motor_de_ia__ia_functions__hallazgo_historial, objetivo_2_motor_de_ia__ia_functions__retencion_messages, objetivo_2_insumos_para_lineamientos_éticos_tratamiento_de_datos_personales_ley_1581_de_2012_y_decreto_1377_de_2013 [INFERRED 0.85]
- **Propuestas para la arquitectura del bot (2 de diciembre)** — reuniones_2026_12_02_revisión_de_la_plataforma_orquestador_de_agentes, reuniones_2026_12_02_revisión_de_la_plataforma_clasificador_barato, reuniones_2026_12_02_revisión_de_la_plataforma_barreras_de_tema, reuniones_2026_12_02_revisión_de_la_plataforma_herramientas_mcp, reuniones_2026_12_02_revisión_de_la_plataforma_evaluación_automática [INFERRED 0.85]
- **Reglas de confidencialidad y privacidad del vault** — claude_confidencialidad, claude_sin_temas_personales, claude_seguridad_reportes_privados, claude_graphify_confidencialidad [INFERRED 0.85]

## Communities (46 total, 7 thin omitted)

### Community 0 - "Objetivo 2.md"
Cohesion: 0.21
Nodes (9): Formato 02 autorización de menores, Formato 05 obras audiovisuales, Plan de trabajo del Objetivo 2, TH082 Especialista desarrollo AI (perfil del presupuesto), Tarea: borrador de lineamientos éticos, Aspectos éticos del Anexo 2 (sin datos personales ni IA), Requisitos del asistente con IA generativa, Carpeta compartida SharePoint PUJ (Proyecto Colflux) (+1 more)

### Community 1 - "Cuestionario técnico (2026-12-07)"
Cohesion: 0.05
Nodes (74): Asistente IA y bot de mensajería, Ajuste de contraste de colores de marca, Criterios MinTIC y WCAG 2.1 y 2.2, Guía de accesibilidad para quien publica contenido, Referente Mapa Pueblos (Alianza por los Bosques), Sistema de diseño v0.0.1, Descarga de datos procesados, Puntos de medición agrupados por metodología (+66 more)

### Community 2 - "Hallazgos de seguridad y calidad.md"
Cohesion: 0.13
Nodes (17): Ausencia de pruebas automáticas, Configuración insegura por defecto (DEBUG, SECRET_KEY, CORS), Hallazgo 1: reglas de autollenado escriben sin autenticación, Hallazgo 2: instituciones editables sin autenticación, Hallazgo 3: usuarios y responsables públicos sin login, Hallazgo 4: historial del chat no protegido, Hallazgo 5: posible SSRF y lectura de archivos en el ETL, Hallazgo 6: VITE_API_URL http:/ia (descartado) (+9 more)

### Community 3 - "Exploración y diagnóstico del motor de IA (Anexo 1)"
Cohesion: 0.07
Nodes (39): AgentOrchestrator (agente conversacional único), Anexo 2 Documento técnico COLFLUX v7, Arquitectura hexagonal (domain, adapters, container.py), Bot de Telegram @COLFLUXBOT, Principio: el código hace lo que el modelo hace mal (posproceso), Base COLFLUX-IA (PostgreSQL 18 + pgvector), Lo que se mantiene igual (variables, endpoints, herramientas, tablas), Diagnóstico del motor de IA (faltantes y riesgos) (+31 more)

### Community 4 - "Carga de datos y backend"
Cohesion: 0.07
Nodes (37): Validación de fotos en dos pasos, GET /api/auth/me/, Backend Django (app unica), Endpoints ia-carga (subir, confirmar), Modelo de datos Django, Permisos: DataPortalModelViewSet abierto por defecto, Falta campo de origen por medicion, Estandar BADM de AmeriFlux (+29 more)

### Community 5 - "Reunión semanal del equipo — 9 de diciembre de 2026"
Cohesion: 0.40
Nodes (5): Asistencia, Decisiones, Lo que presentó el frente de IA, Próximas reuniones, Reunión semanal del equipo — 9 de diciembre de 2026

### Community 6 - "Aliados.md"
Cohesion: 0.08
Nodes (31): Conjuntos RENARE fácil y difícil, F58 Habeas Data (Ley 1581 de 2012), Foto anclada al punto con consentimiento explícito, Login o datos abiertos, Plausibilidad con la última ubicación registrada, Reto 1: estandarización y ETL de datos semiestructurados, Reto 3: geolocalización, privacidad y marco legal, Trazabilidad por marca de tiempo (EXIF) (+23 more)

### Community 7 - "Paquete de trabajo 2: la plataforma (actividades 2.1 a 2.4)"
Cohesion: 0.20
Nodes (10): 1. Servidor de pruebas de William, 2. Telegram y WhatsApp (preguntó William), 3. Seguridad, 4. Acceso a IA generativa y modelos, 5. Roles e inicio de sesión (preguntó Juan), 6. Retención de las conversaciones (preguntó Juan), 7. Reportes y plantillas (preguntó Juan), 8. Flujo de evaluación (Juan) (+2 more)

### Community 8 - "Documento de lineamientos éticos y técnicos para el uso de IA en COLFLUX"
Cohesion: 0.22
Nodes (10): Flujo para reportar un dato, F63 Extracción de observaciones cualitativas, Documento de lineamientos éticos y técnicos para el uso de IA en COLFLUX, Lineamiento de ubicación por escalas, Retención de conversaciones, transcripciones y ubicaciones, Transparencia: sugerencia de IA frente a dato medido, Uso de proveedores de IA externos, Validación previa con las comunidades (+2 more)

### Community 9 - "Monitoreo comunitario y bot"
Cohesion: 0.12
Nodes (18): PostgreSQL con PostGIS y pgvector, Bot de Telegram (ejercicio de percepción ambiental), Diccionario de lenguaje local, colflux.com prototipo v1.0, Un solo agente con herramientas, Arquitectura hexagonal, Máquina única AWS Lightsail (saturada), Bot de Telegram (+10 more)

### Community 10 - "ETL y mapeo de columnas"
Cohesion: 0.11
Nodes (18): Avance de las corridas, Banco de evaluación del asistente, Campos de cada pregunta, Descarga en Excel (X), En el límite (L): válidas que parecen fuera de tema, Fuera de tema (F), Grupos de observación de Telegram (G), Lenguaje de la comunidad (V) (+10 more)

### Community 11 - "Vault y documentos"
Cohesion: 0.32
Nodes (8): ETL como cuello de botella del proyecto, Mapeo de columnas asistido por IA, Normalizar antes de mapear, RENARE y conjuntos de prueba fácil/difícil (EcoRegistry), ETL como cuello de botella, Rama feature/test-vivi (mapeo de columnas con IA), Mapeo de columnas con IA, Conjuntos fácil y difícil de RENARE

### Community 12 - "Exploración del proyecto COLFLUX (Anexo 2, v0.1)"
Cohesion: 0.16
Nodes (15): Anexo 2 documento técnico v7, Exploración del proyecto COLFLUX (Anexo 2, v0.1), Documento de funcionalidades (58 en 12 módulos; F08, F54-F56), Juan Baez, TH082 Especialista desarrollo AI (Ingeniero de Integración IA/API), William Herrera, Agentes de datos, documentos, campo y carga, Auditor fuera de línea (+7 more)

### Community 13 - "Preparación reunión técnica (2026-12-02)"
Cohesion: 0.20
Nodes (11): Base armonizada de flujos del OE1, Cámaras de flujo, Datos históricos del laboratorio (Ecopetrol, IDEAM, SWAMP, Amazonas, Chemonics), Datos personales en archivos fuente, OE1 · Generar (investigación y campo), OE3 · Transferir (apropiación social, OTEC), Preguntas candidatas (rol, datos, parques, proyecto), Deficiencia en generación, gestión y transferencia del conocimiento de carbono (+3 more)

### Community 14 - "Arquitectura y repositorios"
Cohesion: 0.07
Nodes (40): Base colflux-DB (PostgreSQL 16 + PostGIS), Base COLFLUX-IA (PostgreSQL 18 + pgvector), Desarrollo local con docker compose, Despliegue con GitHub Actions por SSH, Flujo de trabajo con Git (feature/fix por PR), Rutas de nginx, Arquitectura y repositorios, Produccion en AWS Lightsail (+32 more)

### Community 15 - "Base armonizada de flujos del OE1"
Cohesion: 0.31
Nodes (10): Insights IA (deshabilitado), PrototipoCOLFLUX, F54 Chatbot de WhatsApp territorial, F59-F61 Diccionario de campo inverso y motor de inferencia, Apagado de Insights IA, Catálogo de funcionalidades y roadmap, Roadmap a 3, 6 y 12 meses, Diccionario de campo (colección dictionary) (+2 more)

### Community 16 - "Factores de emisión"
Cohesion: 0.22
Nodes (9): Dudas abiertas del motor de IA (12), P11 Retención y exposición de datos, Biomasa (alometría, DAP), Factores de emisión, Mercados de carbono (fuera del alcance), Materia orgánica muerta (MOM), Avales de Parques Nacionales (Chingaza, Amacayacu, Cocuy), Ubicaciones sensibles (Parques, resguardos, bonos, privacidad) (+1 more)

### Community 17 - "OE2, actividades y acceso"
Cohesion: 0.24
Nodes (11): Actividad 2.1 Base de datos, Actividad 2.2 Prototipo (app IA generativa, bot WhatsApp), Actividad 2.3 Plataforma interactiva, Actividad 2.4 Instrumentos (ceptómetro, interfaz LI-7810), Líneas de trabajo de IA (APIs, RAG, embeddings, tool calling, historial, métricas, ética), Monitoreo comunitario, Niveles de acceso diferenciados, OE2 · Gestionar (plataforma) (+3 more)

### Community 18 - "Anexo 3 presupuesto (talento humano)"
Cohesion: 0.20
Nodes (10): Anexo 3 presupuesto (talento humano), Lineamientos éticos como prerrequisito, TH019 Experto interface IA, TH081 Líder desarrollo AI, TH083 Desarrolladores de software, Datos personales en archivos fuente, Frentes para repartir entre Juan y William, Lineamientos éticos (+2 more)

### Community 19 - "Reunión semanal OB2 (2026-12-01)"
Cohesion: 0.18
Nodes (19): Alex González, Directorio, Alejo, Camilo Chica, Edna, Gerald, Jonas, Juliana (+11 more)

### Community 20 - "Exploración del proyecto COLFLUX (Anexo 2, v0.1)"
Cohesion: 0.17
Nodes (11): Convenciones del vault del frente de IA, Estructura del vault (carpetas y notas), Graphify (grafo de conocimiento de las notas), Exploración del motor de IA (entrada del índice), Exploración del proyecto (exploracion-proyecto.html), Documentos (índice de HTML del frente de IA), Resumen para la integración con William, P8 Pruebas y seguridad en cada pull request (+3 more)

### Community 23 - "Catálogo de funcionalidades y roadmap"
Cohesion: 0.20
Nodes (10): 1. Consentimientos: lo que salió de la reunión del 14 de diciembre, 2. Validación de la carga (Viviana), 3. Valores y límites por atributo (Martín), 4. DTI, ETL y plantillas (Andrea), 5. Flujos y ejercicio de Telegram (Jenny), 6. Frente de IA (William y Juan), 7. Diseño (Paola), 8. Próximas reuniones (+2 more)

### Community 24 - "Cuestionario del lunes 7 de diciembre (27 preguntas)"
Cohesion: 0.33
Nodes (7): Cuestionario del lunes 7 de diciembre (27 preguntas), Dani (motor de IA e infraestructura), Hallazgos de seguridad y privacidad, Historial (6 turnos, 30 min, sin retención), Milena (coordinación y decisiones), Mediciones dictadas en pendiente_etl, Viviana (backend y ETL)

### Community 25 - "Mapa de responsabilidades"
Cohesion: 0.18
Nodes (12): Cruce de fotos con mediciones (IDEAM, SWAMP), Monitoreo participativo con el Objetivo 3, Opciones para WhatsApp (Cloud API, BSP, sin código, no oficiales), Vocabulario local de los territorios, Bot de Telegram @COLFLUXBOT y grupos de observación, Bug: el glosario solo ayuda en los primeros 30 s, Glosario de campo para Whisper (glosario_campo.txt), Propuesta de hotwords y glosario por sitio para Whisper (+4 more)

### Community 26 - "Tareas de William (líder – IA)"
Cohesion: 0.33
Nodes (6): Batería de pruebas del asistente, Cómo se usa, La batería, Lo que falta para la comparación de arquitecturas, Parámetros de producción, Qué trae

### Community 27 - "Viviana Bautista"
Cohesion: 0.29
Nodes (7): Código compuesto metadatos-datos, Carbono orgánico del suelo (COS), Torre Eddy Covariance, Recorrido del dato del campo a la plataforma, Información secundaria (revisión sistemática, matriz de 239 filas), Plantilla de carga (Metadato, Dato, Diccionario), Series de tiempo de torres sin plantilla

### Community 28 - "Decisiones.md"
Cohesion: 0.17
Nodes (12): 1. Nuevo formato de acta (Milena), 2. Congreso de Pasto y artículo científico, 3. Consentimiento, bucket y DTI (Andrea), 4. Validación de la carga (Viviana), 5. Seguridad, roles y ETL (Dani), 6. Telegram, Ecopetrol y carga de RENARE (Jenny y Martín), 7. Diseño de la página (Paola), 8. Frente de IA (Juan y William) (+4 more)

### Community 29 - "README.md"
Cohesion: 0.22
Nodes (9): Backend Django + DRF + PostgreSQL/PostGIS, Bot de Telegram @COLFLUXBOT, Capa de IA FastAPI hexagonal con RAG sobre pgvector y MCP, Frontend React + TypeScript + Vite + MapLibre, Infraestructura AWS Lightsail, Ingesta de datos de sensores por CSV sin telemetría, LLM Cerebras principal y Groq de respaldo (gpt-oss-120b), Pregunta: justificar diferencias con el Anexo 2 (+1 more)

### Community 30 - "Lo que falta.md"
Cohesion: 0.32
Nodes (7): F58 Protección de datos personales (Habeas Data), Hallazgo 7: archivos subidos y ubicación expuestos, Formato 01 consentimiento de mayores, Tratamiento de datos personales (Ley 1581 de 2012 y Decreto 1377 de 2013), Archivos subidos abiertos a cualquiera (privacidad), Pregunta: exposición de archivos subidos y ubicación en el asistente, Pregunta: unidades por tipo de dato

### Community 31 - "Auditoría de las preguntas del bot (línea base A0)"
Cohesion: 0.25
Nodes (8): Auditoría de las preguntas del bot (línea base A0), Comentarios, pregunta por pregunta, Gravedad alta (20), Gravedad baja (32), Gravedad media (19), Lo que más se repite, Para decidir entre Juan y William, Por dónde empezar

### Community 32 - "Arquitectura de IA (borrador v0.1)"
Cohesion: 0.25
Nodes (7): Arquitectura de IA (borrador v0.1), Decisiones propuestas, Diagrama, Mensaje normalizado (contrato), Pendiente para v0.2, Principio, Riesgos

### Community 33 - "Línea base de evaluación (borrador v0.1)"
Cohesion: 0.25
Nodes (7): 1. Banco de preguntas, 2. Métricas, 3. Juez automático, 4. Control, 5. Frecuencia y salida, 6. Qué necesitamos del equipo, Línea base de evaluación (borrador v0.1)

### Community 34 - "Hoja de ruta del frente de IA (borrador)"
Cohesion: 0.29
Nodes (6): Cronograma por tramos de contrato (propuesta previa), Fases (según la propuesta previa, 4 fases en 24 meses), Hoja de ruta del frente de IA (borrador), Pendiente de confirmar, Primeras semanas, Responsabilidades (R1 a R6, según la diapositiva del proyecto)

### Community 35 - "Mapa de responsabilidades"
Cohesion: 0.33
Nodes (5): Entregas del contrato (vigencia 1-dic-2026 a 31-mar-2027), Mapa de responsabilidades, Pregunta abierta, Responsabilidades (R1 a R6), Rol

### Community 36 - "Tareas de William (líder – IA)"
Cohesion: 0.33
Nodes (5): Coordinación y contrato, Flujo A · Arquitectura, Flujo B · Evaluación, Flujo E · Canal y producto, Tareas de William (líder – IA)

### Community 37 - "Tema de la reunión"
Cohesion: 0.33
Nodes (5): Decisiones, Preguntas abiertas, Preguntas respondidas, Próximos pasos, Tema de la reunión

### Community 39 - "Avances de William, semana del 28 de diciembre"
Cohesion: 0.40
Nodes (4): Avances de William, semana del 28 de diciembre, Esta semana, Hecho, Lo que necesita de Juan

### Community 40 - "Proyecto COLFLUX (Sistema Integrado de Observación y Cuantificación de Carbono)"
Cohesion: 0.29
Nodes (8): Proyecto COLFLUX (Sistema Integrado de Observación y Cuantificación de Carbono), Gobernanza: comités directivo, técnico y científico, Meta TRL 6, 9 ventanas (sitios piloto) en 8 departamentos, César Melo, Liana Padilla, Marian Cabrera, Yeraldin Roa

### Community 44 - "Canal WhatsApp (requerido por el Anexo 2; Telegram no cuenta como cumplimiento)"
Cohesion: 0.20
Nodes (10): Canal WhatsApp (requerido por el Anexo 2; Telegram no cuenta como cumplimiento), F57 Control de acceso por roles (RBAC), Perfil Ingeniero de integración IA/API (plan de trabajo), 2.2.10 Bot de WhatsApp v0, 2.2.8 Seguridad inicial, 2.2.9 Prototipo de IA v0, 2.4.3 Integración del LICOR 7810, Principios FAIR y niveles de acceso (+2 more)

## Ambiguous Edges - Review These
- `Certificado SSL de colflux.com` → `Infraestructura: una máquina colflux-4gb + 2 PostgreSQL + bucket`  [AMBIGUOUS]
  Reuniones/2026-12-02 Revisión de la plataforma.md · relation: conceptually_related_to
- `TH081 Líder desarrollo AI` → `William Herrera`  [AMBIGUOUS]
  Documentos/resumen-integracion-william.html · relation: conceptually_related_to
- `William Herrera` → `TH019 Experto interface IA`  [AMBIGUOUS]
  Documentos/resumen-integracion-william.html · relation: conceptually_related_to

## Knowledge Gaps
- **102 isolated node(s):** `TH082 Especialista desarrollo AI (perfil del presupuesto)`, `Carpeta compartida SharePoint PUJ (Proyecto Colflux)`, `Plataforma colflux.com`, `Ajuste de contraste de colores de marca`, `Criterios MinTIC y WCAG 2.1 y 2.2` (+97 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 213 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **7 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Motor de IA (ia-functions)` connect `Cuestionario técnico (2026-12-07)` to `Objetivo 2.md`, `Hallazgos de seguridad y calidad.md`, `Exploración y diagnóstico del motor de IA (Anexo 1)`, `Carga de datos y backend`, `Documento de lineamientos éticos y técnicos para el uso de IA en COLFLUX`, `Arquitectura y repositorios`, `Base armonizada de flujos del OE1`, `Exploración del proyecto COLFLUX (Anexo 2, v0.1)`, `README.md`, `Lo que falta.md`, `Canal WhatsApp (requerido por el Anexo 2; Telegram no cuenta como cumplimiento)`?**
  _High betweenness centrality (0.344) - this node is a cross-community bridge._
- **Are the 7 inferred relationships involving `Reunión semanal OB2 (2026-12-01)` (e.g. with `Alejo` and `Camilo Chica`) actually correct?**
  _`Reunión semanal OB2 (2026-12-01)` has 7 INFERRED edges - model-reasoned connections that need verification._
- **What connects `TH082 Especialista desarrollo AI (perfil del presupuesto)`, `Carpeta compartida SharePoint PUJ (Proyecto Colflux)`, `Plataforma colflux.com` to the rest of the system?**
  _102 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Cuestionario técnico (2026-12-07)` be split into smaller, more focused modules?**
  _Cohesion score 0.05282842449742871 - nodes in this community are weakly interconnected._
- **Why does `ia-functions (motor de IA)` connect `Exploración y diagnóstico del motor de IA (Anexo 1)` to `Cuestionario técnico (2026-12-07)`?**
  _High betweenness centrality (0.286) - this node is a cross-community bridge._

### Low-confidence Hints
_AMBIGUOUS edges — the extractor was unsure. Verify before acting on these._

- **What is the exact relationship between `Certificado SSL de colflux.com` and `Infraestructura: una máquina colflux-4gb + 2 PostgreSQL + bucket`?**
  _Edge tagged AMBIGUOUS (relation: conceptually_related_to) - confidence is low._
- **What is the exact relationship between `TH081 Líder desarrollo AI` and `William Herrera`?**
  _Edge tagged AMBIGUOUS (relation: conceptually_related_to) - confidence is low._