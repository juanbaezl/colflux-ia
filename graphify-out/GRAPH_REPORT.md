# Graph Report - Equipo IA  (2026-12-22)

## Corpus Check
- 63 files · ~78,943 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 3 file(s) not represented in the graph (top: (none) 3)

## Summary
- 559 nodes · 998 edges · 32 communities (27 shown, 5 thin omitted)
- Extraction: 86% EXTRACTED · 13% INFERRED · 0% AMBIGUOUS · INFERRED: 133 edges (avg confidence: 0.86)
- Token cost: 866,901 input · 0 output

## Graph Freshness
- Built from commit: `3cb2e49b`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Parte 2. Preguntas nuevas
- Objetivo 2.md
- Preguntas abiertas.md
- Diagnóstico del motor y propuestas
- Carga de datos y backend
- Reunión semanal OB2 (2026-12-01)
- Hallazgos de seguridad y calidad.md
- Dudas COLFLUX (7 de diciembre de 2026)
- Retos, geoportal y ciencia
- Monitoreo comunitario y bot
- ETL y mapeo de columnas
- Vault y documentos
- Reunión semanal del equipo — 15 de diciembre de 2026
- Monitoreo comunitario
- Preguntas abiertas.md
- Auditoría de las preguntas del bot (línea base A0)
- Emisiones y ubicaciones sensibles
- OE2, actividades y acceso
- Cuestionario del lunes 7 de diciembre (27 preguntas)
- Factores de emisión
- Exploración del proyecto COLFLUX (Anexo 2, v0.1)
- Búsqueda y evaluación
- Apoyo administrativo
- Anexo 2 - Documento técnico.md
- Plantilla de carga (Metadato, Dato, Diccionario)
- Sprint Scrum de mayo de 2026
- Batería de pruebas del asistente
- Batería de pruebas del asistente
- Cocreación con aliados.md
- Catálogo de funcionalidades y roadmap
- Lo que falta.md
- Reunión semanal del equipo — 9 de diciembre de 2026

## God Nodes (most connected - your core abstractions)
1. `Reunión semanal OB2 (2026-12-01)` - 32 edges
2. `Motor de IA (ia-functions)` - 29 edges
3. `Revisión de la plataforma (2026-12-02)` - 27 edges
4. `Carga de datos y plantillas` - 27 edges
5. `Asistente IA y bot de mensajería` - 25 edges
6. `Preparación reunión técnica (2026-12-02)` - 21 edges
7. `Cuestionario técnico (2026-12-07)` - 20 edges
8. `Arquitectura y repositorios` - 20 edges
9. `Daniel Ubaque` - 20 edges
10. `Catálogo de funcionalidades y roadmap` - 19 edges

## Surprising Connections (you probably didn't know these)
- `Exigencia de Nariño de acceso solo con login` --semantically_similar_to--> `Login o datos abiertos`  [INFERRED] [semantically similar]
  Proyecto/Cocreación con aliados.md → Objetivo 2/Retos técnicos.md
- `Riesgos técnicos de la plataforma` --semantically_similar_to--> `Tarea: evaluación automática con banco de preguntas y modelo juez`  [INFERRED] [semantically similar]
  Proyecto/Anexo 2 - Documento técnico.md → Pendientes.md
- `Búsqueda híbrida e índice vectorial` --semantically_similar_to--> `Búsqueda híbrida (pgvector + texto en español de PostgreSQL)`  [INFERRED] [semantically similar]
  Reuniones/2026-12-02 Preparación reunión técnica.md → Objetivo 2/Motor de IA (ia-functions).md
- `Tarea: derivar el historial del chat del token verificado` --semantically_similar_to--> `Derivar el usuario del token verificado`  [INFERRED] [semantically similar]
  Pendientes.md → Objetivo 2/Hallazgos de seguridad y calidad.md
- `Plataforma de TRL 2 a TRL 6` --semantically_similar_to--> `Meta de madurez TRL 2 a TRL 6`  [INFERRED] [semantically similar]
  Reuniones/2026-12-02 Preparación reunión técnica.md → Proyecto/Anexo 2 - Documento técnico.md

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

## Communities (32 total, 5 thin omitted)

### Community 0 - "Parte 2. Preguntas nuevas"
Cohesion: 0.12
Nodes (17): Banco de evaluación del asistente, Campos de cada pregunta, Descarga en Excel (X), En el límite (L): válidas que parecen fuera de tema, Fuera de tema (F), Grupos de observación de Telegram (G), Lenguaje de la comunidad (V), Manipulación (I) (+9 more)

### Community 1 - "Objetivo 2.md"
Cohesion: 0.06
Nodes (66): Asistente IA y bot de mensajería, Arquitectura hexagonal (domain/adapters/bootstrap), Motor de IA (ia-functions), Actividades 2.2 y 2.3 Prototipo y despliegue, Frentes del equipo del Objetivo 2, Inducción del frente de IA por cuestionario, Meta ampliada: toda la información de carbono de Colombia, Reunión semanal del Objetivo 2 (+58 more)

### Community 2 - "Preguntas abiertas.md"
Cohesion: 0.06
Nodes (45): Cruce de fotos con mediciones (IDEAM, SWAMP), Flujo para reportar un dato, Monitoreo participativo con el Objetivo 3, Opciones para WhatsApp (Cloud API, BSP, sin código, no oficiales), Vocabulario local de los territorios, Insights IA (deshabilitado), PrototipoCOLFLUX, F54 Chatbot de WhatsApp territorial (+37 more)

### Community 3 - "Diagnóstico del motor y propuestas"
Cohesion: 0.07
Nodes (39): AgentOrchestrator (agente conversacional único), Anexo 2 Documento técnico COLFLUX v7, Arquitectura hexagonal (domain, adapters, container.py), Bot de Telegram @COLFLUXBOT, Principio: el código hace lo que el modelo hace mal (posproceso), Base COLFLUX-IA (PostgreSQL 18 + pgvector), Lo que se mantiene igual (variables, endpoints, herramientas, tablas), Diagnóstico del motor de IA (faltantes y riesgos) (+31 more)

### Community 4 - "Carga de datos y backend"
Cohesion: 0.06
Nodes (40): Formulario web Reportar (demo), Validación de fotos en dos pasos, GET /api/auth/me/, Backend Django (app unica), colflux-backend-ia, Frontend React + TypeScript + Vite, Endpoints ia-carga (subir, confirmar), Modelo de datos Django (+32 more)

### Community 5 - "Reunión semanal OB2 (2026-12-01)"
Cohesion: 0.21
Nodes (17): Alex González, Directorio, Alejo, Camilo Chica, Edna, Gerald, Jonas, Juliana (+9 more)

### Community 6 - "Hallazgos de seguridad y calidad.md"
Cohesion: 0.22
Nodes (10): Configuración insegura por defecto (DEBUG, SECRET_KEY, CORS), Hallazgo 1: reglas de autollenado escriben sin autenticación, Hallazgo 2: instituciones editables sin autenticación, Hallazgo 3: usuarios y responsables públicos sin login, Hallazgo 4: historial del chat no protegido, Hallazgo 5: posible SSRF y lectura de archivos en el ETL, Hallazgo 6: VITE_API_URL http:/ia (descartado), Posible bug de mapeos sin hoja en ia-carga (+2 more)

### Community 7 - "Dudas COLFLUX (7 de diciembre de 2026)"
Cohesion: 0.20
Nodes (10): 1. Servidor de pruebas de William, 2. Telegram y WhatsApp (preguntó William), 3. Seguridad, 4. Acceso a IA generativa y modelos, 5. Roles e inicio de sesión (preguntó Juan), 6. Retención de las conversaciones (preguntó Juan), 7. Reportes y plantillas (preguntó Juan), 8. Flujo de evaluación (Juan) (+2 more)

### Community 8 - "Retos, geoportal y ciencia"
Cohesion: 0.15
Nodes (18): Descarga de datos procesados, Puntos de medición agrupados por metodología, Conjuntos RENARE fácil y difícil, F58 Habeas Data (Ley 1581 de 2012), Foto anclada al punto con consentimiento explícito, Login o datos abiertos, Plausibilidad con la última ubicación registrada, Reto 1: estandarización y ETL de datos semiestructurados (+10 more)

### Community 9 - "Monitoreo comunitario y bot"
Cohesion: 0.18
Nodes (11): Un solo agente con herramientas, Arquitectura hexagonal, Máquina única AWS Lightsail (saturada), Control de costo: 3 herramientas más parecidas por llamada, Lo ya decidido (WhatsApp, modelo local o API, créditos AWS, ETL), Herramientas por MCP hacia el backend, Repositorio ia-functions (motor de IA), Cerebras principal y Groq de respaldo (gpt-oss-120b); Gemini para imágenes (+3 more)

### Community 10 - "ETL y mapeo de columnas"
Cohesion: 0.28
Nodes (9): Actividad 2.1 Base de datos, ETL como cuello de botella del proyecto, Mapeo de columnas asistido por IA, Normalizar antes de mapear, RENARE y conjuntos de prueba fácil/difícil (EcoRegistry), ETL como cuello de botella, Rama feature/test-vivi (mapeo de columnas con IA), Mapeo de columnas con IA (+1 more)

### Community 11 - "Vault y documentos"
Cohesion: 0.10
Nodes (23): Convenciones del vault del frente de IA, Estructura del vault (carpetas y notas), Graphify (grafo de conocimiento de las notas), Exploración del motor de IA (entrada del índice), Exploración del proyecto (exploracion-proyecto.html), Documentos (índice de HTML del frente de IA), Resumen para la integración con William, P8 Pruebas y seguridad en cada pull request (+15 more)

### Community 12 - "Reunión semanal del equipo — 15 de diciembre de 2026"
Cohesion: 0.20
Nodes (10): 1. Consentimientos: lo que salió de la reunión del 14 de diciembre, 2. Validación de la carga (Viviana), 3. Valores y límites por atributo (Martín), 4. DTI, ETL y plantillas (Andrea), 5. Flujos y ejercicio de Telegram (Jenny), 6. Frente de IA (William y Juan), 7. Diseño (Paola), 8. Próximas reuniones (+2 more)

### Community 13 - "Monitoreo comunitario"
Cohesion: 0.22
Nodes (9): PostgreSQL con PostGIS y pgvector, Bot de Telegram (ejercicio de percepción ambiental), Diccionario de lenguaje local, Lineamientos éticos como prerrequisito, Monitoreo comunitario, colflux.com prototipo v1.0, Bot de Telegram, Diccionario de campo (lenguaje local a variables) (+1 more)

### Community 14 - "Preguntas abiertas.md"
Cohesion: 0.07
Nodes (36): Base colflux-DB (PostgreSQL 16 + PostGIS), Base COLFLUX-IA (PostgreSQL 18 + pgvector), Desarrollo local con docker compose, Despliegue con GitHub Actions por SSH, Flujo de trabajo con Git (feature/fix por PR), Rutas de nginx, Arquitectura y repositorios, Produccion en AWS Lightsail (+28 more)

### Community 15 - "Auditoría de las preguntas del bot (línea base A0)"
Cohesion: 0.25
Nodes (8): Auditoría de las preguntas del bot (línea base A0), Comentarios, pregunta por pregunta, Gravedad alta (20), Gravedad baja (32), Gravedad media (19), Lo que más se repite, Para decidir entre Juan y William, Por dónde empezar

### Community 16 - "Emisiones y ubicaciones sensibles"
Cohesion: 0.40
Nodes (5): Dudas abiertas del motor de IA (12), P11 Retención y exposición de datos, Avales de Parques Nacionales (Chingaza, Amacayacu, Cocuy), Ubicaciones sensibles (Parques, resguardos, bonos, privacidad), Ubicaciones sensibles

### Community 17 - "OE2, actividades y acceso"
Cohesion: 0.24
Nodes (10): Actividad 2.2 Prototipo (app IA generativa, bot WhatsApp), Actividad 2.3 Plataforma interactiva, Actividad 2.4 Instrumentos (ceptómetro, interfaz LI-7810), Líneas de trabajo de IA (APIs, RAG, embeddings, tool calling, historial, métricas, ética), Mercados de carbono (fuera del alcance), Niveles de acceso diferenciados, OE2 · Gestionar (plataforma), ST001 Servicio de IA en la nube y mantenimiento (+2 more)

### Community 18 - "Cuestionario del lunes 7 de diciembre (27 preguntas)"
Cohesion: 0.25
Nodes (9): Cuestionario del lunes 7 de diciembre (27 preguntas), Dani (motor de IA e infraestructura), Frentes para repartir entre Juan y William, Hallazgos de seguridad y privacidad, Historial (6 turnos, 30 min, sin retención), Lineamientos éticos, Milena (coordinación y decisiones), Mediciones dictadas en pendiente_etl (+1 more)

### Community 19 - "Factores de emisión"
Cohesion: 0.14
Nodes (15): Base armonizada de flujos del OE1, Biomasa (alometría, DAP), Cámaras de flujo, Datos históricos del laboratorio (Ecopetrol, IDEAM, SWAMP, Amazonas, Chemonics), Datos personales en archivos fuente, Factores de emisión, Materia orgánica muerta (MOM), OE1 · Generar (investigación y campo) (+7 more)

### Community 20 - "Exploración del proyecto COLFLUX (Anexo 2, v0.1)"
Cohesion: 0.09
Nodes (29): Anexo 2 documento técnico v7, Anexo 3 presupuesto (talento humano), Proyecto COLFLUX (Sistema Integrado de Observación y Cuantificación de Carbono), Exploración del proyecto COLFLUX (Anexo 2, v0.1), Documento de funcionalidades (58 en 12 módulos; F08, F54-F56), Gobernanza: comités directivo, técnico y científico, Juan Baez, TH019 Experto interface IA (+21 more)

### Community 23 - "Anexo 2 - Documento técnico.md"
Cohesion: 0.05
Nodes (41): Canal WhatsApp (requerido por el Anexo 2; Telegram no cuenta como cumplimiento), F57 Control de acceso por roles (RBAC), Ajuste de contraste de colores de marca, Criterios MinTIC y WCAG 2.1 y 2.2, Guía de accesibilidad para quien publica contenido, Referente Mapa Pueblos (Alianza por los Bosques), Sistema de diseño v0.0.1, Ausencia de pruebas automáticas (+33 more)

### Community 24 - "Plantilla de carga (Metadato, Dato, Diccionario)"
Cohesion: 0.29
Nodes (7): Código compuesto metadatos-datos, Carbono orgánico del suelo (COS), Torre Eddy Covariance, Recorrido del dato del campo a la plataforma, Información secundaria (revisión sistemática, matriz de 239 filas), Plantilla de carga (Metadato, Dato, Diccionario), Series de tiempo de torres sin plantilla

### Community 25 - "Sprint Scrum de mayo de 2026"
Cohesion: 0.33
Nodes (5): Entregas del contrato (vigencia 1-dic-2026 a 31-mar-2027), Mapa de responsabilidades, Pregunta abierta, Responsabilidades (R1 a R6), Rol

### Community 26 - "Batería de pruebas del asistente"
Cohesion: 0.33
Nodes (5): Coordinación y contrato, Flujo A · Arquitectura, Flujo B · Evaluación, Flujo E · Canal y producto, Tareas de William (líder – IA)

### Community 27 - "Batería de pruebas del asistente"
Cohesion: 0.33
Nodes (6): Batería de pruebas del asistente, Cómo se usa, La batería, Lo que falta para la comparación de arquitecturas, Parámetros de producción, Qué trae

### Community 31 - "Reunión semanal del equipo — 9 de diciembre de 2026"
Cohesion: 0.40
Nodes (5): Asistencia, Decisiones, Lo que presentó el frente de IA, Próximas reuniones, Reunión semanal del equipo — 9 de diciembre de 2026

## Ambiguous Edges - Review These
- `TH081 Líder desarrollo AI` → `William Herrera`  [AMBIGUOUS]
  Documentos/resumen-integracion-william.html · relation: conceptually_related_to
- `TH019 Experto interface IA` → `William Herrera`  [AMBIGUOUS]
  Documentos/resumen-integracion-william.html · relation: conceptually_related_to
- `Certificado SSL de colflux.com` → `Infraestructura: una máquina colflux-4gb + 2 PostgreSQL + bucket`  [AMBIGUOUS]
  Reuniones/2026-12-02 Revisión de la plataforma.md · relation: conceptually_related_to

## Knowledge Gaps
- **102 isolated node(s):** `colflux-backend-ia`, `Actividades 2.2 y 2.3 Prototipo y despliegue`, `Meta ampliada: toda la información de carbono de Colombia`, `TH082 Especialista desarrollo AI (perfil del presupuesto)`, `Carpeta compartida SharePoint PUJ (Proyecto Colflux)` (+97 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 169 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **5 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Motor de IA (ia-functions)` connect `Objetivo 2.md` to `Preguntas abiertas.md`, `Diagnóstico del motor y propuestas`, `Carga de datos y backend`, `Hallazgos de seguridad y calidad.md`, `Vault y documentos`, `Preguntas abiertas.md`, `Anexo 2 - Documento técnico.md`?**
  _High betweenness centrality (0.387) - this node is a cross-community bridge._
- **Are the 7 inferred relationships involving `Reunión semanal OB2 (2026-12-01)` (e.g. with `Alejo` and `Camilo Chica`) actually correct?**
  _`Reunión semanal OB2 (2026-12-01)` has 7 INFERRED edges - model-reasoned connections that need verification._
- **What connects `colflux-backend-ia`, `Actividades 2.2 y 2.3 Prototipo y despliegue`, `Meta ampliada: toda la información de carbono de Colombia` to the rest of the system?**
  _102 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Parte 2. Preguntas nuevas` be split into smaller, more focused modules?**
  _Cohesion score 0.11764705882352941 - nodes in this community are weakly interconnected._
- **Why does `ia-functions (motor de IA)` connect `Diagnóstico del motor y propuestas` to `Objetivo 2.md`?**
  _High betweenness centrality (0.325) - this node is a cross-community bridge._

### Low-confidence Hints
_AMBIGUOUS edges — the extractor was unsure. Verify before acting on these._

- **What is the exact relationship between `TH081 Líder desarrollo AI` and `William Herrera`?**
  _Edge tagged AMBIGUOUS (relation: conceptually_related_to) - confidence is low._
- **What is the exact relationship between `TH019 Experto interface IA` and `William Herrera`?**
  _Edge tagged AMBIGUOUS (relation: conceptually_related_to) - confidence is low._