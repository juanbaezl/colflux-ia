---
tipo: tecnico
---
# Stack técnico

Resumen rápido. El detalle está en [[Arquitectura y repositorios]] y en [[Motor de IA (ia-functions)]].

| Capa | Tecnología |
| --- | --- |
| **Frontend** | React + TypeScript + Vite + Tailwind, mapas con MapLibre, estado con Zustand + TanStack Query. Repo [`frontend`](https://github.com/colflux/frontend) |
| **Pruebas** | ⚠️ No hay pruebas automáticas en ningún repo. Ver [[Hallazgos de seguridad y calidad]] |
| **Backend** | Django + Django REST Framework (autenticación por token) + Gunicorn, con PostgreSQL/PostGIS. Repo [`backend`](https://github.com/colflux/backend) |
| **IA** | FastAPI con arquitectura hexagonal, RAG sobre pgvector, tool-calling con servidor MCP, embeddings `multilingual-e5` en producción. Repo [`ia-functions`](https://github.com/colflux/ia-functions) |
| **LLM** | **Cerebras** como principal en producción, con Groq de respaldo. Los dos usan `gpt-oss-120b`. Gemini Flash para imágenes. También hay adaptadores para Anthropic y Ollama ([[2026-12-02 Revisión de la plataforma]]) |
| **Bot** | Telegram ([@COLFLUXBOT](https://t.me/COLFLUXBOT)), en `ia-functions/telegram_bot`. Incluye transcripción de audio |
| **Infraestructura** | AWS Lightsail (`44.213.47.34`), nginx, Docker Compose por repo, base de datos administrada de Lightsail y bucket de Lightsail para archivos |
| **CI/CD** | GitHub Actions: cuando un PR se mergea a `main`, despliega por SSH |
| **Documentación** | MkDocs Material (repo `context`), publicada en [colflux.github.io/context](https://colflux.github.io/context/) |
| **Analítica web** | Google Tag Manager |

## Estado de la infraestructura (2 de diciembre de 2026)

- **HTTPS ya está activo** en colflux.com, con redirección desde HTTP. En la reunión del 1 de diciembre [[Daniel Ubaque]] había dicho que faltaba. Pero probablemente esto rompió el chat: ver [[Motor de IA (ia-functions)#Hallazgos de riesgo]].
- **Copias de seguridad:** el Anexo dice que deben guardarse en servidores de la PUJ. Juan no ha visto cómo se hacen.
- **Servicios de nube:** el 1 de diciembre de 2026 se autorizaron créditos de AWS para el segundo prototipo. Ver [[Infraestructura y proveedores de IA#Infraestructura actual y próxima fase]].
- El roadmap incluye apagar la infraestructura de otras nubes que ya no se usa, como Render.

## Ingesta de datos de sensores

- No hay telemetría. Ni siquiera las torres Eddy Covariance, que son las únicas que miden 24/7, tienen un módulo satelital.
- Los datos se descargan a mano en campo como **CSV**. Los instrumentos de flujos también entregan CSV.
- La subida de torres ya funciona para el formato que se usa hoy. Otros fabricantes (LI-COR, Campbell) pueden tener formatos distintos. En el geoportal, los datos de torres se muestran promediados por día.
- En la wiki hay una guía para pasar los datos de torres de EddyPro a ReddyProc, y una propuesta de modelo de datos para series de tiempo de torres.

Relacionado: [[Carga de datos y plantillas]] · [[Diseño y accesibilidad]] · [[Retos técnicos]]
