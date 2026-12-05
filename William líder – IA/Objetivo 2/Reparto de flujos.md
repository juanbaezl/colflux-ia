---
tipo: propuesta
---
# Reparto de flujos

**Regla de trabajo:** William define el *qué* y el *por qué* (alcance, criterios de calidad, prioridades). Juan decide el *cómo* técnico y ejecuta. Cada flujo tiene un solo dueño de decisión.

| Flujo | Qué incluye | Decide | Ejecuta | Entregable |
| --- | --- | --- | --- | --- |
| **A. Arquitectura y diseño de IA** | Arquitectura v0.1, adaptadores por canal, contrato del mensaje normalizado | William | Juan (implementación) | Documento de arquitectura (entregable 2) |
| **B. Evaluación y calidad** | Banco de preguntas, métricas, juez automático, control sin RAG | William (criterios) | Juan (harness y corridas) | Línea base y reportes de pruebas (entregable 4) |
| **C. Motor y datos técnicos** | Orquestador, búsqueda híbrida, historial derivado del token, ETL semiestructurado, trazas de tokens y latencia | Juan | Juan y equipo técnico | Código y specs del repo |
| **D. Seguridad y despliegue** | Hallazgos de seguridad, CI con pruebas y Bandit, despliegue, retención de datos | Dani y Juan | Dani y Juan | Cambios en el repo y PR |
| **E. Canal y producto** | Decisión Telegram, WhatsApp e Instagram; consentimiento; casos de uso por perfil | William, con Milena | Juan | Decisión registrada y casos de uso (entregable 3) |

Lo que está en medio (ETL, retención de datos, lineamientos éticos) se asigna en `Lo que falta.md`.
