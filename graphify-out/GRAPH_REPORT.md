# Graph Report - colflux-ia  (2026-12-29)

## Corpus Check
- 71 files · ~105,921 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 3 file(s) not represented in the graph (top: (none) 3)

## Summary
- 617 nodes · 1080 edges · 43 communities (37 shown, 6 thin omitted)
- Extraction: 87% EXTRACTED · 12% INFERRED · 0% AMBIGUOUS · INFERRED: 133 edges (avg confidence: 0.86)
- Token cost: 866,901 input · 0 output

## Graph Freshness
- Built from commit: `77b4acb1`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Diseño y accesibilidad.md
- Revisión de la plataforma (2026-12-02)
- Anexo 2 - Documento técnico.md
- Exploración y diagnóstico del motor de IA (Anexo 1)
- Carga de datos y backend
- Reunión semanal del equipo — 9 de diciembre de 2026
- Aliados.md
- Dudas COLFLUX (7 de diciembre de 2026)
- Catálogo de funcionalidades y roadmap
- Monitoreo comunitario y bot
- ETL y mapeo de columnas
- Vault y documentos
- Proyecto COLFLUX (Sistema Integrado de Observación y Cuantificación de Carbono)
- Retos técnicos.md
- Arquitectura y repositorios
- Frentes para repartir entre Juan y William
- Factores de emisión
- OE2, actividades y acceso
- Exploración del proyecto COLFLUX (Anexo 2, v0.1)
- Backend y frontend (codigo)
- Anexo 2 - Documento técnico.md
- Búsqueda y evaluación
- Apoyo administrativo
- Inventario nacional de GEI
- Plantilla de carga (Metadato, Dato, Diccionario)
- Monitoreo participativo con el Objetivo 3
- Batería de pruebas del asistente
- Asistente IA y bot de mensajería
- Opciones para WhatsApp (Cloud API, BSP, sin código, no oficiales)
- Diseño del artículo — 23 de diciembre de 2026
- Insumos para lineamientos éticos.md
- Perfil Ingeniero de integración IA/API (plan de trabajo)
- Línea base de evaluación (borrador v0.1)
- Hoja de ruta del frente de IA (borrador)
- Línea base A0
- Banco y decisiones de producto
- Costo de la evaluación
- Juez de la evaluación
- Factores de emisión
- Objetivo 2.md
- Urgentes.md
- Lo que falta.md
- William líder – IA/README.md

## God Nodes (most connected - your core abstractions)
1. `Reunión semanal OB2 (2026-12-01)` - 32 edges
2. `Motor de IA (ia-functions)` - 30 edges
3. `Carga de datos y plantillas` - 28 edges
4. `Revisión de la plataforma (2026-12-02)` - 27 edges
5. `Asistente IA y bot de mensajería` - 26 edges
6. `Daniel Ubaque` - 22 edges
7. `Preparación reunión técnica (2026-12-02)` - 21 edges
8. `Cuestionario técnico (2026-12-07)` - 20 edges
9. `Arquitectura y repositorios` - 20 edges
10. `Catálogo de funcionalidades y roadmap` - 20 edges

## Surprising Connections (you probably didn't know these)
- `Exigencia de Nariño de acceso solo con login` --semantically_similar_to--> `Login o datos abiertos`  [INFERRED] [semantically similar]
  Proyecto/Cocreación con aliados.md → Objetivo 2/Retos técnicos.md
- `Búsqueda híbrida e índice vectorial` --semantically_similar_to--> `Búsqueda híbrida (pgvector + texto en español de PostgreSQL)`  [INFERRED] [semantically similar]
  Reuniones/2026-12-02 Preparación reunión técnica.md → Objetivo 2/Motor de IA (ia-functions).md
- `Tarea: derivar el historial del chat del token verificado` --semantically_similar_to--> `Derivar el usuario del token verificado`  [INFERRED] [semantically similar]
  Pendientes.md → Objetivo 2/Hallazgos de seguridad y calidad.md
- `Plataforma de TRL 2 a TRL 6` --semantically_similar_to--> `Meta de madurez TRL 2 a TRL 6`  [INFERRED] [semantically similar]
  Reuniones/2026-12-02 Preparación reunión técnica.md → Proyecto/Anexo 2 - Documento técnico.md
- `Riesgos técnicos de la plataforma` --semantically_similar_to--> `Tarea: evaluación automática con banco de preguntas y modelo juez`  [INFERRED] [semantically similar]
  Proyecto/Anexo 2 - Documento técnico.md → Pendientes.md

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

## Communities (43 total, 6 thin omitted)

### Community 0 - "Diseño y accesibilidad.md"
Cohesion: 0.15
Nodes (10): Ajuste de contraste de colores de marca, Criterios MinTIC y WCAG 2.1 y 2.2, Guía de accesibilidad para quien publica contenido, Referente Mapa Pueblos (Alianza por los Bosques), Sistema de diseño v0.0.1, Problemas de UX y accesibilidad del frontend, Comité directivo, Exigencia de Nariño de acceso solo con login (+2 more)

### Community 1 - "Revisión de la plataforma (2026-12-02)"
Cohesion: 0.05
Nodes (81): Arquitectura hexagonal (domain/adapters/bootstrap), Motor de IA (ia-functions), Frentes del equipo del Objetivo 2, Inducción del frente de IA por cuestionario, Tarea: armar el cuestionario de dudas, Tarea: búsqueda híbrida pgvector + texto en español, Tarea: diagrama de flujo del orquestador, Tarea: reportar en privado los hallazgos de seguridad (+73 more)

### Community 2 - "Anexo 2 - Documento técnico.md"
Cohesion: 0.05
Nodes (48): Produccion en AWS Lightsail, F58 Protección de datos personales (Habeas Data), Ausencia de pruebas automáticas, Configuración insegura por defecto (DEBUG, SECRET_KEY, CORS), Hallazgo 1: reglas de autollenado escriben sin autenticación, Hallazgo 2: instituciones editables sin autenticación, Hallazgo 3: usuarios y responsables públicos sin login, Hallazgo 4: historial del chat no protegido (+40 more)

### Community 3 - "Exploración y diagnóstico del motor de IA (Anexo 1)"
Cohesion: 0.07
Nodes (39): AgentOrchestrator (agente conversacional único), Anexo 2 Documento técnico COLFLUX v7, Arquitectura hexagonal (domain, adapters, container.py), Bot de Telegram @COLFLUXBOT, Principio: el código hace lo que el modelo hace mal (posproceso), Base COLFLUX-IA (PostgreSQL 18 + pgvector), Lo que se mantiene igual (variables, endpoints, herramientas, tablas), Diagnóstico del motor de IA (faltantes y riesgos) (+31 more)

### Community 4 - "Carga de datos y backend"
Cohesion: 0.09
Nodes (27): Validación de fotos en dos pasos, GET /api/auth/me/, Backend Django (app unica), Endpoints ia-carga (subir, confirmar), Modelo de datos Django, Permisos: DataPortalModelViewSet abierto por defecto, Falta campo de origen por medicion, Estandar BADM de AmeriFlux (+19 more)

### Community 5 - "Reunión semanal del equipo — 9 de diciembre de 2026"
Cohesion: 0.40
Nodes (5): Asistencia, Decisiones, Lo que presentó el frente de IA, Próximas reuniones, Reunión semanal del equipo — 9 de diciembre de 2026

### Community 6 - "Aliados.md"
Cohesion: 0.10
Nodes (23): Convenciones del vault del frente de IA, Estructura del vault (carpetas y notas), Graphify (grafo de conocimiento de las notas), Exploración del motor de IA (entrada del índice), Exploración del proyecto (exploracion-proyecto.html), Documentos (índice de HTML del frente de IA), Resumen para la integración con William, P8 Pruebas y seguridad en cada pull request (+15 more)

### Community 7 - "Dudas COLFLUX (7 de diciembre de 2026)"
Cohesion: 0.20
Nodes (10): 1. Servidor de pruebas de William, 2. Telegram y WhatsApp (preguntó William), 3. Seguridad, 4. Acceso a IA generativa y modelos, 5. Roles e inicio de sesión (preguntó Juan), 6. Retención de las conversaciones (preguntó Juan), 7. Reportes y plantillas (preguntó Juan), 8. Flujo de evaluación (Juan) (+2 more)

### Community 8 - "Catálogo de funcionalidades y roadmap"
Cohesion: 0.17
Nodes (16): Canal WhatsApp (requerido por el Anexo 2; Telegram no cuenta como cumplimiento), Insights IA (deshabilitado), F54 Chatbot de WhatsApp territorial, F57 Control de acceso por roles (RBAC), F59-F61 Diccionario de campo inverso y motor de inferencia, Apagado de Insights IA, Catálogo de funcionalidades y roadmap, Roadmap a 3, 6 y 12 meses (+8 more)

### Community 9 - "Monitoreo comunitario y bot"
Cohesion: 0.12
Nodes (18): PostgreSQL con PostGIS y pgvector, Bot de Telegram (ejercicio de percepción ambiental), Diccionario de lenguaje local, colflux.com prototipo v1.0, Un solo agente con herramientas, Arquitectura hexagonal, Máquina única AWS Lightsail (saturada), Bot de Telegram (+10 more)

### Community 10 - "ETL y mapeo de columnas"
Cohesion: 0.09
Nodes (23): Avance de las corridas, Banco de evaluación del asistente, Cambios del 28 de diciembre de 2026, Campos de cada pregunta, Desacuerdos de la última corrida, Descarga en Excel (X), En el límite (L): válidas que parecen fuera de tema, Ensayo sin gasto antes de cada corrida (+15 more)

### Community 11 - "Vault y documentos"
Cohesion: 0.32
Nodes (8): ETL como cuello de botella del proyecto, Mapeo de columnas asistido por IA, Normalizar antes de mapear, RENARE y conjuntos de prueba fácil/difícil (EcoRegistry), ETL como cuello de botella, Rama feature/test-vivi (mapeo de columnas con IA), Mapeo de columnas con IA, Conjuntos fácil y difícil de RENARE

### Community 12 - "Proyecto COLFLUX (Sistema Integrado de Observación y Cuantificación de Carbono)"
Cohesion: 0.29
Nodes (8): Proyecto COLFLUX (Sistema Integrado de Observación y Cuantificación de Carbono), Gobernanza: comités directivo, técnico y científico, Meta TRL 6, 9 ventanas (sitios piloto) en 8 departamentos, César Melo, Liana Padilla, Marian Cabrera, Yeraldin Roa

### Community 13 - "Retos técnicos.md"
Cohesion: 0.29
Nodes (11): Conjuntos RENARE fácil y difícil, F58 Habeas Data (Ley 1581 de 2012), Foto anclada al punto con consentimiento explícito, Login o datos abiertos, Plausibilidad con la última ubicación registrada, Reto 1: estandarización y ETL de datos semiestructurados, Reto 3: geolocalización, privacidad y marco legal, Trazabilidad por marca de tiempo (EXIF) (+3 more)

### Community 14 - "Arquitectura y repositorios"
Cohesion: 0.08
Nodes (28): Base colflux-DB (PostgreSQL 16 + PostGIS), Base COLFLUX-IA (PostgreSQL 18 + pgvector), Desarrollo local con docker compose, Despliegue con GitHub Actions por SSH, Flujo de trabajo con Git (feature/fix por PR), Rutas de nginx, Arquitectura y repositorios, Propuesta: pruebas y Bandit en cada PR (+20 more)

### Community 15 - "Frentes para repartir entre Juan y William"
Cohesion: 0.40
Nodes (5): Datos personales en archivos fuente, Datos personales en archivos fuente, Frentes para repartir entre Juan y William, Lineamientos éticos, Viviana (backend y ETL)

### Community 16 - "Factores de emisión"
Cohesion: 0.25
Nodes (8): Dudas abiertas del motor de IA (12), P11 Retención y exposición de datos, Avales de Parques Nacionales (Chingaza, Amacayacu, Cocuy), Ubicaciones sensibles (Parques, resguardos, bonos, privacidad), Dani (motor de IA e infraestructura), Hallazgos de seguridad y privacidad, Historial (6 turnos, 30 min, sin retención), Ubicaciones sensibles

### Community 17 - "OE2, actividades y acceso"
Cohesion: 0.19
Nodes (13): Actividad 2.1 Base de datos, Actividad 2.2 Prototipo (app IA generativa, bot WhatsApp), Actividad 2.3 Plataforma interactiva, Actividad 2.4 Instrumentos (ceptómetro, interfaz LI-7810), Lineamientos éticos como prerrequisito, Líneas de trabajo de IA (APIs, RAG, embeddings, tool calling, historial, métricas, ética), Mercados de carbono (fuera del alcance), Monitoreo comunitario (+5 more)

### Community 18 - "Exploración del proyecto COLFLUX (Anexo 2, v0.1)"
Cohesion: 0.12
Nodes (21): Anexo 2 documento técnico v7, Anexo 3 presupuesto (talento humano), Exploración del proyecto COLFLUX (Anexo 2, v0.1), Documento de funcionalidades (58 en 12 módulos; F08, F54-F56), Juan Baez, TH019 Experto interface IA, TH081 Líder desarrollo AI, TH082 Especialista desarrollo AI (Ingeniero de Integración IA/API) (+13 more)

### Community 19 - "Backend y frontend (codigo)"
Cohesion: 0.18
Nodes (12): Cruce de fotos con mediciones (IDEAM, SWAMP), Formulario web Reportar (demo), Monitoreo participativo con el Objetivo 3, Vocabulario local de los territorios, ChatWidget, colflux-backend-ia, Frontend React + TypeScript + Vite, Backend y frontend (codigo) (+4 more)

### Community 20 - "Anexo 2 - Documento técnico.md"
Cohesion: 0.16
Nodes (13): Documento de lineamientos éticos y técnicos para el uso de IA en COLFLUX, Formato 01 consentimiento de mayores, Formato 02 autorización de menores, Formato 05 obras audiovisuales, Tratamiento de datos personales (Ley 1581 de 2012 y Decreto 1377 de 2013), Uso de proveedores de IA externos, Validación previa con las comunidades, Plan de trabajo del Objetivo 2 (+5 more)

### Community 23 - "Inventario nacional de GEI"
Cohesion: 0.20
Nodes (10): 1. Consentimientos: lo que salió de la reunión del 14 de diciembre, 2. Validación de la carga (Viviana), 3. Valores y límites por atributo (Martín), 4. DTI, ETL y plantillas (Andrea), 5. Flujos y ejercicio de Telegram (Jenny), 6. Frente de IA (William y Juan), 7. Diseño (Paola), 8. Próximas reuniones (+2 more)

### Community 24 - "Plantilla de carga (Metadato, Dato, Diccionario)"
Cohesion: 0.29
Nodes (7): Código compuesto metadatos-datos, Carbono orgánico del suelo (COS), Torre Eddy Covariance, Recorrido del dato del campo a la plataforma, Información secundaria (revisión sistemática, matriz de 239 filas), Plantilla de carga (Metadato, Dato, Diccionario), Series de tiempo de torres sin plantilla

### Community 25 - "Monitoreo participativo con el Objetivo 3"
Cohesion: 0.20
Nodes (11): Opciones para WhatsApp (Cloud API, BSP, sin código, no oficiales), F63 Extracción de observaciones cualitativas, Transparencia: sugerencia de IA frente a dato medido, Bot de Telegram @COLFLUXBOT y grupos de observación, Bug: el glosario solo ayuda en los primeros 30 s, Glosario de campo para Whisper (glosario_campo.txt), Propuesta de hotwords y glosario por sitio para Whisper, Transcripción con faster-whisper (+3 more)

### Community 26 - "Batería de pruebas del asistente"
Cohesion: 0.33
Nodes (6): Batería de pruebas del asistente, Cómo se usa, La batería, Lo que falta para la comparación de arquitecturas, Parámetros de producción, Qué trae

### Community 27 - "Asistente IA y bot de mensajería"
Cohesion: 0.21
Nodes (11): Flujo para reportar un dato, Asistente IA y bot de mensajería, Descarga de datos procesados, Puntos de medición agrupados por metodología, Lineamiento de ubicación por escalas, Reto 2: ingesta multiformato y validación, Requisitos del asistente con IA generativa, Ecosistemas no forestales (páramos, turberas, humedales) (+3 more)

### Community 28 - "Opciones para WhatsApp (Cloud API, BSP, sin código, no oficiales)"
Cohesion: 0.17
Nodes (12): 1. Nuevo formato de acta (Milena), 2. Congreso de Pasto y artículo científico, 3. Consentimiento, bucket y DTI (Andrea), 4. Validación de la carga (Viviana), 5. Seguridad, roles y ETL (Dani), 6. Telegram, Ecopetrol y carga de RENARE (Jenny y Martín), 7. Diseño de la página (Paola), 8. Frente de IA (Juan y William) (+4 more)

### Community 29 - "Diseño del artículo — 23 de diciembre de 2026"
Cohesion: 0.40
Nodes (5): 1. Qué se quiere responder, 2. Revistas Q1, 3. Reparto de la búsqueda de literatura, Acuerdos, Diseño del artículo — 23 de diciembre de 2026

### Community 31 - "Insumos para lineamientos éticos.md"
Cohesion: 0.25
Nodes (8): Auditoría de las preguntas del bot (línea base A0), Comentarios, pregunta por pregunta, Gravedad alta (20), Gravedad baja (32), Gravedad media (19), Lo que más se repite, Para decidir entre Juan y William, Por dónde empezar

### Community 32 - "Perfil Ingeniero de integración IA/API (plan de trabajo)"
Cohesion: 0.25
Nodes (7): Arquitectura de IA (borrador v0.1), Decisiones propuestas, Diagrama, Mensaje normalizado (contrato), Pendiente para v0.2, Principio, Riesgos

### Community 33 - "Línea base de evaluación (borrador v0.1)"
Cohesion: 0.25
Nodes (7): 1. Banco de preguntas, 2. Métricas, 3. Juez automático, 4. Control, 5. Frecuencia y salida, 6. Qué necesitamos del equipo, Línea base de evaluación (borrador v0.1)

### Community 34 - "Hoja de ruta del frente de IA (borrador)"
Cohesion: 0.29
Nodes (6): Cronograma por tramos de contrato (propuesta previa), Fases (según la propuesta previa, 4 fases en 24 meses), Hoja de ruta del frente de IA (borrador), Pendiente de confirmar, Primeras semanas, Responsabilidades (R1 a R6, según la diapositiva del proyecto)

### Community 35 - "Línea base A0"
Cohesion: 0.33
Nodes (5): Entregas del contrato (vigencia 1-dic-2026 a 31-mar-2027), Mapa de responsabilidades, Pregunta abierta, Responsabilidades (R1 a R6), Rol

### Community 36 - "Banco y decisiones de producto"
Cohesion: 0.33
Nodes (5): Coordinación y contrato, Flujo A · Arquitectura, Flujo B · Evaluación, Flujo E · Canal y producto, Tareas de William (líder – IA)

### Community 37 - "Costo de la evaluación"
Cohesion: 0.33
Nodes (5): Decisiones, Preguntas abiertas, Preguntas respondidas, Próximos pasos, Tema de la reunión

### Community 39 - "Factores de emisión"
Cohesion: 0.13
Nodes (16): Base armonizada de flujos del OE1, Biomasa (alometría, DAP), Cámaras de flujo, Datos históricos del laboratorio (Ecopetrol, IDEAM, SWAMP, Amazonas, Chemonics), Factores de emisión, Materia orgánica muerta (MOM), OE1 · Generar (investigación y campo), OE3 · Transferir (apropiación social, OTEC) (+8 more)

### Community 40 - "Objetivo 2.md"
Cohesion: 0.22
Nodes (7): F55 Ingesta multiformato, Actividades 2.2 y 2.3 Prototipo y despliegue, Meta ampliada: toda la información de carbono de Colombia, Requisito de ingesta multiformato, Reunión semanal del Objetivo 2, Objetivo 2 · William líder – IA, Qué contiene

## Ambiguous Edges - Review These
- `Certificado SSL de colflux.com` → `Infraestructura: una máquina colflux-4gb + 2 PostgreSQL + bucket`  [AMBIGUOUS]
  Reuniones/2026-12-02 Revisión de la plataforma.md · relation: conceptually_related_to
- `William Herrera` → `TH019 Experto interface IA`  [AMBIGUOUS]
  Documentos/resumen-integracion-william.html · relation: conceptually_related_to
- `William Herrera` → `TH081 Líder desarrollo AI`  [AMBIGUOUS]
  Documentos/resumen-integracion-william.html · relation: conceptually_related_to

## Knowledge Gaps
- **102 isolated node(s):** `Compra de servicios de nube antes de fin de año`, `Sistema de diseño v0.0.1`, `Datos SWAMP cargados sin metadatos`, `Descarga de datos procesados`, `Puntos de medición agrupados por metodología` (+97 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 218 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **6 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Motor de IA (ia-functions)` connect `Revisión de la plataforma (2026-12-02)` to `Anexo 2 - Documento técnico.md`, `Exploración y diagnóstico del motor de IA (Anexo 1)`, `Carga de datos y backend`, `Aliados.md`, `Catálogo de funcionalidades y roadmap`, `Objetivo 2.md`, `Arquitectura y repositorios`, `Backend y frontend (codigo)`, `Anexo 2 - Documento técnico.md`, `Asistente IA y bot de mensajería`?**
  _High betweenness centrality (0.340) - this node is a cross-community bridge._
- **Are the 7 inferred relationships involving `Reunión semanal OB2 (2026-12-01)` (e.g. with `Alejo` and `Camilo Chica`) actually correct?**
  _`Reunión semanal OB2 (2026-12-01)` has 7 INFERRED edges - model-reasoned connections that need verification._
- **What connects `Compra de servicios de nube antes de fin de año`, `Sistema de diseño v0.0.1`, `Datos SWAMP cargados sin metadatos` to the rest of the system?**
  _102 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Revisión de la plataforma (2026-12-02)` be split into smaller, more focused modules?**
  _Cohesion score 0.05241228070175439 - nodes in this community are weakly interconnected._
- **Why does `ia-functions (motor de IA)` connect `Exploración y diagnóstico del motor de IA (Anexo 1)` to `Revisión de la plataforma (2026-12-02)`?**
  _High betweenness centrality (0.285) - this node is a cross-community bridge._

### Low-confidence Hints
_AMBIGUOUS edges — the extractor was unsure. Verify before acting on these._

- **What is the exact relationship between `Certificado SSL de colflux.com` and `Infraestructura: una máquina colflux-4gb + 2 PostgreSQL + bucket`?**
  _Edge tagged AMBIGUOUS (relation: conceptually_related_to) - confidence is low._
- **What is the exact relationship between `William Herrera` and `TH019 Experto interface IA`?**
  _Edge tagged AMBIGUOUS (relation: conceptually_related_to) - confidence is low._