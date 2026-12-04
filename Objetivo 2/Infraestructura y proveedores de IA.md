---
tipo: tecnico
fuente: "OBJETIVO 2/Plataforma/Infraestructura (carpeta compartida)"
revisado: 2026-12-02
---
# Infraestructura y proveedores de IA

Son los análisis que hizo el equipo para decidir qué nube y qué servicios de IA comprar. Probablemente fueron la base de la reunión del 1 de diciembre de 2026 con la universidad ([[2026-12-01 Reunión semanal OB2]]), en la que se autorizaron recursos para el segundo prototipo (ver abajo). Las rutas y los servicios del servidor están en [[Arquitectura y repositorios]].

## Comparación de nubes (`COLFLUX proveedores cloud.docx`)

**Arquitectura de referencia:**
- almacenamiento crudo y no estructurado;
- PostgreSQL con PostGIS;
- una VM para el ETL;
- **dos VMs con GPU**: una para tareas y LLM, y otra para el chatbot;
- frontend y DNS.

| Proveedor | Total mensual estimado (precios de lista, 24/7) |
| --- | --- |
| AWS | USD 1.051 – 1.326 |
| GCP | USD 1.173 |
| Azure | USD 1.058 – 1.168 |

- **Las dos GPU son unos USD 760 de cada mes**, cerca del 65 % del total.
- La conclusión del documento es que los tres cuestan casi lo mismo, y que la diferencia la hacen los descuentos, los créditos académicos y el uso programado de las GPU.
- 💡 **Esto se cruza con la actividad 1 de Juan:** si los LLM se consumen por API (Bedrock, Groq, Cerebras o Gemini) en lugar de una GPU propia, ese costo cambia por completo. Hoy el asistente no usa GPU propia ([[Motor de IA (ia-functions)#Proveedores de LLM y capacidad]]).

## Amazon Bedrock (`Amazon Bedrock.docx`)

Es la evaluación de Bedrock como servicio de IA administrado y sin servidores en AWS:
- **102 modelos de 17 proveedores** bajo una misma API (`Converse`): Claude, Llama, Mistral, Nova, GPT, DeepSeek, Gemma, etc.;
- **embeddings** multilingües (Cohere Embed v3, Titan) y **reordenamiento de resultados** (Cohere Rerank);
- bases de conocimiento para RAG, Guardrails, caché de prompts, enrutamiento de peticiones, modo batch y agentes (AgentCore);
- **privacidad:** no guarda los datos ni los usa para entrenar;
- **ejemplo de costo:** 10.000 consultas al mes cuestan unos USD 1,50 con Ministral 3B y unos USD 12,50 con Mistral Large 3.

**Por qué importa:** encaja con la infraestructura en AWS y resolvería el problema de capacidad de las capas gratuitas, a un costo bajo. Habría que medir la latencia de las regiones de EE. UU. y la calidad en español.

## Modelos abiertos y herramientas (`IA.docx`)

- **Modelos para correr localmente:**
  - **Qwen3 8B**, recomendado por su español;
  - Llama 3.3 8B;
  - Mistral 7B;
  - DeepSeek R1 8B (con razonamiento);
  - Gemma 3 27B (requiere 24 GB de VRAM).
- **Herramientas:** Ollama, LM Studio, AnythingLLM, LlamaIndex, LangChain o código propio. `ia-functions` **escogió código propio** con soporte para Ollama.

## Infraestructura actual y próxima fase

Fuente: lo que explicó [[Daniel Ubaque]] en la [[2026-12-02 Revisión de la plataforma]].

- **Por qué Lightsail y no EC2:** tiene **costo fijo**. En la universidad es difícil justificar una factura que cambia cada mes. Además es fácil de montar y de escalar: se clona la máquina en una más grande.
- **Hoy hay una sola máquina** (`colflux-4gb`: 4 GB de RAM, 2 vCPU, 80 GB de SSD, Ubuntu, Virginia). Ahí corren el frontend, el backend, ia-functions y los modelos (Whisper y embeddings). **La memoria está al máximo y el disco se está quedando corto.**
- **Bases de datos administradas** (PostgreSQL, 40 GB cada una):
  - `colflux-DB` (16.14): mediciones y datos estructurados;
  - `COLFLUX-IA` (18.6): documentos, entrevistas e imágenes, con pgvector.
- **Se paga con créditos gratuitos de AWS:** empezaron con USD 100 y se ganan más haciendo actividades.
- **Próxima fase (segundo prototipo):** el **1 de diciembre de 2026 se autorizaron recursos**, en forma de créditos de AWS, para crear entre una y tres máquinas dentro de un tope de dinero.
  - El plan inicial eran **dos máquinas**: una para el frontend y otra, más potente, para el backend y la IA.
  - En la reunión se habló de tener **tres**: frontend, backend e IA.
  - Juan propuso servir el frontend en un hosting gratuito (tipo Vercel) y poner la IA en una máquina aparte, porque un modelo propio o Whisper grande van a pedir GPU. [[William Herrera]] cree que la GPU no está lejos.
  - Separar el frontend del backend está previsto para **comienzos de enero de 2027**.
- **DTI de la Javeriana:** el 1 de diciembre envió recomendaciones de seguridad. Incluyen **monitorear los tokens** y **decidir entre APIs externas o un modelo propio**. La plataforma también debe pasar por el programa de revisión de vulnerabilidades de la DTI. nginx podría cambiarse por un WAF.
- **Bedrock** sigue en evaluación, para enrutar entre modelos y monitorear tokens.

## Decisiones pendientes

- **¿Cuánto se autorizó exactamente** y en qué máquinas se va a gastar? ¿Dos o tres? ¿Alguna con GPU? Ver [[Preguntas abiertas]].
- **¿APIs externas o modelo propio?** La DTI pidió decidirlo.
- **¿Qué proveedor de LLM queda como principal** cuando se pase a un plan de pago? Hoy es Cerebras, con créditos ([[Motor de IA (ia-functions)#Proveedores de LLM y capacidad]]). En la consola de Cerebras se veían estos precios por millón de tokens: `gpt-oss-120b` a USD 0,35 de entrada y 0,75 de salida; Qwen 3.8 27B a 0,99 y 1,49.

Relacionado: [[Stack técnico]] · [[Anexo 2 - Documento técnico#Lo planeado frente a lo que existe]]
