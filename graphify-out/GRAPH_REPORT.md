# Graph Report - Equipo IA  (2026-12-07)

## Corpus Check
- 52 files · ~52,841 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 3 file(s) not represented in the graph (top: (none) 3)

## Summary
- 487 nodes · 891 edges · 25 communities (23 shown, 2 thin omitted)
- Extraction: 85% EXTRACTED · 15% INFERRED · 0% AMBIGUOUS · INFERRED: 133 edges (avg confidence: 0.86)
- Token cost: 866,901 input · 0 output

## Graph Freshness
- Built from commit: `ceaa1193`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Catálogo de funcionalidades y roadmap
- Reuniones y equipo
- Hallazgos de seguridad y calidad.md
- Diagnóstico del motor y propuestas
- Carga de datos y backend
- Reunión semanal y diseño
- Proyecto, aliados y dirección
- Dudas COLFLUX (7 de diciembre de 2026)
- Objetivo 2.md
- Monitoreo comunitario y bot
- ETL y mapeo de columnas
- Vault y documentos
- Exploración del proyecto y perfiles
- Inventario nacional de GEI
- Arquitectura y repositorios
- Factores de emisión
- Emisiones y ubicaciones sensibles
- OE2, actividades y acceso
- Cuestionario del lunes
- Datos históricos del laboratorio (Ecopetrol, IDEAM, SWAMP, Amazonas, Chemonics)
- Flujo de agentes
- Búsqueda y evaluación
- Apoyo administrativo
- Anexo 3 presupuesto (talento humano)
- Deficiencia en generación, gestión y transferencia del conocimiento de carbono

## God Nodes (most connected - your core abstractions)
1. `Reunión semanal OB2 (2026-12-01)` - 32 edges
2. `Revisión de la plataforma (2026-12-02)` - 27 edges
3. `Carga de datos y plantillas` - 26 edges
4. `Motor de IA (ia-functions)` - 24 edges
5. `Asistente IA y bot de mensajería` - 22 edges
6. `Preparación reunión técnica (2026-12-02)` - 21 edges
7. `Arquitectura y repositorios` - 20 edges
8. `Cuestionario técnico (2026-12-07)` - 20 edges
9. `Catálogo de funcionalidades y roadmap` - 19 edges
10. `Daniel Ubaque` - 17 edges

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

## Communities (25 total, 2 thin omitted)

### Community 0 - "Catálogo de funcionalidades y roadmap"
Cohesion: 0.08
Nodes (34): Cruce de fotos con mediciones (IDEAM, SWAMP), Monitoreo participativo con el Objetivo 3, Opciones para WhatsApp (Cloud API, BSP, sin código, no oficiales), Vocabulario local de los territorios, Canal WhatsApp (requerido por el Anexo 2; Telegram no cuenta como cumplimiento), Insights IA (deshabilitado), PrototipoCOLFLUX, F54 Chatbot de WhatsApp territorial (+26 more)

### Community 1 - "Reuniones y equipo"
Cohesion: 0.06
Nodes (51): Frentes del equipo del Objetivo 2, Inducción del frente de IA por cuestionario, Tarea: armar el cuestionario de dudas, Tarea: reportar en privado los hallazgos de seguridad, Andrea Chaparro, Daniel Ubaque, Jenny Díaz, Martín Otálora (+43 more)

### Community 2 - "Hallazgos de seguridad y calidad.md"
Cohesion: 0.06
Nodes (45): Flujo para reportar un dato, Ausencia de pruebas automáticas, Configuración insegura por defecto (DEBUG, SECRET_KEY, CORS), Hallazgo 1: reglas de autollenado escriben sin autenticación, Hallazgo 2: instituciones editables sin autenticación, Hallazgo 3: usuarios y responsables públicos sin login, Hallazgo 4: historial del chat no protegido, Hallazgo 5: posible SSRF y lectura de archivos en el ETL (+37 more)

### Community 3 - "Diagnóstico del motor y propuestas"
Cohesion: 0.09
Nodes (30): AgentOrchestrator (agente conversacional único), Anexo 2 Documento técnico COLFLUX v7, Arquitectura hexagonal (domain, adapters, container.py), Bot de Telegram @COLFLUXBOT, Base COLFLUX-IA (PostgreSQL 18 + pgvector), Lo que se mantiene igual (variables, endpoints, herramientas, tablas), Diagnóstico del motor de IA (faltantes y riesgos), Exploración y diagnóstico del motor de IA (Anexo 1) (+22 more)

### Community 4 - "Carga de datos y backend"
Cohesion: 0.08
Nodes (30): Validación de fotos en dos pasos, GET /api/auth/me/, Backend Django (app unica), Endpoints ia-carga (subir, confirmar), Modelo de datos Django, Permisos: DataPortalModelViewSet abierto por defecto, Falta campo de origen por medicion, Estandar BADM de AmeriFlux (+22 more)

### Community 5 - "Reunión semanal y diseño"
Cohesion: 0.09
Nodes (29): Ajuste de contraste de colores de marca, Criterios MinTIC y WCAG 2.1 y 2.2, Guía de accesibilidad para quien publica contenido, Referente Mapa Pueblos (Alianza por los Bosques), Sistema de diseño v0.0.1, Problemas de UX y accesibilidad del frontend, Wiki del equipo (colflux/context, MkDocs Material), Wiki para el usuario final (colflux/wiki) (+21 more)

### Community 6 - "Proyecto, aliados y dirección"
Cohesion: 0.08
Nodes (27): Proyecto COLFLUX (Sistema Integrado de Observación y Cuantificación de Carbono), Gobernanza: comités directivo, técnico y científico, Meta TRL 6, 9 ventanas (sitios piloto) en 8 departamentos, Validación previa con las comunidades, Actividad 2.1 Base de datos, César Melo, Juan Carlos Benavides (+19 more)

### Community 7 - "Dudas COLFLUX (7 de diciembre de 2026)"
Cohesion: 0.20
Nodes (10): 1. Servidor de pruebas de William, 2. Telegram y WhatsApp (preguntó William), 3. Seguridad, 4. Acceso a IA generativa y modelos, 5. Roles e inicio de sesión (preguntó Juan), 6. Retención de las conversaciones (preguntó Juan), 7. Reportes y plantillas (preguntó Juan), 8. Flujo de evaluación (Juan) (+2 more)

### Community 8 - "Objetivo 2.md"
Cohesion: 0.07
Nodes (45): Asistente IA y bot de mensajería, colflux-backend-ia, Backend y frontend (codigo), F58 Protección de datos personales (Habeas Data), Descarga de datos procesados, Puntos de medición agrupados por metodología, Documento de lineamientos éticos y técnicos para el uso de IA en COLFLUX, Formato 01 consentimiento de mayores (+37 more)

### Community 9 - "Monitoreo comunitario y bot"
Cohesion: 0.12
Nodes (18): PostgreSQL con PostGIS y pgvector, Bot de Telegram (ejercicio de percepción ambiental), Diccionario de lenguaje local, colflux.com prototipo v1.0, Un solo agente con herramientas, Arquitectura hexagonal, Máquina única AWS Lightsail (saturada), Bot de Telegram (+10 more)

### Community 10 - "ETL y mapeo de columnas"
Cohesion: 0.13
Nodes (17): mcp-backend (servidor MCP hacia backend Django), P6 Integrar el mapeo de columnas con IA (feature/test-vivi), Código compuesto metadatos-datos, Carbono orgánico del suelo (COS), Torre Eddy Covariance, ETL como cuello de botella del proyecto, Recorrido del dato del campo a la plataforma, Información secundaria (revisión sistemática, matriz de 239 filas) (+9 more)

### Community 11 - "Vault y documentos"
Cohesion: 0.17
Nodes (11): Convenciones del vault del frente de IA, Estructura del vault (carpetas y notas), Graphify (grafo de conocimiento de las notas), Exploración del motor de IA (entrada del índice), Exploración del proyecto (exploracion-proyecto.html), Documentos (índice de HTML del frente de IA), Resumen para la integración con William, P8 Pruebas y seguridad en cada pull request (+3 more)

### Community 12 - "Exploración del proyecto y perfiles"
Cohesion: 0.23
Nodes (12): Anexo 2 documento técnico v7, Base armonizada de flujos del OE1, Exploración del proyecto COLFLUX (Anexo 2, v0.1), Documento de funcionalidades (58 en 12 módulos; F08, F54-F56), Juan Baez, Preguntas candidatas (rol, datos, parques, proyecto), TH082 Especialista desarrollo AI (Ingeniero de Integración IA/API), William Herrera (+4 more)

### Community 13 - "Inventario nacional de GEI"
Cohesion: 0.29
Nodes (7): Principio: el código hace lo que el modelo hace mal (posproceso), Datos de actividad, IDEAM (gobernanza de datos e inventario de GEI), Inventario nacional de GEI, NDC (compromiso ante el Acuerdo de París), Teledetección (Sentinel-1, ALOS PALSAR, GEE), Trazabilidad y citar la fuente

### Community 14 - "Arquitectura y repositorios"
Cohesion: 0.08
Nodes (32): Base colflux-DB (PostgreSQL 16 + PostGIS), Base COLFLUX-IA (PostgreSQL 18 + pgvector), Desarrollo local con docker compose, Despliegue con GitHub Actions por SSH, Flujo de trabajo con Git (feature/fix por PR), Rutas de nginx, Arquitectura y repositorios, Produccion en AWS Lightsail (+24 more)

### Community 15 - "Factores de emisión"
Cohesion: 0.29
Nodes (7): Biomasa (alometría, DAP), Cámaras de flujo, Factores de emisión, Materia orgánica muerta (MOM), Unidades mezcladas en las fuentes, Base armonizada de flujos del OE1, Unidades mezcladas

### Community 16 - "Emisiones y ubicaciones sensibles"
Cohesion: 0.40
Nodes (5): Dudas abiertas del motor de IA (12), P11 Retención y exposición de datos, Avales de Parques Nacionales (Chingaza, Amacayacu, Cocuy), Ubicaciones sensibles (Parques, resguardos, bonos, privacidad), Ubicaciones sensibles

### Community 17 - "OE2, actividades y acceso"
Cohesion: 0.21
Nodes (12): Actividad 2.1 Base de datos, Actividad 2.2 Prototipo (app IA generativa, bot WhatsApp), Actividad 2.3 Plataforma interactiva, Actividad 2.4 Instrumentos (ceptómetro, interfaz LI-7810), Líneas de trabajo de IA (APIs, RAG, embeddings, tool calling, historial, métricas, ética), Mercados de carbono (fuera del alcance), Monitoreo comunitario, Niveles de acceso diferenciados (+4 more)

### Community 18 - "Cuestionario del lunes"
Cohesion: 0.24
Nodes (10): Cuestionario del lunes 7 de diciembre (27 preguntas), Dani (motor de IA e infraestructura), Frentes para repartir entre Juan y William, Hallazgos de seguridad y privacidad, Historial (6 turnos, 30 min, sin retención), Milena (coordinación y decisiones), Mediciones dictadas en pendiente_etl, Reunión de integración del 4 de diciembre de 2026 (+2 more)

### Community 19 - "Datos históricos del laboratorio (Ecopetrol, IDEAM, SWAMP, Amazonas, Chemonics)"
Cohesion: 0.40
Nodes (5): Datos históricos del laboratorio (Ecopetrol, IDEAM, SWAMP, Amazonas, Chemonics), Datos personales en archivos fuente, Lineamientos éticos como prerrequisito, Datos personales en archivos fuente, Lineamientos éticos

### Community 20 - "Flujo de agentes"
Cohesion: 0.50
Nodes (4): Agentes de datos, documentos, campo y carga, Auditor fuera de línea, Filtro de tema, Flujo propuesto: orquestador con agentes por intención

### Community 23 - "Anexo 3 presupuesto (talento humano)"
Cohesion: 0.40
Nodes (5): Anexo 3 presupuesto (talento humano), TH019 Experto interface IA, TH081 Líder desarrollo AI, TH083 Desarrolladores de software, TH081 Líder desarrollo AI

### Community 24 - "Deficiencia en generación, gestión y transferencia del conocimiento de carbono"
Cohesion: 0.67
Nodes (3): OE1 · Generar (investigación y campo), OE3 · Transferir (apropiación social, OTEC), Deficiencia en generación, gestión y transferencia del conocimiento de carbono

## Ambiguous Edges - Review These
- `Certificado SSL de colflux.com` → `Infraestructura: una máquina colflux-4gb + 2 PostgreSQL + bucket`  [AMBIGUOUS]
  Reuniones/2026-12-02 Revisión de la plataforma.md · relation: conceptually_related_to
- `TH081 Líder desarrollo AI` → `William Herrera`  [AMBIGUOUS]
  Documentos/resumen-integracion-william.html · relation: conceptually_related_to
- `William Herrera` → `TH019 Experto interface IA`  [AMBIGUOUS]
  Documentos/resumen-integracion-william.html · relation: conceptually_related_to

## Knowledge Gaps
- **103 isolated node(s):** `Base colflux-DB (PostgreSQL 16 + PostGIS)`, `Desarrollo local con docker compose`, `Rutas de nginx`, `Cruce de fotos con mediciones (IDEAM, SWAMP)`, `colflux-backend-ia` (+98 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 116 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **2 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Motor de IA (ia-functions)` connect `Hallazgos de seguridad y calidad.md` to `Catálogo de funcionalidades y roadmap`, `Reuniones y equipo`, `Diagnóstico del motor y propuestas`, `Carga de datos y backend`, `Reunión semanal y diseño`, `Objetivo 2.md`, `Vault y documentos`, `Arquitectura y repositorios`?**
  _High betweenness centrality (0.401) - this node is a cross-community bridge._
- **Are the 7 inferred relationships involving `Reunión semanal OB2 (2026-12-01)` (e.g. with `Alejo` and `Camilo Chica`) actually correct?**
  _`Reunión semanal OB2 (2026-12-01)` has 7 INFERRED edges - model-reasoned connections that need verification._
- **What connects `Base colflux-DB (PostgreSQL 16 + PostGIS)`, `Desarrollo local con docker compose`, `Rutas de nginx` to the rest of the system?**
  _103 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Catálogo de funcionalidades y roadmap` be split into smaller, more focused modules?**
  _Cohesion score 0.0766488413547237 - nodes in this community are weakly interconnected._
- **Why does `ia-functions (motor de IA)` connect `Diagnóstico del motor y propuestas` to `ETL y mapeo de columnas`, `Hallazgos de seguridad y calidad.md`?**
  _High betweenness centrality (0.362) - this node is a cross-community bridge._

### Low-confidence Hints
_AMBIGUOUS edges — the extractor was unsure. Verify before acting on these._

- **What is the exact relationship between `Certificado SSL de colflux.com` and `Infraestructura: una máquina colflux-4gb + 2 PostgreSQL + bucket`?**
  _Edge tagged AMBIGUOUS (relation: conceptually_related_to) - confidence is low._
- **What is the exact relationship between `TH081 Líder desarrollo AI` and `William Herrera`?**
  _Edge tagged AMBIGUOUS (relation: conceptually_related_to) - confidence is low._