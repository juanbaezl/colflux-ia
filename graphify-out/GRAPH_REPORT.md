# Graph Report - Equipo IA  (2026-12-04)

## Corpus Check
- Corpus is ~49,276 words - fits in a single context window. You may not need a graph.

## Summary
- 476 nodes · 867 edges · 23 communities (21 shown, 2 thin omitted)
- Extraction: 84% EXTRACTED · 15% INFERRED · 0% AMBIGUOUS · INFERRED: 133 edges (avg confidence: 0.86)
- Token cost: 413,778 input · 0 output

## Community Hubs (Navigation)
- Objetivo 2 y plataforma
- Reuniones y equipo
- Motor de IA, ética y preguntas
- Diagnóstico del motor y propuestas
- Carga de datos y backend
- Reunión semanal y diseño
- Proyecto, aliados y dirección
- Seguridad y hallazgos
- Retos, geoportal y ciencia
- Monitoreo comunitario y bot
- ETL y mapeo de columnas
- Vault y documentos
- Exploración del proyecto y perfiles
- RAG y orquestador
- Infraestructura y proveedores
- Bases de flujos y datos históricos
- Emisiones y ubicaciones sensibles
- OE2, actividades y acceso
- Cuestionario del lunes
- Frentes y lineamientos éticos
- Flujo de agentes
- Búsqueda y evaluación
- Apoyo administrativo

## God Nodes (most connected - your core abstractions)
1. `Reunión semanal OB2 (2026-12-01)` - 32 edges
2. `Revisión de la plataforma (2026-12-02)` - 26 edges
3. `Carga de datos y plantillas` - 25 edges
4. `Motor de IA (ia-functions)` - 23 edges
5. `Asistente IA y bot de mensajería` - 21 edges
6. `Preparación reunión técnica (2026-12-02)` - 21 edges
7. `Arquitectura y repositorios` - 20 edges
8. `Cuestionario técnico (2026-12-07)` - 19 edges
9. `Catálogo de funcionalidades y roadmap` - 18 edges
10. `Reunión de inicio (2026-12-01)` - 17 edges

## Surprising Connections (you probably didn't know these)
- `Exigencia de Nariño de acceso solo con login` --semantically_similar_to--> `Login o datos abiertos`  [INFERRED] [semantically similar]
  Proyecto/Cocreación con aliados.md → Objetivo 2/Retos técnicos.md
- `Búsqueda híbrida e índice vectorial` --semantically_similar_to--> `Búsqueda híbrida (pgvector + texto en español de PostgreSQL)`  [INFERRED] [semantically similar]
  Reuniones/2026-12-02 Preparación reunión técnica.md → Objetivo 2/Motor de IA (ia-functions).md
- `Riesgos técnicos de la plataforma` --semantically_similar_to--> `Tarea: evaluación automática con banco de preguntas y modelo juez`  [INFERRED] [semantically similar]
  Proyecto/Anexo 2 - Documento técnico.md → Pendientes.md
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

## Communities (23 total, 2 thin omitted)

### Community 0 - "Objetivo 2 y plataforma"
Cohesion: 0.06
Nodes (52): Base colflux-DB (PostgreSQL 16 + PostGIS), Desarrollo local con docker compose, Despliegue con GitHub Actions por SSH, Flujo de trabajo con Git (feature/fix por PR), Rutas de nginx, Arquitectura y repositorios, Propuesta: pruebas y Bandit en cada PR, Cruce de fotos con mediciones (IDEAM, SWAMP) (+44 more)

### Community 1 - "Reuniones y equipo"
Cohesion: 0.07
Nodes (49): Inducción del frente de IA por cuestionario, Tarea: armar el cuestionario de dudas, Daniel Ubaque, Martín Otálora, Diccionario de términos de campo (Diccionario.xlsx), Milena González, William Herrera, Reunión de inicio (2026-12-01) (+41 more)

### Community 2 - "Motor de IA, ética y preguntas"
Cohesion: 0.07
Nodes (39): Flujo para reportar un dato, Opciones para WhatsApp (Cloud API, BSP, sin código, no oficiales), F58 Protección de datos personales (Habeas Data), F63 Extracción de observaciones cualitativas, Hallazgo 7: archivos subidos y ubicación expuestos, Documento de lineamientos éticos y técnicos para el uso de IA en COLFLUX, Formato 01 consentimiento de mayores, Formato 02 autorización de menores (+31 more)

### Community 3 - "Diagnóstico del motor y propuestas"
Cohesion: 0.07
Nodes (37): AgentOrchestrator (agente conversacional único), Anexo 2 Documento técnico COLFLUX v7, Arquitectura hexagonal (domain, adapters, container.py), Bot de Telegram @COLFLUXBOT, Principio: el código hace lo que el modelo hace mal (posproceso), Base COLFLUX-IA (PostgreSQL 18 + pgvector), Lo que se mantiene igual (variables, endpoints, herramientas, tablas), Diagnóstico del motor de IA (faltantes y riesgos) (+29 more)

### Community 4 - "Carga de datos y backend"
Cohesion: 0.08
Nodes (32): Validación de fotos en dos pasos, GET /api/auth/me/, Backend Django (app unica), Endpoints ia-carga (subir, confirmar), Modelo de datos Django, Permisos: DataPortalModelViewSet abierto por defecto, Falta campo de origen por medicion, Estandar BADM de AmeriFlux (+24 more)

### Community 5 - "Reunión semanal y diseño"
Cohesion: 0.10
Nodes (30): Ajuste de contraste de colores de marca, Criterios MinTIC y WCAG 2.1 y 2.2, Guía de accesibilidad para quien publica contenido, Referente Mapa Pueblos (Alianza por los Bosques), Sistema de diseño v0.0.1, Problemas de UX y accesibilidad del frontend, Frentes del equipo del Objetivo 2, Alex González (+22 more)

### Community 6 - "Proyecto, aliados y dirección"
Cohesion: 0.09
Nodes (25): Proyecto COLFLUX (Sistema Integrado de Observación y Cuantificación de Carbono), Gobernanza: comités directivo, técnico y científico, Meta TRL 6, 9 ventanas (sitios piloto) en 8 departamentos, César Melo, Juan Carlos Benavides, Liana Padilla, Marian Cabrera (+17 more)

### Community 7 - "Seguridad y hallazgos"
Cohesion: 0.10
Nodes (21): Ausencia de pruebas automáticas, Configuración insegura por defecto (DEBUG, SECRET_KEY, CORS), Hallazgo 1: reglas de autollenado escriben sin autenticación, Hallazgo 2: instituciones editables sin autenticación, Hallazgo 3: usuarios y responsables públicos sin login, Hallazgo 4: historial del chat no protegido, Hallazgo 5: posible SSRF y lectura de archivos en el ETL, Hallazgo 6: VITE_API_URL http:/ia (descartado) (+13 more)

### Community 8 - "Retos, geoportal y ciencia"
Cohesion: 0.16
Nodes (17): Descarga de datos procesados, Puntos de medición agrupados por metodología, Conjuntos RENARE fácil y difícil, F58 Habeas Data (Ley 1581 de 2012), Foto anclada al punto con consentimiento explícito, Login o datos abiertos, Plausibilidad con la última ubicación registrada, Reto 1: estandarización y ETL de datos semiestructurados (+9 more)

### Community 9 - "Monitoreo comunitario y bot"
Cohesion: 0.11
Nodes (19): PostgreSQL con PostGIS y pgvector, Bot de Telegram (ejercicio de percepción ambiental), Diccionario de lenguaje local, Monitoreo comunitario, colflux.com prototipo v1.0, Un solo agente con herramientas, Arquitectura hexagonal, Máquina única AWS Lightsail (saturada) (+11 more)

### Community 10 - "ETL y mapeo de columnas"
Cohesion: 0.12
Nodes (18): mcp-backend (servidor MCP hacia backend Django), P6 Integrar el mapeo de columnas con IA (feature/test-vivi), Actividad 2.1 Base de datos, Código compuesto metadatos-datos, Carbono orgánico del suelo (COS), Torre Eddy Covariance, ETL como cuello de botella del proyecto, Recorrido del dato del campo a la plataforma (+10 more)

### Community 11 - "Vault y documentos"
Cohesion: 0.17
Nodes (11): Convenciones del vault del frente de IA, Estructura del vault (carpetas y notas), Graphify (grafo de conocimiento de las notas), Exploración del motor de IA (entrada del índice), Exploración del proyecto (exploracion-proyecto.html), Documentos (índice de HTML del frente de IA), Resumen para la integración con William, P8 Pruebas y seguridad en cada pull request (+3 more)

### Community 12 - "Exploración del proyecto y perfiles"
Cohesion: 0.18
Nodes (15): Anexo 2 documento técnico v7, Anexo 3 presupuesto (talento humano), Exploración del proyecto COLFLUX (Anexo 2, v0.1), Documento de funcionalidades (58 en 12 módulos; F08, F54-F56), Juan Baez, TH081 Líder desarrollo AI, TH082 Especialista desarrollo AI (Ingeniero de Integración IA/API), TH083 Desarrolladores de software (+7 more)

### Community 13 - "RAG y orquestador"
Cohesion: 0.14
Nodes (15): Base COLFLUX-IA (PostgreSQL 18 + pgvector), Repositorio context (wiki MkDocs), agent_orchestrator, Barreras de tema solo en el prompt, Búsqueda híbrida (pgvector + texto en español de PostgreSQL), Hallazgo: historial del chat sin protección, Encaje con las líneas de trabajo de IA, Embeddings multilingual-e5-base (+7 more)

### Community 14 - "Infraestructura y proveedores"
Cohesion: 0.23
Nodes (13): Produccion en AWS Lightsail, Decision: APIs externas o modelo propio, Amazon Bedrock, Maquina colflux-4gb, Comparacion de nubes (AWS, GCP, Azure), Recomendaciones de seguridad de la DTI Javeriana, Modelos abiertos locales (Qwen3 8B y otros), Infraestructura y proveedores de IA (+5 more)

### Community 15 - "Bases de flujos y datos históricos"
Cohesion: 0.20
Nodes (11): Base armonizada de flujos del OE1, Cámaras de flujo, Datos históricos del laboratorio (Ecopetrol, IDEAM, SWAMP, Amazonas, Chemonics), Datos personales en archivos fuente, OE1 · Generar (investigación y campo), OE3 · Transferir (apropiación social, OTEC), Preguntas candidatas (rol, datos, parques, proyecto), Deficiencia en generación, gestión y transferencia del conocimiento de carbono (+3 more)

### Community 16 - "Emisiones y ubicaciones sensibles"
Cohesion: 0.22
Nodes (9): Dudas abiertas del motor de IA (12), P11 Retención y exposición de datos, Biomasa (alometría, DAP), Factores de emisión, Mercados de carbono (fuera del alcance), Materia orgánica muerta (MOM), Avales de Parques Nacionales (Chingaza, Amacayacu, Cocuy), Ubicaciones sensibles (Parques, resguardos, bonos, privacidad) (+1 more)

### Community 17 - "OE2, actividades y acceso"
Cohesion: 0.28
Nodes (9): Actividad 2.2 Prototipo (app IA generativa, bot WhatsApp), Actividad 2.3 Plataforma interactiva, Actividad 2.4 Instrumentos (ceptómetro, interfaz LI-7810), Líneas de trabajo de IA (APIs, RAG, embeddings, tool calling, historial, métricas, ética), Niveles de acceso diferenciados, OE2 · Gestionar (plataforma), ST001 Servicio de IA en la nube y mantenimiento, Cuatro niveles de acceso (ciudadano, investigador, reportador, administrador) (+1 more)

### Community 18 - "Cuestionario del lunes"
Cohesion: 0.33
Nodes (7): Cuestionario del lunes 7 de diciembre (27 preguntas), Dani (motor de IA e infraestructura), Hallazgos de seguridad y privacidad, Historial (6 turnos, 30 min, sin retención), Milena (coordinación y decisiones), Mediciones dictadas en pendiente_etl, Viviana (backend y ETL)

### Community 19 - "Frentes y lineamientos éticos"
Cohesion: 0.33
Nodes (6): Lineamientos éticos como prerrequisito, TH019 Experto interface IA, Datos personales en archivos fuente, Frentes para repartir entre Juan y William, Lineamientos éticos, TH019 Experto interface IA

### Community 20 - "Flujo de agentes"
Cohesion: 0.50
Nodes (4): Agentes de datos, documentos, campo y carga, Auditor fuera de línea, Filtro de tema, Flujo propuesto: orquestador con agentes por intención

## Ambiguous Edges - Review These
- `William Herrera` → `TH019 Experto interface IA`  [AMBIGUOUS]
  Documentos/resumen-integracion-william.html · relation: conceptually_related_to
- `William Herrera` → `TH081 Líder desarrollo AI`  [AMBIGUOUS]
  Documentos/resumen-integracion-william.html · relation: conceptually_related_to
- `Certificado SSL de colflux.com` → `Infraestructura: una máquina colflux-4gb + 2 PostgreSQL + bucket`  [AMBIGUOUS]
  Reuniones/2026-12-02 Revisión de la plataforma.md · relation: conceptually_related_to

## Knowledge Gaps
- **103 isolated node(s):** `Juan Baez (Ingeniero de Integración IA/API)`, `Patrón «confirmo» (el modelo nunca escribe sin confirmación)`, `Flujo de subida de archivos desde el chat`, `Lo que se mantiene igual (variables, endpoints, herramientas, tablas)`, `William Herrera` (+98 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 107 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **2 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Motor de IA (ia-functions)` connect `Motor de IA, ética y preguntas` to `Objetivo 2 y plataforma`, `Reuniones y equipo`, `Diagnóstico del motor y propuestas`, `Carga de datos y backend`, `Seguridad y hallazgos`, `Vault y documentos`, `RAG y orquestador`?**
  _High betweenness centrality (0.394) - this node is a cross-community bridge._
- **Are the 7 inferred relationships involving `Reunión semanal OB2 (2026-12-01)` (e.g. with `Alejo` and `Camilo Chica`) actually correct?**
  _`Reunión semanal OB2 (2026-12-01)` has 7 INFERRED edges - model-reasoned connections that need verification._
- **What connects `Juan Baez (Ingeniero de Integración IA/API)`, `Patrón «confirmo» (el modelo nunca escribe sin confirmación)`, `Flujo de subida de archivos desde el chat` to the rest of the system?**
  _103 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Objetivo 2 y plataforma` be split into smaller, more focused modules?**
  _Cohesion score 0.05961426066627703 - nodes in this community are weakly interconnected._
- **Why does `ia-functions (motor de IA)` connect `Diagnóstico del motor y propuestas` to `ETL y mapeo de columnas`, `Motor de IA, ética y preguntas`?**
  _High betweenness centrality (0.359) - this node is a cross-community bridge._

### Low-confidence Hints
_AMBIGUOUS edges — the extractor was unsure. Verify before acting on these._

- **What is the exact relationship between `William Herrera` and `TH019 Experto interface IA`?**
  _Edge tagged AMBIGUOUS (relation: conceptually_related_to) - confidence is low._
- **What is the exact relationship between `William Herrera` and `TH081 Líder desarrollo AI`?**
  _Edge tagged AMBIGUOUS (relation: conceptually_related_to) - confidence is low._