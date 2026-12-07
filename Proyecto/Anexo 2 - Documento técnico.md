---
tipo: proyecto
fuente: "Anexo 2. Documento Tecnico_V7_10marzo2025.docx (carpeta compartida, Documento técnico y presupuesto)"
revisado: 2026-12-02
---
# Anexo 2: documento técnico

Es la propuesta aprobada por el SGR: la versión 7, del 10 de marzo de 2025. Tiene unas 130.000 palabras. Aquí se resume lo que toca el [[Objetivo 2]] y el rol de Juan. El documento completo está en la carpeta compartida (ver [[Recursos y accesos#Carpeta compartida (copia local)]]).

> [!note] No hay "Anexo 5"
> En la [[2026-12-01 Reunión de inicio]] se habló de un "Anexo 5" con las especificaciones del bot y la IA. **Era este Anexo 2.** Se aclaró el 2 de diciembre de 2026.

## Objetivos

- **General:** diseñar un sistema integrado de generación, gestión y transferencia del conocimiento sobre las dinámicas de carbono en ecosistemas no forestales: páramos, sabanas, bosques de galería, morichales y humedales, con sus suelos orgánicos.
- **OE2:** desarrollar una plataforma de monitoreo integrado, consulta y reporte que complemente los inventarios existentes y garantice el **acceso abierto y democrático** a la información.
- **Una de las metas del resumen ejecutivo:** participación ciudadana "mediante una **interface democrática (WhatsApp)**", y una plataforma "potenciada por **IA generativa**".

## Paquete de trabajo 2: la plataforma

**El producto que se compromete es uno solo:** el código **3906013**, "1 sistema de información desarrollado a manera de plataforma para el monitoreo integrado, consulta y reporte de la dinámica del carbono". Es un "servicio de apoyo para la generación de prototipos" y cuenta como *transferencia de conocimiento y tecnología*.

**Meta de madurez tecnológica:** pasar de **TRL 2** (al inicio) a **TRL 6** al final del proyecto, en 2028. TRL 6 significa un prototipo que funciona en condiciones reales y al que puede acceder cualquier usuario.

| Actividad | Qué entrega | Responsables |
| --- | --- | --- |
| **2.1 Base de datos** | (1) Un documento con la estrategia, los procesos y el código de la base de datos. (2) La base de datos con control de calidad (QA/QC) aceptable | PUJ, IDEAM, UDENAR. Directora e ingeniero coordinador de plataforma |
| **2.2 Prototipo** | (1) Un documento técnico de cómo se integra la base de datos con el monitoreo comunitario y el dashboard, con su código. (2) La plataforma con el dashboard en el nivel TRL indicado | PUJ, IDEAM, UDENAR |
| **2.3 Plataforma interactiva** | (1) Un documento de integración de la base de datos, la plataforma y la interfaz, con su código. (2) La aplicación funcionando | PUJ, IDEAM, UROSARIO. **Aquí aparecen los "profesionales de inteligencia artificial"** |
| **2.4 Instrumentos** | Un ceptómetro (sensor PAR) y una interfaz automática para analizadores de gases (MODBUS/MQTT, IoT), con un artículo científico | UROSARIO, PUJ, IDEAM |

**Cómo se verifica cada actividad:**
- informes mensuales;
- hitos semestrales definidos por el comité científico, según el documento "Gestionar proyectos de TI" (anexo 12 de la convocatoria 34 del SGR);
- **pruebas mensuales a partir del mes 4**, según el instructivo de "casos de prueba" de ese mismo anexo 12. Esas pruebas validan campos, etiquetas, campos obligatorios, listas, tipos y formatos, reglas de validación, guardar, editar y eliminar, botones, y tipo y tamaño de los archivos.

## Lo que el Anexo 2 pide para la IA y el bot

**Asistente con IA generativa:**
- responde preguntas en lenguaje natural "fundamentadas en los datos";
- se **entrena de forma continua con consultas desde los territorios**;
- da análisis personalizados y recomendaciones basadas en modelos predictivos;
- se mejora con **ajuste fino** de los modelos tras iteraciones de usabilidad con investigadores, entidades y comunidades;
- **el geoportal y el dashboard deben estar integrados con la IA**, para que dé interpretaciones automáticas de lo que muestran.

**Bot de WhatsApp:**
- **API oficial de WhatsApp Business de Meta**, a través de un proveedor autorizado (BSP): Twilio, Vonage o 360dialog;
- backend en Node.js con Express, o en **Python con FastAPI** (que es lo que se usó);
- preprocesamiento del lenguaje con spaCy, NLTK o Hugging Face;
- base de datos PostgreSQL/PostGIS y **caché con Redis**;
- aprendizaje continuo a partir de la retroalimentación;
- **notificaciones programadas**: actualizaciones de datos, tendencias y respuestas a consultas anteriores;
- seguridad con **OAuth 2.0, TLS y control de acceso por roles**: las consultas avanzadas, solo para usuarios autorizados.

**Otras exigencias:**
- API REST para interoperar con otras plataformas;
- descargas en CSV, JSON y GeoTIFF;
- **niveles de acceso** que dan mayor resolución a investigadores acreditados;
- principios **FAIR**;
- **registro del software y de la marca**.

**Retos que el documento ya anticipaba:**
- el *geotagging* de los usuarios para hacer consultas georreferenciadas;
- los límites para escalar "por restricciones de acceso a la nube y del **procesamiento de los mensajes de voz y texto**".

## Lo planeado frente a lo que existe

> [!note] 7 de diciembre de 2026
> Por ahora no hay que justificar estas diferencias en el documento técnico de la actividad 2.2. Los cambios de esta tabla los confirmó Juan ese día.

| Tema | Lo que dice el Anexo 2 | Lo que existe (dic. 2026) |
| --- | --- | --- |
| Nube | Google Cloud: CloudSQL `db-standard-2`, Cloud Storage, Cloud Run o Kubernetes | **AWS Lightsail** (ver [[Arquitectura y repositorios]]). El cambio a AWS está confirmado |
| Backend | FastAPI o Flask, caché con Redis o Memcached, tareas con Celery o Airflow | Django + DRF y FastAPI (IA). **No hay Redis ni un gestor de tareas**: las tareas corren en hilos. **Redis se va a implementar**, al menos en la parte del frente de IA. Verificado en el código el 3 de diciembre de 2026: no hay Redis, Celery, RQ ni otro gestor en ningún repositorio. La importación del ETL y la capa bronce corren en hilos dentro de gunicorn ("sin worker/Celery separado", dice el código) y se pierden si el proceso se reinicia. En `ia-functions`, la sincronización de la wiki, el procesamiento de fotos de los grupos (`BackgroundTasks` de FastAPI), las alertas y Whisper (una cola en memoria) también corren en hilos; los audios pendientes sí se vuelven a encolar al reiniciar. Las cachés y el límite de mensajes de Telegram viven en memoria |
| Frontend | Dash, Streamlit o React con D3; mapas con Mapbox o Leaflet | React + MapLibre |
| Autenticación | OAuth o Keycloak, autenticación multifactor | Token de DRF, sin expiración y sin multifactor |
| Monitoreo | **Prometheus y Grafana**, alertas automáticas | Solo trazas en el registro. **Se van a usar** en versión liviana, más una medición propia de tokens y costo ([[Infraestructura y proveedores de IA#Monitoreo: Prometheus y Grafana frente a Langfuse]]) |
| Wiki | Alojada en servidores de la PUJ, editable, con versiones y comentarios | GitHub Pages (MkDocs), no editable por los usuarios |
| Bot | **WhatsApp** | Telegram. **WhatsApp se va a implementar** con la API de Meta directa |
| Pruebas | Mensuales, con casos de prueba | **0 pruebas automáticas** |
| Copias de seguridad | En servidores de la PUJ | No documentadas |

Estas diferencias deberían quedar justificadas en el documento técnico de la actividad 2.2. Sobre todo, el cambio de nube y el uso de Telegram en lugar de WhatsApp.

## Aspectos éticos

La sección de aspectos éticos **solo habla de los comités de ética de la PUJ, del cuidado de animales y de los permisos de colecta de especímenes**. **No dice nada de datos personales, consentimiento digital, IA ni Habeas Data.**

👉 Esa es justo la brecha que debe cubrir el documento de lineamientos éticos del frente de IA ([[Insumos para lineamientos éticos]]).

## Otros datos útiles

- **Informes:** 36 informes técnicos y financieros mensuales, que se entregan **dentro de los primeros 5 días calendario del mes siguiente**.
- **Comité técnico mensual**, híbrido, con un integrante de cada entidad.
- **Riesgos técnicos de la plataforma que identifica el documento:**
  - datos heterogéneos;
  - procesamiento en tiempo real;
  - georreferenciación;
  - curaduría;
  - dependencia de la nube;
  - integración de la IA;
  - ciberataques y autenticación;
  - brecha digital;
  - **"desempeño del motor de IA: respuestas poco precisas que afecten la credibilidad"**.
- **Sostenibilidad:** alianzas con empresas privadas en mercados de carbono, y capacidades instaladas en los territorios. La idea es que los portales y sus "motores de IA" se mantengan a través de la gobernanza de los aliados (Silvacarbon, SWAMP, Tropeat, Smithsonian, Leeds).
- **Valoración:** una valoración por comparables de unos USD 0,93 millones. Se menciona la posibilidad de licenciar la tecnología o crear una startup.
- **Sitios piloto:** Cocuy; páramos de Cundinamarca; páramo de Bordoncillo; sabanas inundables de Casanare y río Bita; Estrella Fluvial de Inírida; San José del Guaviare; lagos de Tarapoto (PNN Amacayacu).

Relacionado: [[Plan de trabajo OE2]] · [[Ficha del proyecto]] · [[Catálogo de funcionalidades y roadmap]]
