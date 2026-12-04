---
tipo: preparacion
fecha: 2026-12-02
---
# Preparación de la reunión técnica (2 de diciembre de 2026)

Es el resumen para leer durante la reunión técnica de seguimiento que se acordó en la [[2026-12-01 Reunión de inicio]].

## El proyecto en 30 segundos

- **COLFLUX** es un proyecto del SGR (BPIN 2024000100129) que ejecuta la PUJ. Dura de 2025 a 2028 y le quedan casi 2 años.
- **Qué busca:** cuantificar el carbono y los gases de efecto invernadero en páramos, humedales y sabanas de 14 municipios, y abrir esa información a todo el mundo.
- **Tres objetivos:**
  - **OE1:** campo e investigación con los aliados. Están empezando a monitorear y todavía no han enviado datos.
  - **OE2:** la plataforma. Es el equipo del frente de IA, lo coordina [[Milena González]].
  - **OE3:** el componente social y comunitario.
- **Lo que se comprometió:** un solo producto tecnológico, la plataforma, que debe pasar de **TRL 2 a TRL 6**. El Anexo 2 pide explícitamente **IA generativa y un bot de WhatsApp** ([[Anexo 2 - Documento técnico]]).

## El equipo del OE2

| Frente | Personas |
| --- | --- |
| Datos | [[Andrea Chaparro]], [[Jenny Díaz]] ("Aleja"), [[Martín Otálora]] (ecólogo) |
| Desarrollo | [[Daniel Ubaque]] (nube, GitHub y el motor de IA), [[Viviana Bautista]] (backend, ETL y frontend) |
| Diseño | [[Fabio Rodríguez]] (accesibilidad y sistema de diseño), [[Paola Lozano]] (arquitectura de información) |
| IA | Juan y [[William Herrera]] |

## Cómo está la plataforma

- colflux.com corre en AWS Lightsail con tres servicios:
  - frontend en **React**;
  - backend en **Django + PostGIS**;
  - **ia-functions**, el motor de IA en FastAPI ([[Arquitectura y repositorios]]).
- **El motor de IA está más avanzado de lo que parece**, y casi todo lo hizo Dani ([[Motor de IA (ia-functions)]]):
  - un agente con RAG (que usa la wiki como fuente) y tool-calling a los datos reales;
  - cinco proveedores de LLM gratuitos con respaldo entre ellos (Cerebras, Groq y Gemini);
  - subida y revisión de archivos desde el chat;
  - mediciones dictadas por chat;
  - el bot de **Telegram** con transcripción de audios en Whisper;
  - los grupos de observación con fotos.
- **El ETL** tiene plantillas por metodología (flujos, biomasa, COS, MOM y torres), una capa "bronce", mapeo manual y un **mapeo de columnas asistido por IA** ([[Carga de datos y plantillas]]).

## Lo que el equipo espera de nosotros

1. **ETL inteligente:** que los archivos con otro formato se adapten solos a la plantilla. Empezar con los conjuntos de RENARE ("fácil" y "difícil") y con formatos de torres de distintos fabricantes.
2. **Ayuda con la validación de calidad** de los datos.
3. **El tema de la ubicación**, que propuso William: si es legal usar la última ubicación del dispositivo, y cómo cruzar los metadatos EXIF con la hora de la foto.
4. **Las primeras semanas son de inducción.**

## Qué decir en la reunión

**Avances que ya tiene Juan:**
- Leyó los repos, la wiki, el Anexo 2 y el plan de trabajo.
- Identificó dónde puede aportar sin duplicar lo que ya existe:
  - **búsqueda híbrida e índice vectorial** (actividad 3). Las propias specs del repo lo marcan como pendiente;
  - **métricas de tokens y latencia** (actividad 6). Hoy solo hay registros sueltos;
  - **consentimiento y Habeas Data** (actividad 7). No existe nada en el código;
  - **WhatsApp**, que es lo que más valoran las comunidades ([[Cocreación con aliados]]).

**Para tratar en privado con Dani y Viviana, no en la reunión general** ([[Hallazgos de seguridad y calidad]]):
- Hay endpoints que escriben datos sin autenticación (reglas de autollenado e instituciones).
- `/api/usuarios/` muestra correos sin login.
- El historial del chat se puede leer cambiando el usuario.
- **Probablemente el chat no funciona en https://colflux.com.** La causa sería un error de tipeo en el `.env`: `http:/ia` en vez de `/ia`.

## Preguntas para hacer

1. **Los datos de RENARE y los formatos de torres:** ¿cuál es el conjunto "difícil" y dónde está?
2. **Configuración en producción:** ¿qué `EMBEDDING_MODEL` y qué `LLM_PROVIDER` están activos?
3. **Nube:** ¿qué se decidió en la reunión del 1 de diciembre? ¿GPU propia o LLM por API, por ejemplo con Bedrock? ([[Infraestructura y proveedores de IA]])
4. ~~**Anexo 5:** no venía en la carpeta compartida. ¿Dónde está?~~ Era el Anexo 2.
5. **Alcance:** el plan le asigna a Juan la integración del analizador LICOR 7810 y un prototipo de hardware (2.4.3 y 2.4.4). ¿Va en serio? ([[Plan de trabajo OE2]])
6. **Reparto entre William y Juan:** ¿quién toma cada frente (ETL, RAG o bot)?

> [!tip] No olvidar
> Firmar la lista de asistencia.
