# Graph Report - colflux-ia  (2026-12-29)

## Corpus Check
- 70 files · ~104,839 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 3 file(s) not represented in the graph (top: (none) 3)

## Summary
- 611 nodes · 1064 edges · 44 communities (37 shown, 7 thin omitted)
- Extraction: 87% EXTRACTED · 12% INFERRED · 0% AMBIGUOUS · INFERRED: 133 edges (avg confidence: 0.86)
- Token cost: 866,901 input · 0 output

## Graph Freshness
- Built from commit: `610f7e15`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Reunión semanal OB2 (2026-12-01)
- Revisión de la plataforma (2026-12-02)
- Anexo 2 - Documento técnico.md
- Exploración y diagnóstico del motor de IA (Anexo 1)
- Carga de datos y backend
- Reunión semanal del equipo — 9 de diciembre de 2026
- Aliados.md
- Dudas COLFLUX (7 de diciembre de 2026)
- Perfil Ingeniero de integración IA/API (plan de trabajo)
- Monitoreo comunitario y bot
- ETL y mapeo de columnas
- Vault y documentos
- Exploración del proyecto COLFLUX (Anexo 2, v0.1)
- Retos técnicos.md
- Arquitectura y repositorios
- Cuestionario del lunes 7 de diciembre (27 preguntas)
- Factores de emisión
- OE2, actividades y acceso
- Anexo 3 presupuesto (talento humano)
- Backend y frontend (codigo)
- Anexo 2 - Documento técnico.md
- Búsqueda y evaluación
- Apoyo administrativo
- Inventario nacional de GEI
- Preguntas abiertas.md
- Monitoreo participativo con el Objetivo 3
- Batería de pruebas del asistente
- Documento de lineamientos éticos y técnicos para el uso de IA en COLFLUX
- Opciones para WhatsApp (Cloud API, BSP, sin código, no oficiales)
- Catálogo de funcionalidades y roadmap
- Opciones para WhatsApp (Cloud API, BSP, sin código, no oficiales)
- Insumos para lineamientos éticos.md
- Perfil Ingeniero de integración IA/API (plan de trabajo)
- Línea base de evaluación (borrador v0.1)
- Hoja de ruta del frente de IA (borrador)
- Línea base A0
- Banco y decisiones de producto
- Costo de la evaluación
- Juez de la evaluación
- Factores de emisión
- Objetivo 2/README.md
- Urgentes.md
- Lo que falta.md
- William líder – IA/README.md

## God Nodes (most connected - your core abstractions)
1. `Reunión semanal OB2 (2026-12-01)` - 32 edges
2. `Motor de IA (ia-functions)` - 30 edges
3. `Carga de datos y plantillas` - 28 edges
4. `Revisión de la plataforma (2026-12-02)` - 27 edges
5. `Asistente IA y bot de mensajería` - 26 edges
6. `Daniel Ubaque` - 21 edges
7. `Preparación reunión técnica (2026-12-02)` - 21 edges
8. `Cuestionario técnico (2026-12-07)` - 20 edges
9. `Arquitectura y repositorios` - 20 edges
10. `Catálogo de funcionalidades y roadmap` - 20 edges

## Surprising Connections (you probably didn't know these)
- `Exigencia de Nariño de acceso solo con login` --semantically_similar_to--> `Login o datos abiertos`  [INFERRED] [semantically similar]
  Proyecto/Cocreación con aliados.md → Objetivo 2/Retos técnicos.md
- `Viviana Bautista` --references--> `Plantillas por metodología (flujos, biomasa, COS, MOM, torres)`  [INFERRED]
  Personas/Viviana Bautista.md → Reuniones/2026-12-01 Reunión semanal OB2.md
- `Fabio Rodríguez` --references--> `Tabla de accesibilidad MinTIC / WCAG 2.1-2.2`  [INFERRED]
  Personas/Fabio Rodríguez.md → Reuniones/2026-12-01 Reunión semanal OB2.md
- `Búsqueda híbrida e índice vectorial` --semantically_similar_to--> `Búsqueda híbrida (pgvector + texto en español de PostgreSQL)`  [INFERRED] [semantically similar]
  Reuniones/2026-12-02 Preparación reunión técnica.md → Objetivo 2/Motor de IA (ia-functions).md
- `Requisitos del asistente con IA generativa` --conceptually_related_to--> `Asistente IA y bot de mensajería`  [INFERRED]
  Proyecto/Anexo 2 - Documento técnico.md → Objetivo 2/Asistente IA y bot.md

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

## Communities (44 total, 7 thin omitted)

### Community 0 - "Reunión semanal OB2 (2026-12-01)"
Cohesion: 0.18
Nodes (19): Alex González, Directorio, Alejo, Camilo Chica, Edna, Gerald, Jonas, Juliana (+11 more)

### Community 1 - "Revisión de la plataforma (2026-12-02)"
Cohesion: 0.06
Nodes (67): Asistente IA y bot de mensajería, Descarga de datos procesados, Puntos de medición agrupados por metodología, Arquitectura hexagonal (domain/adapters/bootstrap), Motor de IA (ia-functions), Actividades 2.2 y 2.3 Prototipo y despliegue, Frentes del equipo del Objetivo 2, Inducción del frente de IA por cuestionario (+59 more)

### Community 2 - "Anexo 2 - Documento técnico.md"
Cohesion: 0.07
Nodes (32): Ajuste de contraste de colores de marca, Criterios MinTIC y WCAG 2.1 y 2.2, Guía de accesibilidad para quien publica contenido, Referente Mapa Pueblos (Alianza por los Bosques), Sistema de diseño v0.0.1, Ausencia de pruebas automáticas, Configuración insegura por defecto (DEBUG, SECRET_KEY, CORS), Hallazgo 1: reglas de autollenado escriben sin autenticación (+24 more)

### Community 3 - "Exploración y diagnóstico del motor de IA (Anexo 1)"
Cohesion: 0.06
Nodes (42): AgentOrchestrator (agente conversacional único), Anexo 2 Documento técnico COLFLUX v7, Arquitectura hexagonal (domain, adapters, container.py), Bot de Telegram @COLFLUXBOT, Principio: el código hace lo que el modelo hace mal (posproceso), Base COLFLUX-IA (PostgreSQL 18 + pgvector), Lo que se mantiene igual (variables, endpoints, herramientas, tablas), Diagnóstico del motor de IA (faltantes y riesgos) (+34 more)

### Community 4 - "Carga de datos y backend"
Cohesion: 0.07
Nodes (37): Validación de fotos en dos pasos, GET /api/auth/me/, Backend Django (app unica), Endpoints ia-carga (subir, confirmar), Modelo de datos Django, Permisos: DataPortalModelViewSet abierto por defecto, Falta campo de origen por medicion, Estandar BADM de AmeriFlux (+29 more)

### Community 5 - "Reunión semanal del equipo — 9 de diciembre de 2026"
Cohesion: 0.40
Nodes (5): Asistencia, Decisiones, Lo que presentó el frente de IA, Próximas reuniones, Reunión semanal del equipo — 9 de diciembre de 2026

### Community 6 - "Aliados.md"
Cohesion: 0.07
Nodes (32): Convenciones del vault del frente de IA, Estructura del vault (carpetas y notas), Graphify (grafo de conocimiento de las notas), Exploración del motor de IA (entrada del índice), Exploración del proyecto (exploracion-proyecto.html), Documentos (índice de HTML del frente de IA), Resumen para la integración con William, P8 Pruebas y seguridad en cada pull request (+24 more)

### Community 7 - "Dudas COLFLUX (7 de diciembre de 2026)"
Cohesion: 0.20
Nodes (10): 1. Servidor de pruebas de William, 2. Telegram y WhatsApp (preguntó William), 3. Seguridad, 4. Acceso a IA generativa y modelos, 5. Roles e inicio de sesión (preguntó Juan), 6. Retención de las conversaciones (preguntó Juan), 7. Reportes y plantillas (preguntó Juan), 8. Flujo de evaluación (Juan) (+2 more)

### Community 8 - "Perfil Ingeniero de integración IA/API (plan de trabajo)"
Cohesion: 0.33
Nodes (6): F57 Control de acceso por roles (RBAC), Perfil Ingeniero de integración IA/API (plan de trabajo), 2.2.8 Seguridad inicial, 2.2.9 Prototipo de IA v0, 2.4.3 Integración del LICOR 7810, Principios FAIR y niveles de acceso

### Community 9 - "Monitoreo comunitario y bot"
Cohesion: 0.12
Nodes (18): PostgreSQL con PostGIS y pgvector, Bot de Telegram (ejercicio de percepción ambiental), Diccionario de lenguaje local, colflux.com prototipo v1.0, Un solo agente con herramientas, Arquitectura hexagonal, Máquina única AWS Lightsail (saturada), Bot de Telegram (+10 more)

### Community 10 - "ETL y mapeo de columnas"
Cohesion: 0.09
Nodes (23): Avance de las corridas, Banco de evaluación del asistente, Cambios del 28 de diciembre de 2026, Campos de cada pregunta, Desacuerdos de la última corrida, Descarga en Excel (X), En el límite (L): válidas que parecen fuera de tema, Ensayo sin gasto antes de cada corrida (+15 more)

### Community 11 - "Vault y documentos"
Cohesion: 0.15
Nodes (15): Código compuesto metadatos-datos, Carbono orgánico del suelo (COS), Torre Eddy Covariance, ETL como cuello de botella del proyecto, Recorrido del dato del campo a la plataforma, Información secundaria (revisión sistemática, matriz de 239 filas), Mapeo de columnas asistido por IA, Normalizar antes de mapear (+7 more)

### Community 12 - "Exploración del proyecto COLFLUX (Anexo 2, v0.1)"
Cohesion: 0.17
Nodes (12): Anexo 2 documento técnico v7, Proyecto COLFLUX (Sistema Integrado de Observación y Cuantificación de Carbono), Exploración del proyecto COLFLUX (Anexo 2, v0.1), Documento de funcionalidades (58 en 12 módulos; F08, F54-F56), Meta TRL 6, 9 ventanas (sitios piloto) en 8 departamentos, William Herrera, Agentes de datos, documentos, campo y carga (+4 more)

### Community 13 - "Retos técnicos.md"
Cohesion: 0.19
Nodes (15): Conjuntos RENARE fácil y difícil, F58 Habeas Data (Ley 1581 de 2012), Foto anclada al punto con consentimiento explícito, Login o datos abiertos, Plausibilidad con la última ubicación registrada, Reto 1: estandarización y ETL de datos semiestructurados, Reto 3: geolocalización, privacidad y marco legal, Trazabilidad por marca de tiempo (EXIF) (+7 more)

### Community 14 - "Arquitectura y repositorios"
Cohesion: 0.08
Nodes (33): Base colflux-DB (PostgreSQL 16 + PostGIS), Base COLFLUX-IA (PostgreSQL 18 + pgvector), Desarrollo local con docker compose, Despliegue con GitHub Actions por SSH, Flujo de trabajo con Git (feature/fix por PR), Rutas de nginx, Arquitectura y repositorios, Produccion en AWS Lightsail (+25 more)

### Community 15 - "Cuestionario del lunes 7 de diciembre (27 preguntas)"
Cohesion: 0.24
Nodes (10): Cuestionario del lunes 7 de diciembre (27 preguntas), Dani (motor de IA e infraestructura), Resumen para integrar con William, Frentes para repartir entre Juan y William, Hallazgos de seguridad y privacidad, Historial (6 turnos, 30 min, sin retención), Milena (coordinación y decisiones), Mediciones dictadas en pendiente_etl (+2 more)

### Community 16 - "Factores de emisión"
Cohesion: 0.40
Nodes (5): Dudas abiertas del motor de IA (12), P11 Retención y exposición de datos, Avales de Parques Nacionales (Chingaza, Amacayacu, Cocuy), Ubicaciones sensibles (Parques, resguardos, bonos, privacidad), Ubicaciones sensibles

### Community 17 - "OE2, actividades y acceso"
Cohesion: 0.21
Nodes (12): Actividad 2.1 Base de datos, Actividad 2.2 Prototipo (app IA generativa, bot WhatsApp), Actividad 2.3 Plataforma interactiva, Actividad 2.4 Instrumentos (ceptómetro, interfaz LI-7810), Líneas de trabajo de IA (APIs, RAG, embeddings, tool calling, historial, métricas, ética), Mercados de carbono (fuera del alcance), Monitoreo comunitario, Niveles de acceso diferenciados (+4 more)

### Community 18 - "Anexo 3 presupuesto (talento humano)"
Cohesion: 0.22
Nodes (10): Anexo 3 presupuesto (talento humano), Juan Baez, TH019 Experto interface IA, TH081 Líder desarrollo AI, TH082 Especialista desarrollo AI (Ingeniero de Integración IA/API), TH083 Desarrolladores de software, Juan Baez, TH019 Experto interface IA (+2 more)

### Community 19 - "Backend y frontend (codigo)"
Cohesion: 0.31
Nodes (9): colflux-backend-ia, Backend y frontend (codigo), PrototipoCOLFLUX, F59-F61 Diccionario de campo inverso y motor de inferencia, Diccionario de campo (colección dictionary), Plan de trabajo del Objetivo 2, Semáforo de concordancia (no implementado), Sprint Scrum de mayo de 2026 (+1 more)

### Community 20 - "Anexo 2 - Documento técnico.md"
Cohesion: 0.24
Nodes (7): Formato 02 autorización de menores, Formato 05 obras audiovisuales, Tarea: borrador de lineamientos éticos, Aspectos éticos del Anexo 2 (sin datos personales ni IA), Requisitos del asistente con IA generativa, Carpeta compartida SharePoint PUJ (Proyecto Colflux), Plataforma colflux.com

### Community 23 - "Inventario nacional de GEI"
Cohesion: 0.20
Nodes (10): 1. Consentimientos: lo que salió de la reunión del 14 de diciembre, 2. Validación de la carga (Viviana), 3. Valores y límites por atributo (Martín), 4. DTI, ETL y plantillas (Andrea), 5. Flujos y ejercicio de Telegram (Jenny), 6. Frente de IA (William y Juan), 7. Diseño (Paola), 8. Próximas reuniones (+2 more)

### Community 24 - "Preguntas abiertas.md"
Cohesion: 0.24
Nodes (9): Hallazgo 7: archivos subidos y ubicación expuestos, Retención de conversaciones, transcripciones y ubicaciones, Retención de las conversaciones (tabla messages sin borrado), Pregunta: cómo funciona hoy el ETL, Pregunta: exposición de archivos subidos y ubicación en el asistente, Pregunta: modelo local frente a LLM por API, Pregunta: recomendaciones de seguridad de la DTI, Pregunta: retención de conversaciones del chat (+1 more)

### Community 25 - "Monitoreo participativo con el Objetivo 3"
Cohesion: 0.17
Nodes (12): Cruce de fotos con mediciones (IDEAM, SWAMP), Monitoreo participativo con el Objetivo 3, Vocabulario local de los territorios, F63 Extracción de observaciones cualitativas, Transparencia: sugerencia de IA frente a dato medido, Bot de Telegram @COLFLUXBOT y grupos de observación, Bug: el glosario solo ayuda en los primeros 30 s, Glosario de campo para Whisper (glosario_campo.txt) (+4 more)

### Community 26 - "Batería de pruebas del asistente"
Cohesion: 0.33
Nodes (6): Batería de pruebas del asistente, Cómo se usa, La batería, Lo que falta para la comparación de arquitecturas, Parámetros de producción, Qué trae

### Community 27 - "Documento de lineamientos éticos y técnicos para el uso de IA en COLFLUX"
Cohesion: 0.25
Nodes (9): Flujo para reportar un dato, F58 Protección de datos personales (Habeas Data), Documento de lineamientos éticos y técnicos para el uso de IA en COLFLUX, Formato 01 consentimiento de mayores, Lineamiento de ubicación por escalas, Tratamiento de datos personales (Ley 1581 de 2012 y Decreto 1377 de 2013), Uso de proveedores de IA externos, Validación previa con las comunidades (+1 more)

### Community 28 - "Opciones para WhatsApp (Cloud API, BSP, sin código, no oficiales)"
Cohesion: 0.17
Nodes (12): 1. Nuevo formato de acta (Milena), 2. Congreso de Pasto y artículo científico, 3. Consentimiento, bucket y DTI (Andrea), 4. Validación de la carga (Viviana), 5. Seguridad, roles y ETL (Dani), 6. Telegram, Ecopetrol y carga de RENARE (Jenny y Martín), 7. Diseño de la página (Paola), 8. Frente de IA (Juan y William) (+4 more)

### Community 29 - "Catálogo de funcionalidades y roadmap"
Cohesion: 0.32
Nodes (8): Formulario web Reportar (demo), ChatWidget, Frontend React + TypeScript + Vite, Insights IA (deshabilitado), F54 Chatbot de WhatsApp territorial, Apagado de Insights IA, Catálogo de funcionalidades y roadmap, Roadmap a 3, 6 y 12 meses

### Community 30 - "Opciones para WhatsApp (Cloud API, BSP, sin código, no oficiales)"
Cohesion: 0.33
Nodes (6): Opciones para WhatsApp (Cloud API, BSP, sin código, no oficiales), Canal WhatsApp (requerido por el Anexo 2; Telegram no cuenta como cumplimiento), 2.2.10 Bot de WhatsApp v0, Pregunta: opción y costo de WhatsApp, Requisitos del bot de WhatsApp (API Business vía BSP), Prioridad del chatbot con IA y WhatsApp en la matriz de importancia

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
Cohesion: 0.15
Nodes (14): Base armonizada de flujos del OE1, Cámaras de flujo, Datos históricos del laboratorio (Ecopetrol, IDEAM, SWAMP, Amazonas, Chemonics), Datos personales en archivos fuente, Lineamientos éticos como prerrequisito, OE1 · Generar (investigación y campo), OE3 · Transferir (apropiación social, OTEC), Preguntas candidatas (rol, datos, parques, proyecto) (+6 more)

## Ambiguous Edges - Review These
- `Certificado SSL de colflux.com` → `Infraestructura: una máquina colflux-4gb + 2 PostgreSQL + bucket`  [AMBIGUOUS]
  Reuniones/2026-12-02 Revisión de la plataforma.md · relation: conceptually_related_to
- `William Herrera` → `TH019 Experto interface IA`  [AMBIGUOUS]
  Documentos/resumen-integracion-william.html · relation: conceptually_related_to
- `William Herrera` → `TH081 Líder desarrollo AI`  [AMBIGUOUS]
  Documentos/resumen-integracion-william.html · relation: conceptually_related_to

## Knowledge Gaps
- **102 isolated node(s):** `Compra de servicios de nube antes de fin de año`, `Sistema de diseño v0.0.1`, `Datos SWAMP cargados sin metadatos`, `Ingesta multiformato (audio, archivos, imágenes)`, `Meta: reunir toda la información de carbono de Colombia` (+97 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 214 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **7 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Motor de IA (ia-functions)` connect `Revisión de la plataforma (2026-12-02)` to `Anexo 2 - Documento técnico.md`, `Exploración y diagnóstico del motor de IA (Anexo 1)`, `Carga de datos y backend`, `Aliados.md`, `Perfil Ingeniero de integración IA/API (plan de trabajo)`, `Arquitectura y repositorios`, `Backend y frontend (codigo)`, `Anexo 2 - Documento técnico.md`, `Preguntas abiertas.md`, `Catálogo de funcionalidades y roadmap`?**
  _High betweenness centrality (0.342) - this node is a cross-community bridge._
- **Are the 7 inferred relationships involving `Reunión semanal OB2 (2026-12-01)` (e.g. with `Alejo` and `Camilo Chica`) actually correct?**
  _`Reunión semanal OB2 (2026-12-01)` has 7 INFERRED edges - model-reasoned connections that need verification._
- **What connects `Compra de servicios de nube antes de fin de año`, `Sistema de diseño v0.0.1`, `Datos SWAMP cargados sin metadatos` to the rest of the system?**
  _102 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Revisión de la plataforma (2026-12-02)` be split into smaller, more focused modules?**
  _Cohesion score 0.05966386554621849 - nodes in this community are weakly interconnected._
- **Why does `ia-functions (motor de IA)` connect `Exploración y diagnóstico del motor de IA (Anexo 1)` to `Revisión de la plataforma (2026-12-02)`?**
  _High betweenness centrality (0.286) - this node is a cross-community bridge._

### Low-confidence Hints
_AMBIGUOUS edges — the extractor was unsure. Verify before acting on these._

- **What is the exact relationship between `Certificado SSL de colflux.com` and `Infraestructura: una máquina colflux-4gb + 2 PostgreSQL + bucket`?**
  _Edge tagged AMBIGUOUS (relation: conceptually_related_to) - confidence is low._
- **What is the exact relationship between `William Herrera` and `TH019 Experto interface IA`?**
  _Edge tagged AMBIGUOUS (relation: conceptually_related_to) - confidence is low._