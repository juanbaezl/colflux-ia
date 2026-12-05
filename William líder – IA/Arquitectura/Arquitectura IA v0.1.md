---
tipo: arquitectura
estado: borrador
version: 0.1
---
> **Propuesta para discutir, no decisión tomada.**

# Arquitectura de IA (borrador v0.1)

Esta versión es para discutir, no para aprobar. Responde a la pregunta de cómo integrar Telegram hoy, WhatsApp después y Instagram si se necesita, sin rehacer el motor en cada canal.

## Principio

El motor recibe un mensaje normalizado. Un canal es un adaptador que solo traduce el formato del proveedor a ese mensaje normalizado y de regreso.

## Diagrama

```mermaid
flowchart LR
  TG([Telegram]) --> AT[Adaptador Telegram]
  WA([WhatsApp Cloud API]) --> AW[Adaptador WhatsApp]
  IG([Instagram]) --> AI[Adaptador Instagram]
  WEB([Chat web]) --> AWEB[Adaptador web]
  AT --> N[Mensaje normalizado]
  AW --> N
  AI --> N
  AWEB --> N
  N --> ORQ[Orquestador: entrada, tema, agente]
  ORQ --> RAG[RAG sobre pgvector]
  ORQ --> TOOLS[Herramientas MCP: datos, archivos, mediciones]
  ORQ --> LLM[Modelo de lenguaje, con respaldo]
  ORQ --> AUD[Auditor de respuesta]
  AUD --> SAL[Respuesta normalizada]
  SAL --> AT
  SAL --> AW
  SAL --> AI
  SAL --> AWEB
```

## Mensaje normalizado (contrato)

| Campo            | Tipo            | Notas                                            |
| ---------------- | --------------- | ------------------------------------------------ |
| `canal`          | enum            | telegram, whatsapp, instagram, web               |
| `usuario_id`     | texto           | identificador interno, no el número ni el handle |
| `tipo`           | enum            | texto, audio, imagen, ubicación, archivo         |
| `contenido`      | objeto          | texto, URL temporal o referencia al archivo      |
| `ubicacion`      | objeto opcional | con precisión y marca de tiempo                  |
| `consentimiento` | objeto          | versión del texto aceptada y fecha               |
| `mensaje_id`     | texto           | para idempotencia (no procesar dos veces)        |

## Decisiones propuestas

- **D1. Un solo motor, varios canales.** Motivo: evita duplicar lógica y permite probar el motor sin canal.
- **D2. Idempotencia por `mensaje_id`.** Motivo: los webhooks de Telegram y WhatsApp reintentan.
- **D3. El adaptador valida la firma del proveedor.** Motivo: el motor no debe confiar en un origen sin verificar.
- **D4. Consentimiento antes de procesar multimedia.** Motivo: exigido por la Ley 1581 de 2012 (pregunta W7).
- **D5. Telegram es el piloto; WhatsApp es el requisito del Anexo 2.** Telegram no cuenta como cumplimiento.

## Riesgos

- Dos copias del asistente (backend y ia-functions): hay que elegir una (pregunta W6).
- Memoria de RAM insuficiente en el servidor actual (pregunta W16).
- Los adaptadores de WhatsApp e Instagram dependen de cuentas de Meta que hoy no sabemos si existen (pregunta W3).

## Pendiente para v0.2

- Diagrama de despliegue con máquinas (ver la opción A, B, C o D de la propuesta previa).
- Contrato de la API del adaptador, con ejemplos.
- Lista de herramientas MCP por caso de uso.
