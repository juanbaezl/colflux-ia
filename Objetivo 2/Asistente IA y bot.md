---
tipo: producto
estado: prototipo
---
# Asistente IA y bot de mensajería

Es el centro del trabajo del frente de IA.

## Qué hace hoy (dic. 2026)

El asistente está en [colflux.com](https://colflux.com). Hay que estar **registrado** para reportar y descargar, para saber quién sube y quién consume la información.

> [!note] Roles e inicio de sesión (7 de diciembre de 2026)
> - **Lo último decidido son dos roles:** registrado y no registrado. Puede cambiar ([[Catálogo de funcionalidades y roadmap#Roles de acceso (F57)]]).
> - **Los dos pueden consultar todo.** **Solo con sesión** se puede descargar y reportar (subir datos, fotos o archivos). Falta un filtro en el registro que verifique si la persona es del proyecto o de los aliados.
> - Ya hay una herramienta MCP que consulta si hay sesión iniciada.
> - **El inicio de sesión desde WhatsApp o Telegram va a existir**; falta definir cómo, quizás por correo ([[2026-12-07 Dudas COLFLUX]]).

- **Consultar** los datos que ya están cargados en la plataforma ([[Geoportal]]).
- **Descargar** la información disponible.
- **Subir fotos.** La validación funciona en dos pasos:
  1. ¿La foto tiene que ver con carbono? Si no (por ejemplo, la foto de un zapato), la rechaza.
  2. ¿Es un paisaje? Si lo es, la interpreta (por ejemplo, "está soleado") y la guarda en una base de datos de información no estructurada.
- **Reportar datos** de contenido de carbono o de temperatura. Ver el flujo abajo.
- **ETL básico.** No logra cargar archivos semiestructurados cuya estructura no coincide con el modelo de datos, por ejemplo un archivo de biomasa con otro formato.

> [!warning] Estado
> Lo no estructurado se recibe y se procesa a medias: "funciona, pero le falta un montón de trabajo". Todavía no hay validación de calidad (ver [[Retos técnicos#2. Ingesta multiformato y validación]]).

## Flujo para reportar un dato

1. El usuario dice "quiero subir un dato" y el asistente le pregunta de qué tipo (contenido de carbono, temperatura, etc.).
2. Para la ubicación hay dos opciones:
   - **Compartir la ubicación actual** del dispositivo, en latitud y longitud.
   - **Describirla:** ecosistema, vereda, departamento, municipio o páramo (por ejemplo, "páramo de Chingazo"). El asistente busca el punto. Esta opción es para quien tomó el dato sin señal y lo reporta después desde la casa.
3. Los datos se muestran por **escalas** (vereda, ecosistema, municipio). Así se protege a los participantes que no quieren revelar su ubicación exacta, por ejemplo porque miden en su propia casa.

## Canales

- **Actual:** prototipo en **Telegram**, porque es gratis y fácil.
- **Requerido:** el [[Anexo 2 - Documento técnico|Anexo 2]] especifica **WhatsApp**, que se usa mucho más en Colombia. Su API se paga.
  - **Telegram no cuenta como cumplimiento: hay que migrar a WhatsApp** (3 de diciembre de 2026, al revisar la [[Documentos#Exploración del proyecto|Exploración del proyecto]]).
  - No existe ninguna integración con WhatsApp en el código (F54 y F40).
  - En el roadmap está para abril–septiembre de 2027. Ver [[Catálogo de funcionalidades y roadmap]].
  - Las opciones están en [[#Opciones para WhatsApp]].
  - **Se hará con la API de Meta directa.** La implementación empieza cuando [[Juan Carlos Benavides]] dé acceso a la cuenta (respuesta de Juan, 7 de diciembre de 2026).
  - **Se pueden tener los dos canales:** Telegram puede quedar como respaldo cuando llegue WhatsApp. El equipo no ha investigado aún cómo montar WhatsApp. El proyecto ya tiene Facebook; para amarrarlo con WhatsApp en Meta Business hacen falta el ID y el token de la cuenta, que se verán con [[Juan Carlos Benavides]] ([[2026-12-07 Dudas COLFLUX]]).
  - **22 de diciembre de 2026:** hay que empezar la migración ([[2026-12-22 Reunión semanal del equipo]]).
    - [[William Herrera]] pidió que quien tenga el acceso a Meta for Developers dé las credenciales, para generar los tokens y poner un número de WhatsApp propio de COLFLUX.
    - [[Milena González]] lo habla con el encargado de Comunicaciones.
- **Formulario web "Reportar":** el avistamiento es una demo: confirma en pantalla, pero no envía nada, y la "foto" es un elemento decorativo. En el backend no hay ningún modelo para estos reportes.
- **Chat web:** no muestra markdown, no acepta audio (el bot de Telegram sí), y guarda el historial solo en memoria. Ver [[Backend y frontend (código)#Frontend (React)]].

## Opciones para WhatsApp

Preparadas el 3 de diciembre de 2026 para la pregunta a [[Milena González]]. **Los precios y condiciones de Meta cambian seguido: hay que verificarlos antes de decidir.** Lo que sigue es lo que se sabía a esa fecha.

| Opción | Cómo funciona | A favor | En contra |
| --- | --- | --- | --- |
| **1. API en la nube de Meta, directa** (WhatsApp Business Platform, Cloud API) | Meta aloja el servicio. El motor recibe los mensajes por un webhook HTTPS (ya hay HTTPS) y responde por la API | No hay intermediario ni su recargo; control total; es la API oficial | Nosotros manejamos el webhook, las plantillas y la verificación de la cuenta. El [[Anexo 2 - Documento técnico\|Anexo 2]] habla de "proveedor autorizado", así que habría que justificarlo |
| **2. Proveedor autorizado (BSP)**: Twilio, 360dialog, Vonage (los del Anexo 2) u otros como Infobip o Gupshup | El proveedor se conecta a la misma API de Meta y nos da su propia API, un panel y soporte | Alta más sencilla y soporte; cumple el Anexo 2 al pie de la letra | Suma un costo por mensaje o una mensualidad por número, encima de lo que cobra Meta |
| **3. Plataformas de chatbot sin código** (Botmaker, Treble, Respond.io…) | Traen su propio constructor de flujos | Rápidas para flujos simples | Duplican lo que ya hace nuestro motor; poco control. No se recomiendan |
| **4. Librerías no oficiales** (whatsapp-web.js, Baileys) | Simulan WhatsApp Web | Gratis | **Violan los términos de WhatsApp** y el número puede quedar bloqueado. **Descartada** |

- **Cómo cobra Meta** (hasta donde se sabe): cobra por mensaje de plantilla, es decir, los que inicia la empresa (marketing, utilidad, autenticación). Las respuestas dentro de la ventana de 24 horas que abre la persona al escribir no se cobran. Un bot que **responde** preguntas gastaría poco en Meta; el costo fuerte sería el del proveedor, si se usa uno.
- **Requisitos en cualquier opción:**
  - una cuenta de Meta Business verificada a nombre de la PUJ o del proyecto;
  - un número dedicado que no esté en uso en la app de WhatsApp;
  - un nombre visible aprobado por Meta;
  - plantillas aprobadas para los mensajes que inicie el bot, como los recordatorios.
- **En el motor:** sería un cliente más de `/chat`, como Telegram, pero por webhook en vez de consulta periódica. Podría reutilizar Whisper para los audios y Gemini para las fotos.
- **Identidad:** el número de teléfono es un dato personal (Habeas Data). Hay que pedir consentimiento ([[Insumos para lineamientos éticos]]).
- **Recomendación preliminar de Juan:** la opción 1 si el equipo puede manejar el webhook, porque evita el recargo y nos da control; la opción 2 si se prefiere soporte o cumplir el Anexo 2 sin discusión. Se decide con el presupuesto.

## Cómo está construido

Lo construye el servicio [[Motor de IA (ia-functions)]], que incluye el bot de Telegram ([@COLFLUXBOT](https://t.me/COLFLUXBOT)). Ahí está el detalle de la arquitectura, los proveedores de LLM, las herramientas y lo que falta.

- **Modelos:** se mencionaron Cerebras para consultar datos y "Jin" para imágenes. El repo tiene configurados Cerebras, Groq, **Gemini**, Anthropic y Ollama, así que "Jin" casi seguro es Gemini.
- Hoy el chat está montado en toda la plataforma, pero **no sabe qué está viendo el usuario en el mapa**.
- ⚠️ El chat probablemente falla en `https://colflux.com`. Ver [[Motor de IA (ia-functions)#Hallazgos de riesgo]].

## Monitoreo participativo (con el Objetivo 3)

> [!note] Propósito (respuesta de Juan, 7 de diciembre de 2026)
> - **Lenguaje:** hoy se está entrenando para que después el bot hable con el **lenguaje propio de cada comunidad y zona**. Es el camino inverso del diccionario de campo: del dato científico a algo que la comunidad entienda.
> - **Fotos que sube cualquiera por el chat:** por ahora sirven para **entrenar cómo ve y cómo interpreta** el asistente.
> - **Nombre y tono:** se mantiene el actual.

Se hizo con todo el equipo de COLFLUX (Objetivos 1, 2 y 3 y aliados) y **sigue en desarrollo**.

1. El bot envía fotos de sitios donde hay una estación o un instrumento con un dato asociado. Las acompaña de instrucciones y preguntas basadas en las encuestas del Objetivo 3.
2. Las personas describen el sitio con sus propias palabras, y el bot guarda las respuestas.
3. **Requisito actual:** cada foto debe tener un dato medido **a la misma hora**. Por eso la PUJ les pide a quienes van a campo que tomen una foto en el momento de la medición.
4. Las respuestas sirven para dos cosas:
   - **Vocabulario local.** El modelo debe entender palabras como "llovizna" y la forma en que cada territorio nombra sus ecosistemas, que cambia de un lugar a otro.
   - **Asociar lo cualitativo con lo cuantitativo.** Por ejemplo, relacionar "hay mucha neblina", "está inundado", "está lloviendo", "la vegetación se ve oscura" o la época del año con la medición de carbono que tomó la torre ese día.
5. **De dónde salieron las fotos** (archivo `Cruce de fotos.xlsx` de la carpeta compartida):
   - son fotos del IDEAM (Laguna Seca, Perig, **Calostros**) y de SWAMP (Guatavita), tomadas entre 2019 y 2023;
   - cada foto se cruzó con las mediciones de CO₂ o CH₄ tomadas **hasta 4 horas antes o después**, en el mismo sitio, con sus variables de clima;
   - **Calostros** es un sitio del IDEAM en el **PNN Chingaza**, en La Calera (3.068 m).
6. **Estado de la participación** (según la [[2026-12-01 Reunión semanal OB2]]):
   - Responde poca gente. Casi todas las respuestas vienen del equipo de Jonas, de Edna y del equipo social. Del Objetivo 2, nadie.
   - En **Calostros** la gente se cansaba a mitad del cuestionario de 31 preguntas y empezaba a responder "no sé" o "no aplica". Ahora se hace **una sola pregunta: "describe la foto"**.
   - En **Monquentiva** solo respondieron 8 personas.
   - Quedan dos grupos (cuatro fotos, dos semanas). Se enviará un correo recordatorio. **William y Juan también van a participar.**
   - El análisis de [[Jenny Díaz]] está en [[#Análisis del ejercicio de Telegram (corte del 13 de diciembre de 2026)]].
7. **Meta:** en Colombia hay muchos ecosistemas que no se pueden monitorear con sensores. La idea es combinar las descripciones con datos satelitales (temperatura, etc.) y con condiciones similares (altitud, temperatura, tipo de ecosistema). Así se podrían estimar emisiones en sitios sin instrumentos, en un monitoreo participativo a escala nacional.

Ver [[Contexto científico#Objetivo 3 — Componente social y apropiación]].

### Análisis del ejercicio de Telegram (corte del 13 de diciembre de 2026)

Lo presentó [[Jenny Díaz]] en la [[2026-12-15 Reunión semanal del equipo]]. Las cifras se leyeron de una captura pequeña: **hay que confirmarlas** con la presentación cuando la suba.

- 1.881 registros, 70 de ellos pruebas internas: quedan 1.811 para analizar.
- 44 autores y 115 participaciones, con 65 descripciones abiertas y 93 respuestas en audio, sobre 5 fotografías.
- El 87,5 % de las respuestas es de Calostros.
- Biodiversidad animal y agua son los temas con más "no sé" o "no aplica".

**Lo que propone para la siguiente fase:**
- **Prioridad alta:** revisar las preguntas de biodiversidad y agua, validar con un especialista las 65 codificaciones y comparar una muestra de audios con sus transcripciones.
- **Prioridad media:** unificar los identificadores de participantes con seudónimos y armar una matriz que compare lo que dice la persona, lo que dice la IA y el dato de campo.
- **Continuo:** actualizar los indicadores en cada corte, sin las pruebas internas.

> [!warning] Los audios se borran a los 5 días
> Por eso no se pudo comparar los audios con sus transcripciones. Dani va a revisar si se pueden recuperar. Para la siguiente fase hay que guardar la muestra antes de que se borre, y eso debe quedar cubierto en el consentimiento ([[Insumos para lineamientos éticos]]).

**Avance del 22 de diciembre de 2026** ([[2026-12-22 Reunión semanal del equipo]]):
- [[Martín Otálora]] y [[Jenny Díaz]] vincularon cada foto numerada del ejercicio con su código en el Excel de datos ambientales.
- Según Martín, **Whisper va bien con las palabras comunes y mal con los términos científicos**: «micorrizas» quedó como «micro risas». Es lo que se busca medir en [[Motor de IA (ia-functions)#Transcripción con Whisper]].
- Esta semana revisan las preguntas del ejercicio y cuáles sumar para comparar lo cualitativo con lo cuantitativo.

## Retos que lo afectan

- [[Retos técnicos#2. Ingesta multiformato y validación]]
- [[Retos técnicos#3. Geolocalización, privacidad y marco legal]]

## Especificación

- **Anexo 2:** pide la API oficial de WhatsApp Business de Meta a través de un proveedor autorizado (Twilio, Vonage o 360dialog), notificaciones programadas, caché con Redis, OAuth 2.0 y control de acceso por roles. También pide una IA que se entrene de forma continua con consultas de los territorios y que esté integrada al geoportal y al dashboard. Ver [[Anexo 2 - Documento técnico#Lo que el Anexo 2 pide para la IA y el bot]].
- **Las comunidades** pusieron el chatbot y WhatsApp entre sus prioridades más altas. También pidieron que la plataforma "narre" la información y que haya una versión sin internet ([[Cocreación con aliados]]).
- En la reunión de inicio se habló de un "Anexo 5", pero era el **Anexo 2**. No hay un documento aparte con las especificaciones del bot (aclarado el 2 de diciembre de 2026).

Fuente: [[2026-12-01 Reunión de inicio]].
