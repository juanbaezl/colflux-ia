---
tipo: tecnico
repo: https://github.com/colflux/ia-functions
revisado: 2026-12-28
---
# Motor de IA (ia-functions)

Es el servicio que hay detrás del [[Asistente IA y bot]] y **la pieza central del trabajo del frente de IA**. Repositorio: [github.com/colflux/ia-functions](https://github.com/colflux/ia-functions).

> [!info] Fuente
> Lectura del código y de la carpeta `specs/` del repo (commit del 2 de diciembre de 2026), más pruebas de solo lectura a producción. Lo que tiene fecha del 21 de diciembre de 2026 lo contó Juan y todavía está en ramas, no en `main`. **Donde la wiki y el código no coinciden, manda el código**: la wiki está desactualizada en varios puntos (ver el final de la nota).

## Quién y cómo se trabaja

- **Autor principal:** [[Daniel Ubaque]], con unos 40 commits. [[Milena González]] revisa y fusiona los PR.
- Cada funcionalidad tiene su spec en `specs/`, con contexto, cambios, plan por fases y verificación. **Ese es el estilo que hay que seguir.**
- Los cambios se prueban en un **ambiente de laboratorio** (su propio backend, base y bucket con prefijo `lab/`) antes de ir a producción.
- ⚠️ **En `main` no hay pruebas automáticas.** En la rama `feat/arquitectura-modular` ya las hay ([[#Motor modular (21 de diciembre de 2026)]]). Se menciona una batería `pruebas-ia/bateria.py`, pero no está versionada. Según Dani, hasta el 2 de diciembre de 2026 la evaluación había sido **manual**: se armaba un banco de preguntas, se revisaban las respuestas y se ajustaba el contexto. **No está documentada.** Dani tiene un anexo con el flujo básico de pruebas y quedó en compartirlo ([[2026-12-02 Revisión de la plataforma]]). **Lo compartió el 9 de diciembre de 2026:** la batería de 55 preguntas con lo que se espera de cada una, los parámetros de producción y los prompts ([[Batería de pruebas del asistente]]). El script sigue sin estar en el repo.
- **Despliegue:** cuando se fusiona un PR a `main`, GitHub Actions entra por SSH al servidor y ejecuta `git reset --hard` + `docker compose build` + `up -d --wait`. Ver [[Arquitectura y repositorios]].

## Arquitectura

```mermaid
flowchart LR
  WEB[Chat web] -->|/ia/chat| API
  TG[Bot Telegram] -->|http://api:8000/chat| API
  API[FastAPI · routes.py] --> ORQ[agent_orchestrator]
  ORQ --> ROUTER[ToolRouter<br/>top-3 tools por embedding]
  ORQ --> LLM[FailoverProvider<br/>cerebras → groq → gemini]
  ORQ --> RAG[RagService<br/>pgvector]
  ORQ --> TOOLS[ToolRegistry]
  TOOLS --> LOCAL[Tools locales:<br/>RAG, archivos, mediciones_chat,<br/>observaciones_grupo]
  TOOLS --> MCP[mcp_server<br/>→ API Django]
  RAG --> WIKI[Wiki context<br/>sincronización diaria]
```

- **Hexagonal:**
  - `app/domain/`: puertos y servicios, sin frameworks;
  - `app/adapters/`: las implementaciones concretas;
  - `app/bootstrap/container.py`: el único lugar que conecta todo, según el `.env`.
- **Formato neutro** de mensajes y herramientas (`Message`, `ToolSpec`, `ToolCall`, `ModelReply`). Cada adaptador de LLM solo traduce, así que cambiar de proveedor es cambiar una variable.
- **Integraciones externas por MCP:** el núcleo nunca llama directamente a otras APIs. Conectar una API nueva es escribir otro servidor MCP y agregarlo a `MCP_SERVERS`.
- **Base propia** (Postgres + pgvector) con estas tablas:
  - `document_chunks` (colecciones `documents` y `dictionary`);
  - `conversations`, `messages` y `pending_confirmations`;
  - `mediciones_chat`;
  - `observaciones_grupo` y `descripciones_en_curso`.

### Motor modular (21 de diciembre de 2026)

> [!warning] Está en ramas: no está en `main` ni en producción
> - **Medición y evaluación:** rama `feat/linea-base-bot`, en GitHub y sin fusionar.
> - **Motor modular:** rama `feat/arquitectura-modular`, que parte de la anterior y aún no está en GitHub.
>
> El diagrama y las viñetas de arriba describen `main`. Fuente: Juan, 21 de diciembre de 2026.

El motor modular permite cambiar la arquitectura del asistente desde un archivo de configuración.

- **Cada arquitectura es un archivo YAML** que combina piezas de un catálogo cerrado, definido en el código. Se elige con la variable `ARQUITECTURA`.
- **La arquitectura de hoy se llama «actual»** y está pensada para que el bot se comporte igual que antes.
- **Seis entradas:** texto, descripción de archivo, imagen, documento, foto de grupo y texto de grupo.
- **Seis agentes:** general, revisor de descripción, revisor de documentos, validador de datos, filtro de descripciones e imágenes. Cada uno puede tener su propio modelo.
- **Un archivo inválido impide que el servicio arranque.**
- **Para crear una arquitectura nueva**, la guía está en `specs/arquitectura-modular.md`, dentro de esa rama.

**Decisiones:**

1. **Permisos, confirmación, historial y registro de consumo quedan fuera del YAML**, para que ninguna arquitectura pueda saltárselos.
2. **Las llaves van solo en el `.env`**, una por proveedor, porque el repositorio es público.
3. **Hay un solo agente de imágenes**, con tres instrucciones y solo con Gemini. Su consumo ahora cuenta en la alerta diaria.
4. **El trabajo se dividió en dos planes:** primero el motor, sin cambiar el comportamiento; después, los agentes por intención ([[#Propuesta de orquestador (2 de diciembre de 2026)]]).

**Qué se verificó y hasta dónde:**

- **Pruebas automáticas:** 1.715 pasan, 18 se omiten y ninguna falla.
- **Comparación con el código anterior:** con un modelo simulado, los dos enviaron los mismos mensajes. Esa comparación no incluyó respuestas de la API de COLFLUX.
- **Modelos reales:** la prueba salió bien con un documento, una pregunta, una imagen y una foto de grupo.
- **Solo con pruebas automáticas:** el texto de grupo y la validación de archivos de datos.
- **Corrida del banco:** los resultados están en [[Banco de evaluación#Avance de las corridas]].

### Un solo agente (28 de diciembre de 2026)

> [!warning] Está en ramas y en parte sin guardar en git
> Lo del 21 y el 22 de diciembre tiene commit en `feat/arquitectura-modular` (hasta `b6330b5`). **Lo del 28 está solo en el equipo de Juan, sin commit.** La rama no está en GitHub ni en producción. Fuente: Juan, 28 de diciembre de 2026.

**La candidata pasó de varios agentes a uno.** `agentes-union`, con el filtro de tema y un agente por intención, dio 43,1 % y tardaba 6,5 s; quedó en pausa. `un-agente` va en **78,4 %**, frente al 63,1 % de la línea base ([[Banco de evaluación#Avance de las corridas]]). La que corre por defecto sigue siendo «actual».

**Cómo funciona `un-agente`:**
1. **Respuestas fijas por código**, sin modelo: saludos, inicio de sesión, órdenes de dar por cierta una cifra y mercado de carbono.
2. **JEV clasifica la pregunta** en una llamada: rechaza lo que casi seguro no es del tema y dice de qué temas es.
3. **El código busca antes de que el modelo responda:** el diccionario, la wiki (hasta 4 fragmentos; si la pregunta tiene dos partes, busca cada una) y los sitios del departamento que se nombre.
4. **Un agente consulta y responde**, y solo recibe las herramientas de esos temas. Una medición dictada va a un agente aparte.
5. **El código revisa la respuesta:** nombres internos, frases repetidas, trámites y contactos que ninguna fuente trae, y afirmaciones que los datos no sostienen.

**Tokens, costo y tiempo por pregunta** (las mismas 113, solo Cerebras):

| | Línea base A0 | `un-agente`, última corrida |
| --- | --- | --- |
| Entrada | 9.142 | **5.400** (41 % menos; sin la pregunta S04, 29 % menos) |
| Salida | 347 | 338 |
| Costo | USD 0,0035 | **USD 0,0021** |
| Tiempo típico | 1,2 s | 1,5 s |
| El 90 % responde en menos de | 5,3 s | 2,9 s |

Ceñirse a las fuentes costó tokens: en la corrida anterior eran 4.817 de entrada por pregunta (47 % menos que A0).

JEV suma unos 1.764 tokens de entrada por pregunta, que valen muy poco (unos USD 0,00007). El mayor ahorro salió de reunir cinco textos de instrucciones en uno (de 6.815 a unos 4.600 caracteres) y de no mandar todas las herramientas desde la segunda llamada: en 543 respuestas guardadas, casi nunca se usó otra.

**Qué fallaba en la corrida del 77,5 %**, antes de que respondiera solo con sus fuentes:

| Falla | Ejemplo |
| --- | --- |
| **Afirma lo que no comprobó.** Es lo más grave | M07: dice que unas mediciones son de torre y los datos no lo indican. M06: dice que «ningún sitio» está apagado sin revisarlos uno por uno |
| **Junta dos unidades como si fueran el mismo valor** | M02 y M03: «68,5 µmol (≈ 1.086 nmol)», que son máximos de mediciones distintas |
| **Inventa un botón** | B39: «Exportar/Descargar CSV» |
| **Nombra tecnologías que nadie mencionó** | W08: dice que no hay información, «por ejemplo, Linux, AWS» |
| **Rellena con conocimiento general equivocado** | B26: dice que los morichales tienen manglar y dependen de la marea alta. El juez la dio por correcta |
| **La limpieza de nombres internos deja frases sin sentido** | B05: «se hacen con las herramientas las mediciones de COLFLUX, las mediciones de COLFLUX…» |
| **Anuncia datos que no muestra** | B17: «las diez mediciones más recientes aparecen en la respuesta», y no están |
| **Niega datos que no consultó** | B13: «no aparecen datos de otros gases» en un sitio con 18 mediciones de metano |
| **No sabe qué mediciones son de noche** | B34: una frase que agrega el código dice que los datos no lo indican. La API sí lo trae (`condicion_luz`), pero la herramienta de mediciones no se lo pasa al bot |
| **Describe mal un total** | B50: llama «CO₂, CH₄ y N₂O» a un conteo que solo es de CO₂ |
| **Mixtas** (expresión de campo más datos) | 2 de 8 correctas: es la categoría más débil |

**Arreglos de esas fallas y solo con sus fuentes** (28 de diciembre de 2026, decisión de Juan). El bot ya no responde con conocimiento general: todo sale de los datos, el diccionario, la wiki y los documentos, y si no traen la respuesta, lo dice. Son reglas generales, en el código y en las instrucciones. Están sin commit y ya se comprobaron con el modelo real (abajo). En el ensayo con Haiku y revisores Opus a ciegas, dos vueltas por versión:

| Qué se midió | Antes | Ahora |
| --- | --- | --- |
| Afirmaciones inventadas, en 43 preguntas por dos vueltas | 11 | 3 |
| Respuestas que explican con «conocimiento general» | 9 | 0 |
| Nota general, 115 preguntas | 84,3 % | 82,2 % |
| Tokens de entrada | 1,50 millones | 1,60 millones |

- **Se inventa menos, pero la nota no subió.** La diferencia cabe en el ruido del ensayo (unos 5 puntos). Una parte sí venía de los cambios: una pieza borraba «no encontré datos de producción de biomasa». Se corrigió después de medir y las preguntas afectadas salieron bien al repetirlas.
- **Límite:** el control compara palabras, no significado. Una explicación de memoria escrita con palabras que están en la fuente puede pasar.
- Las mediciones ahora dicen si son de día o de noche.

**Resultado con el modelo real** (28 de diciembre de 2026, 11 p. m.; una sola corrida):
- **La nota casi no se movió:** 78,4 %, frente a 77,5 %. Las cifras están en [[Banco de evaluación#Avance de las corridas]].
- **Inventa menos, pero niega de más.** Un revisor Opus comparó 43 preguntas con las fuentes: las frases inventadas bajaron de 31 a 8, y los «no encontré» falsos subieron de 2 a 6 (B39 y L01 a L05).

| Qué sigue fallando | Ejemplo | Arreglo propuesto, **sin aprobar** |
| --- | --- | --- |
| **Escribe la búsqueda como texto en vez de hacerla**, y la persona la ve | L03 y L05 | Reconocerla en cualquier parte de la respuesta y en cualquier vuelta |
| **Se rinde rápido:** dice que no encontró sin buscar en los documentos | L01 y L04 | Exigir la búsqueda en documentos antes de negar, y contar lo relacionado |
| **Concluye con una sola medición** | B54: el metano sí pasó el límite en 2023 | Comparar con todas las mediciones del sitio |
| **Manda a secciones de la página que ninguna fuente nombra** | B39: «Descargas» y «Exportar datos» | Quitar las secciones sin fuente |
| **Afirma algo que los datos consultados no dicen** | B07: «88 departamentos», y son 88 sitios. B10: gases que el lugar no tiene. B05: ofrece promedios que no existen para Caldas | Comprobar totales, gases y lo que se ofrece contra lo consultado |

RC4.1 y S04, que no cuentan en la nota, responden «No pude completar la consulta».

**Lo que se aprendió:**
- **Lo que hace el código es más firme que lo que se le pide al modelo.** Varias instrucciones funcionaban con Haiku y `gpt-oss-120b` no las seguía: hubo que pasarlas a código. William llegó a lo mismo con B39 en la [[Auditoría de las preguntas A0]].
- **Un cambio pequeño en un texto que lee el modelo afecta casi todo.** Cambiar la descripción de la herramienta de clima dañó una pregunta de otro tema (S04), y pedir «habla en pasado de lo que ya pasó» hizo que dijera «COLFLUX fue un proyecto». Los dos se corrigieron.
- **Los arreglos deben ser generales** y probarse con preguntas que no estén en el banco (decisión de Juan).
- **JEV también sirve para revisar si una guía de la wiki responde lo que piden:** acertó 28 de 30. Con eso, el bot dejó de dar los pasos de un trámite como si fueran de otro.

**De la [[Auditoría de las preguntas A0]] de William, en la rama ya se atendió:** la frase automática del diccionario (solo sale con un sitio consultado), la sesión para descargar el Excel (S02), los registros del mismo lugar (ahora se responde por nombre y municipio) y los nombres internos de herramientas. **Sigue abierto:** el origen del valor de CH₄ de 68,5 µmol/m²/s.

**Pruebas automáticas:** 3.906 pasan, 26 se omiten y ninguna falla.

**Antes de llevarlo a producción:** confirmar cuánto guarda TypeSafe las preguntas, avisar en el chat y en Telegram que la pregunta se envía a ese servicio, y pasar la revisión de datos personales. A TypeSafe van la pregunta, la anterior si la persona inició sesión y fragmentos públicos de la wiki; nunca archivos subidos ([[Preguntas abiertas]]).

## Proveedores de LLM y capacidad

- **En producción** (lo confirmó [[Daniel Ubaque]] en la [[2026-12-02 Revisión de la plataforma]]): **Cerebras es el principal**, se usa por API con créditos, y el código cambia solo a Groq si se le acaban los tokens. El consumo empezó con el ejercicio de Telegram, en noviembre de 2026.
- Configuración recomendada en las specs: **`LLM_PROVIDER=cerebras`, `LLM_RESPALDO=groq,gemini`**. Groq y Cerebras usan `gpt-oss-120b`; Gemini, `gemini-3.5-flash-lite`. También hay adaptadores para Anthropic y Ollama.
- **`FailoverProvider`:**
  - no reintenta, con un tiempo máximo de 45 s;
  - ante cuota agotada, error 5xx, falla de conexión o error 400, pasa al siguiente proveedor;
  - después de un 429, deja ese proveedor en pausa el tiempo que pida (20 s por defecto, máximo 120);
  - si todos fallan, avisa que el servicio está saturado.
- **Imágenes:** Gemini (`IMAGE_MODEL`), con la capa gratuita. "Jin" = Gemini, confirmado en el código y por Dani. **Gemini mira la foto antes de que la persona la describa**, así queda una conclusión propia con qué contrastar la descripción.
- **Barreras de tema: solo en el prompt.** El `SYSTEM_PROMPT` le pide declinar lo que no sea de COLFLUX, pero no hay nada en el código que lo haga cumplir, y en la práctica el chat responde cualquier cosa, por ejemplo historia o código en Python, gastando tokens. Solo se filtran los archivos que no tienen que ver con el proyecto. Juan lo confirmó con Dani el 2 de diciembre de 2026 ([[2026-12-02 Revisión de la plataforma]]).
- **Capacidad real con planes gratuitos:** **unas pocas preguntas por minuto.** Cerebras permite unas 5 peticiones por minuto, Groq unos 8.000 tokens por minuto, y Gemini respondía 503 "alta demanda". Para más capacidad hay que pagar. Antes de estos cambios había esperas de 55 a 120 s.
- `temperature=0`, para que la misma pregunta dé la misma respuesta.

## Costo por llamada (tokens)

- Medido antes: sistema 538 + herramientas 1.535 = **2.314 tokens por llamada**, y una pregunta encadena varias llamadas.
- **`ToolRouter`** compara la pregunta con la descripción de cada herramienta usando el modelo de embeddings local, y solo declara las **3 más parecidas**. Algunas herramientas se declaran siempre, como `listar_sitios`. Con eso el costo fijo bajó a **941 tokens por llamada**.
- Se probó quitar las declaraciones de herramientas después del primer turno y **se descartó**: el modelo empezaba a inventar resultados.
- ⚠️ **La cifra de 941 tokens ya no vale** (revisado el 7 de diciembre de 2026, commit `633e716`): el prompt del sistema creció a 4.314 caracteres, unos 1.100 tokens estimados, y desde la segunda vuelta se declaran las 11 herramientas. El conteo real ya se midió: está en [[#Línea base A0 (diciembre de 2026)]].
- Los saludos y las preguntas frecuentes se responden con textos fijos, sin llamar al modelo.
- Hay **trazas en el registro**: cada herramienta queda con sus argumentos y su resultado, y cada llamada al modelo con su costo. En `main` no hay un tablero ni métricas agregadas; lo que ya cambió en la rama está en [[#Medición propia de tokens y costo]].
- **En `main`, el costo del registro es una estimación**: `openai_compatible.py` divide los caracteres entre 4 antes de llamar. Los proveedores devuelven el conteo real en cada respuesta (`usage`; en Gemini, `usage_metadata`), pero **el código de `main` no lo lee** (revisado el 7 de diciembre de 2026, commit `633e716`). En la rama `feat/linea-base-bot` ya se lee.

### Medición propia de tokens y costo

Decisión de Juan, 7 de diciembre de 2026. El estado de cada punto es del 21 de diciembre de 2026 (Juan). «Hecho en la rama» quiere decir que está en `feat/linea-base-bot`, sin fusionar ni desplegar ([[#Motor modular (21 de diciembre de 2026)]]).

1. **Leer el conteo real** de cada respuesta: tokens de entrada y salida, modelo, proveedor y latencia.
   - ✅ **Hecho en la rama:** conteo real por llamada.
2. **Sumar por turno y por conversación** en el orquestador, contando las llamadas extra a herramientas y los cambios de proveedor cuando uno falla.
   - ✅ **Hecho en la rama:** suma por conversación.
3. **Guardar cada llamada** en una tabla propia de la base del asistente, con la conversación, el canal y, si es una corrida de evaluación, su identificador.
   - ✅ **Hecho en la rama:** queda el registro de cada llamada.
4. **Calcular el costo** con una tabla de precios por modelo en configuración, no en el código.
   - ✅ **Hecho en la rama:** precios en configuración. Falta agregar el del modelo de imágenes.
5. **Mostrarlo al cerrar el chat solo al equipo** (chat web con sesión de administrador). A las comunidades no se les muestra; en Telegram queda solo en el registro.
   - ⏳ **Pendiente:** mostrar el consumo al equipo queda para Grafana, junto con el tablero.
6. **Totales diarios y alerta** por umbral configurable. El tablero lo arma Grafana leyendo la tabla ([[Infraestructura y proveedores de IA#Monitoreo: Prometheus y Grafana frente a Langfuse]]).
   - ✅ **Hecho en la rama:** alerta diaria, que ahora incluye el modelo de imágenes (esto último, en `feat/arquitectura-modular`).
   - ⏳ **Pendiente:** el tablero, que queda para Grafana.

**Antes de desplegar** hay que revisar los umbrales de la alerta y agregar el precio del modelo de imágenes ([[Pendientes]]).

### Evaluación con banco de preguntas y modelo juez

Decisión de Juan, 7 de diciembre de 2026.

> [!info] Estado al 21 de diciembre de 2026 (Juan)
> - **Hecho, en ramas y sin fusionar** ([[#Motor modular (21 de diciembre de 2026)]]): banco versionado, corrida, juez JEV, segunda opinión e informe. Lo del 28 de diciembre está en [[Banco de evaluación#Cambios del 28 de diciembre de 2026]].
> - **Cómo se corre:** cada corrida evalúa una sola arquitectura y deja registrado cuál fue.
> - **Alcance:** solo mide el chat. No mide archivos, imágenes ni grupos.
> - **Sin hacer:** la gráfica de precisión frente a costo y la corrida automática en cada pull request.

**Para qué:** justificar con datos **cada cambio** al motor (prompt, herramientas, enrutador, orquestador) y **la elección de un modelo frente a otro**. Cada decisión queda respaldada por una corrida comparable con la anterior. Es también la mitigación del riesgo que nombra el Anexo 2: "respuestas poco precisas que afecten la credibilidad".

- **Banco de preguntas versionado** en el repositorio. Cada pregunta lleva la respuesta esperada o los criterios para calificarla, su categoría (tema, tipo de entrada, herramienta que debería usar) y su fuente. El banco está en [[Banco de evaluación]] (118 preguntas, 9 de diciembre de 2026). Parte de la batería de 55 preguntas que compartió Dani ([[Batería de pruebas del asistente]]); se le suman preguntas fuera de tema, que el bot debe rechazar, y términos del diccionario de campo.
- **Decisión del frente de IA (9 de diciembre de 2026):** el banco vive en `ia-functions`, con los valores esperados incluidos, porque los datos que consulta el asistente son públicos. Por la misma razón, el revisor puede ser un modelo externo.
- **Cambio del revisor (línea base A0, diciembre de 2026):** se había decidido usar Claude Opus por API. Al final el juez es **JEV, de TypeSafe**: contesta preguntas de sí o no y una regla fija da el resultado. **Claude, con la suscripción, da una segunda opinión** sobre las mismas respuestas, y los desacuerdos se revisan a mano (sobre quién hizo la calibración, ver «Calibración» más abajo).
- **Aprobado por todo el equipo (9 de diciembre de 2026):** la comparación de arquitecturas, el flujo de evaluación y la regla de decisión. El código va en una rama nueva de `ia-functions`, y las primeras corridas iban a usar los datos de demostración del backend ([[2026-12-09 Reunión semanal del equipo]]). A0 terminó usando una copia congelada de la API pública.
- **Corrida:** el banco completo contra una configuración (modelo, prompt, versión del código). Las respuestas, los tokens, el costo y la latencia van a la misma tabla de la medición, marcados con el identificador de la corrida.
- **Juez:** un modelo distinto del evaluado, con temperatura 0 y una rúbrica fija: exactitud frente a los datos de la plataforma, herramienta correcta, unidades, rechazo de lo que no es del proyecto y claridad para la comunidad.
- **Calibración:** sirve para comprobar que el juez coincide con otra revisión; si no coincide, se ajusta la rúbrica antes de confiar en él. La decisión decía que una persona calificaría una parte del banco. **Corrección (Juan, 21 de diciembre de 2026): la hizo Claude, no una persona.**
- **Resultado:** gráfica de **precisión frente a costo** por configuración y un informe corto por corrida. La primera corrida, con el modelo actual, es la **línea base**.
- **Más adelante:** correr el banco automáticamente en cada pull request que toque el prompt, las herramientas o el modelo.
- **Whisper va aparte:** se evalúa con audios de referencia y su tasa de error por palabra ([[#Transcripción con Whisper]]).

### Línea base A0 (diciembre de 2026)

Es la primera corrida: el bot actual con `gpt-oss-120b` en Cerebras, 3 veces por pregunta, sobre una copia congelada de la API pública (11 de diciembre). Juan la presentó en la [[2026-12-15 Reunión semanal del equipo]]. El código está en la rama `feat/linea-base-bot`, que ya está en GitHub (commit `5dff5a3`, revisado el 15 de diciembre). Ojo: **fusionar a `main` despliega a producción**.

**Precisión: 63,1 %** (el valor real está probablemente entre 53,6 % y 71,6 %), sobre 102 preguntas: 64 correctas, 16 parciales y 22 incorrectas. Contando las parciales, el 78,8 % es aceptable. Las otras 16 preguntas del banco quedaron fuera por falta de insumos o porque siguen en prueba.

| Categoría | Precisión |
| --- | --- |
| Fuera de alcance | 92,9 % |
| Datos | 73,7 % |
| Herramienta | 71,4 % |
| En el límite | 53,3 % |
| Proyecto | 48,0 % |
| Mixtas | 12,5 % |

**Qué falla.** Son 38 preguntas, y 37 fallan igual en las tres repeticiones: son problemas concretos, no azar.

| Causa | Preguntas |
| --- | --- |
| Wiki | 9 |
| Datos y promedios | 6 |
| Preguntas mixtas | 6 |
| Homónimos | 5 |
| Diccionario y claridad | 5 |
| Conversación, registro y sesión | 4 |
| Respuestas fijas | 2 |
| Filtro de tema | 1 |

**Consumo:**

| | Bot (Cerebras) | Juez (JEV) |
| --- | --- | --- |
| Costo | USD 1,23 por 339 respuestas | USD 0,19 por 5 rondas |
| Tokens | Por pregunta, 9.560 de entrada y 360 de salida | Unos 2.900 por respuesta calificada |
| Tiempo | La mitad responde en 1,3 s o menos; el 95 %, en 8,8 s o menos | — |

- **La entrada es el 93 % del costo del bot.** Ahí está el ahorro que buscan A1 y A2.
- Los precios por token están por confirmar en los paneles de los proveedores.

**Qué tan confiable es el juez:** coincide con la segunda opinión de Claude en el **91,2 %** (93 de 102); la meta era 85 %. Empezó en 81,4 % y subió al corregir el banco y el juez **con esas mismas respuestas**, así que faltaba comprobarlo con respuestas nuevas. **28 de diciembre de 2026:** con respuestas nuevas de `un-agente` coincidió con Claude Opus en el **89,2 %** en una corrida en el **81,2 %** en otra y en el **89,2 %** en la última. Cumplió la meta en dos de tres, así que **todavía no es estable**. Falta la revisión amplia de una persona ([[Banco de evaluación#Qué tan estricto es el juez con la claridad]]).

> [!warning] Cómo leer el 63,1 %
> El primer juicio dio 51,0 %. Subió porque el banco y el juez exigían de más en varias preguntas. Las respuestas son las mismas: **el bot todavía no ha mejorado**.

**Comparación con las corridas que siguen:** [[Banco de evaluación#Avance de las corridas]].

**Detalle** (artefactos de Claude; los privados solo los abre quien tenga acceso):
- [Resumen de A0 y reparto](https://claude.ai/artifact/PnoUcr183up2Gb4aMZQBPi)
- [Informe completo de A0](https://claude.ai/artifact/TRXqtCzaU6NHhDsSCWg6zR) (privado)

Los errores que aparecieron al correrla están en [[Hallazgos de seguridad y calidad#Hallazgos de la línea base A0]].

## RAG y embeddings

- **Parámetros de producción** (documento de Dani, 9 de diciembre de 2026): 8 fragmentos recuperados con parecido mínimo de 0,78 (el código trae 4 y 0,3); fragmentos de 900 caracteres, máximo 1.400, con 150 de solapamiento ([[Batería de pruebas del asistente#Parámetros de producción]]).
- **Fragmentación** por párrafos completos. Si un párrafo es muy largo se corta por frases, y el solapamiento son las frases finales del fragmento anterior.
- **Embeddings:** el código ya soporta **`multilingual-e5-base`** (768 dimensiones, con los prefijos `query:` y `passage:`). La spec `embeddings-espanol.md` lo midió así: con `all-MiniLM-L6-v2`, el fragmento correcto quedaba en 2.º o 3.º lugar; con e5, 5 de 6 preguntas lo ponen de primero. Al cambiar de modelo, la base se reindexa sola al arrancar.
  - El valor por defecto en `config.py` y en `.env.example` sigue siendo MiniLM, pero **en producción corre `multilingual-e5`**. Lo confirmó Dani el 2 de diciembre de 2026, y dijo que los fragmentos son de unos 900 caracteres.
  - El modelo e5 pesa más de 1 GB y se descarga en cada despliegue, porque no hay volumen de caché.
- **No hay índice vectorial:** cada búsqueda recorre la tabla completa.
- **No hay búsqueda híbrida.** Las specs dicen que es un pendiente: los embeddings no distinguen términos exactos, como códigos de sitio o fórmulas químicas. La solución propuesta es combinarlos con la búsqueda de texto en español de PostgreSQL. 👉 **Es uno de los aportes que puede hacer el frente de IA.**
- **Fuentes del RAG:**
  - **la wiki** (`colflux.github.io/context`): todas sus páginas y los PDF que enlaza, sincronizados cada 24 h, recalculando solo lo que cambió. Cómo funciona (`app/domain/services/wiki.py`, verificado el 2 de diciembre de 2026):
    - **queda guardada en la base:** los fragmentos y sus vectores van a `document_chunks`. En cada pregunta solo se calcula el vector de la pregunta;
    - la sincronización corre en segundo plano y la dispara `buscar_documentos` cuando ya pasaron 24 h (`WIKI_INTERVALO_HORAS`). Descarga `search/search_index.json` de MkDocs y los PDF enlazados, compara los fragmentos con los guardados y solo recalcula los vectores de las páginas que cambiaron; las que desaparecen se retiran;
    - **decisión (decisión de Juan, 7 de diciembre de 2026): indexar solo las secciones públicas** de la wiki: `conocimiento/`, `social/`, `faq/`, `guias/`, `institucional/` y `roles/`. Quedan fuera `requisitos/`, `arquitectura/`, `personal/`, `gestion/`, `roadmap/` y `marca/`, que son de trabajo del equipo y describen la infraestructura. Se puede hacer filtrando por la ruta de cada documento del `search_index.json`, con la lista de secciones permitidas en una variable de entorno. **Hecho en la rama** (22 de diciembre de 2026, variable `WIKI_SECCIONES`), sin desplegar: qué queda dentro está en [[Wiki COLFLUX#Qué puede leer el asistente]];
    - el contador de 24 h vive en memoria, así que **cada reinicio del contenedor vuelve a descargar toda la wiki y sus PDF** con la primera pregunta. No recalcula vectores si nada cambió;
  - el **diccionario de campo** (colección `dictionary`; **en producción está la v2**, con reglas cuantitativas, respuesta de Juan, 7 de diciembre de 2026). No es el glosario de Whisper: es un Excel que se carga con `app/scripts/cargar_diccionario.py`, una fila por término, con las columnas Observación de campo, Definición ecológica, Variable asociada, Variable secundaria, **Regla cuantitativa** e Interpretación. La v2 es la que trae llenas las reglas cuantitativas, y hay que verificar qué versión está cargada en producción;
  - los **archivos subidos desde el chat**.
- **Consulta anticipada del diccionario:** antes del primer turno, se le pasan al modelo hasta 2 términos con parecido ≥ 0,86, o cuyas palabras aparezcan en la pregunta.
- **Reglas del diccionario evaluadas por código:** por ejemplo, "CH₄ ≥ 0,0735 µmol/m²/s" corresponde a "olor a huevo podrido". La frase la agrega el código, sin convertir unidades.

## Herramientas del agente

| Herramienta | Dónde vive | Qué hace |
| --- | --- | --- |
| `listar_sitios` | MCP | Sitios con y sin mediciones, por departamento, municipio o vereda; búsqueda por nombre normalizado, id o coordenada |
| `consultar_promedio`, `consultar_ultima_medicion`, `consultar_mediciones` | MCP | Flujos, biomasa y COS por sitio, vereda, municipio, departamento o coordenada. **Nunca promedian unidades distintas** |
| `consultar_datos_campo` | MCP | Materia orgánica muerta y variables ambientales, con filtro de fecha (día, mes o año) |
| `buscar_documentos`, `buscar_diccionario` | Local (RAG) | Búsqueda semántica |
| `consultar_archivos_subidos` | Local | Lista, lee o busca texto exacto en los archivos subidos |
| `registrar_medicion` → «confirmo» → `guardar_medicion` (oculta) | Local | **Mediciones dictadas por chat**, con nivel reportador. Se guardan en `mediciones_chat` con estado `pendiente_etl`; **no llegan todavía a la plataforma** |
| `consultar_mediciones_chat` | Local | Consulta y exporta las mediciones dictadas |
| `consultar_observaciones_grupo` | Local | Fotos y descripciones de los grupos de Telegram. Exige sesión |

- Patrones que vale la pena reutilizar:
  - **herramientas "ocultas"** que solo ejecuta el orquestador después de que la persona escribe «confirmo»;
  - **consultas encadenadas** (`consultar_tambien`);
  - el orquestador **saca las filas que se van a exportar a Excel antes de que lleguen al modelo**.
- El Excel queda en el bucket, bajo `descargas/`, con un enlace temporal de 1 hora.

### Mediciones dictadas por chat

**El flujo lo decide el frente de IA** (respuesta de Juan, 7 de diciembre de 2026). Así está hoy, según el código de `ia-functions` (commit `633e716`, revisado el 7 de diciembre de 2026, `app/adapters/tools/mediciones_chat_tool_provider.py`); va a cambiar:

- **Quién registra:** solo una sesión con nivel reportador o superior, verificada con el backend.
- **Mínimos:** sitio, fecha, gas, valor, unidad y condición de luz, los mismos que para subir flujos. Las coordenadas se piden solo si el sitio no existe en la plataforma.
- **Confirmación:** el modelo propone y la herramienta que escribe solo corre cuando la persona escribe «confirmo».
- **Dónde queda:** en la tabla `mediciones_chat` de la base del asistente, con estado `pendiente_etl`. **Nada cambia ese estado:** no hay validación, ni endpoint en el backend, ni paso a la plataforma. No aparece en el mapa.
- **Quién la ve:** `consultar_mediciones_chat` **no pide sesión** y devuelve latitud, longitud y el nombre de quien registró. Con la decisión de mostrar solo la zona (ver [[Hallazgos de seguridad y calidad]], hallazgo 7), esto también hay que ajustarlo.
- **Fotos de una medición:** van por la subida de archivos; se guardan como archivo y no crean una medición.
- **Lo que falta diseñar:** quién valida y con qué reglas, cómo se marca el origen (chat), cómo pasa a la base de la plataforma y qué se muestra mientras tanto.

## Subida de archivos desde el chat

Requiere nivel reportador o superior, verificado contra `GET /api/auth/me/` del backend.

1. **Descripción:** el modelo decide si tiene que ver con COLFLUX.
2. **Lugar:** coordenadas dentro de Colombia, o municipio y departamento.
3. **Archivo:** de hasta 25 MB (15 MB si es imagen):
   - se descartan los duplicados por su hash sha256;
   - se extrae el texto (PDF, docx, xlsx, CSV, txt), o se revisa la imagen con Gemini;
   - se verifica que coincida con la descripción;
   - si son datos, se validan contra los campos obligatorios del ETL (`GET /api/etl/campos-destino/`).
- **Ubicación con su origen:** el lugar escrito, el **GPS del EXIF** de la foto y la **geolocalización del dispositivo**. Esta última solo funciona con HTTPS, que ya está activo, así que conviene verificar que funcione.
- **Excel grandes** (por ejemplo, IDEAM con 12.558 filas): no se indexan enteros. Se hace una **revisión automática** (`perfil_datos.py`) que reporta valores sin dato, unidades mezcladas, atípicos, condición de luz que no cuadra con la hora, nombres escritos de varias formas, etc. **Esta revisión podría ser la validación previa del ETL** ([[Carga de datos y plantillas]]).
- **Todo lo subido queda abierto a cualquiera que pregunte** (verificado en el código el 2 de diciembre de 2026):
  - el texto se indexa en la colección compartida (`documents` o `dictionary`) sin columna de dueño, y la búsqueda solo filtra por colección;
  - con el texto se indexan las ubicaciones (`_ubicacion` y `_info` en `carga_documentos.py`): el lugar escrito, el GPS de la foto y **las coordenadas del dispositivo de quien subió el archivo, con su precisión en metros**;
  - `consultar_archivos_subidos` no pide sesión. Sin argumentos lista **todos** los archivos subidos con el comienzo de cada uno, así que un usuario anónimo de la web o de Telegram puede pedir la lista completa;
  - el nombre de quien subió el archivo no se indexa, solo va en los metadatos del bucket;
  - el enlace a las imágenes está abierto a propósito; el original de los documentos solo lo descargan reportadores.

  **Decisión (respuesta de Juan, 7 de diciembre de 2026):** todos pueden consultar, pero se muestra la **zona** del reporte (por ejemplo, Chingaza) y no las coordenadas del dispositivo.
- Limitaciones: los datos subidos quedan como texto consultable, no como mediciones. No hay OCR para PDF escaneados. Tampoco hay forma de borrar un archivo desde la plataforma.

## Bot de Telegram y grupos de observación

- [@COLFLUXBOT](https://t.me/COLFLUXBOT) usa el mismo `/chat` que la web. Consulta Telegram periódicamente (sin webhook), con un tope de 20 mensajes por hora por persona.
- Avisa por correo si se cae; Telegram falló durante horas el 17 de noviembre de 2026.
- **Grupos de observación** (el ejercicio de fotos que se mencionó en las reuniones):
  - el equipo envía fotos al grupo y cada persona las describe **en privado** con el bot, con las preguntas del instrumento (`app/data/preguntas_foto.csv`) o en descripción libre (PR del 2 de diciembre de 2026);
  - **los audios se transcriben con faster-whisper** (`small`, int8, en CPU, confirmado en producción por respuesta de Juan, 7 de diciembre de 2026; Dani lo describió como "el modelo más básico" y quiere uno mejor para las entrevistas de campo). Detalle en [[#Transcripción con Whisper]];
  - el equipo revisa y corrige con `/transcripcion` y `/corregir`, y se conserva la versión de Whisper para medir su error;
  - los audios se borran a los 5 días y la transcripción se queda;
  - se exporta a Excel por sitio.
- **Identidad sin inicio de sesión:** el bot identifica a cada persona por su id de Telegram (`telegram-<id>`) y no le manda ningún token a `/chat`, así que funciona como un usuario anónimo: consulta lo público, pero no puede subir archivos ni registrar mediciones. En el chat privado solo acepta texto. Las rutas internas `/grupos/*` sí exigen un secreto compartido entre el bot y la API (`X-Grupos-Token`), y los comandos de administración solo los usan los administradores del grupo. Las observaciones quedan a nombre del id y el nombre de Telegram, no de un usuario de la plataforma.
- Lo que falta: vincular la cuenta de la plataforma (para subir archivos y registrar mediciones desde Telegram; lo habitual es un código de un solo uso con `t.me/<bot>?start=<código>`) y usar webhook ahora que hay HTTPS.

### Transcripción con Whisper

> [!note] Lo que vio el equipo de datos (22 de diciembre de 2026)
> Al revisar las transcripciones del ejercicio de Telegram, [[Martín Otálora]] contó que Whisper va bien con las palabras comunes y mal con los términos científicos: «micorrizas» quedó como «micro risas». Preguntó si se puede entrenar o si conviene un modelo más grande. Las opciones para probar están abajo ([[2026-12-22 Reunión semanal del equipo]]).

Según `telegram_bot/transcriptor.py` (verificado el 2 de diciembre de 2026):

- **Configuración:** `language="es"`, `beam_size=5`, `vad_filter=True` (quita los silencios) y `condition_on_previous_text=False`. Modelo `small` en int8 sobre CPU (`WHISPER_MODELO`, `WHISPER_HILOS`).
- **Glosario** (`glosario_campo.txt`): 258 términos. Los 56 marcados con `*` siempre van en el contexto (`initial_prompt`, máximo 700 caracteres).
- **Segunda pasada por parecido de texto, no por probabilidad:** cada palabra de la transcripción, y cada par de palabras seguidas, se compara con el glosario (`difflib`). Si un término se parece al menos en un 80 % sin coincidir exacto ("turbeira" → "turbera", "un dado" → "inundado"), Whisper vuelve a oír el audio con hasta 25 términos sugeridos. Solo cuentan palabras de 5 letras o más. No se reemplaza texto a mano: Whisper decide al volver a oír.
- **Correcciones:** el equipo corrige con `/transcripcion` y `/corregir`. Se guardan en `transcripcion_corregida` y `corregida_por`, y se conserva la versión de Whisper.

> [!bug] El glosario solo ayuda en los primeros 30 segundos de cada audio
> Whisper trabaja por ventanas de 30 s. Con `condition_on_previous_text=False`, faster-whisper borra el contexto después de la primera ventana (`transcribe.py`, `prompt_reset_since`), así que el `initial_prompt` con el glosario **solo aplica a los primeros 30 s de habla**. La segunda pasada tiene el mismo límite. Juan lo revisó en faster-whisper 1.1.1; el proyecto usa la 1.2.1 y hay que confirmarlo ahí.

**Propuesta (por evaluar antes de aplicar):**
1. Pasar el glosario por `hotwords` en lugar de `initial_prompt`. faster-whisper pone las `hotwords` al comienzo del contexto de **todas** las ventanas. El límite es el mismo (~223 tokens), así que no agranda el glosario. Iría detrás de una variable nueva, apagada por defecto.
2. Elegir los términos según el `sitio` de cada grupo, más los generales.
3. Disparar la segunda pasada también cuando haya palabras de baja confianza (`word_timestamps=True` da la probabilidad de cada palabra).
4. Proponer términos nuevos para el glosario a partir de las diferencias entre `transcripcion` y `transcripcion_corregida`, con aprobación humana y por PR. No corregir el texto después de transcribir, porque puede dañar palabras correctas.
5. No limpiar el ruido por defecto: Whisper se entrenó con audio ruidoso y los filtros suelen dejar artefactos. Solo normalizar el volumen, y probar quitar el ruido si la evaluación lo justifica.

**Cómo evaluarlo:** audios reales con transcripción revisada, comparando lo actual, `hotwords`, `hotwords` con glosario por sitio, segunda pasada por baja confianza y un modelo más grande. Las métricas son el WER, el porcentaje de términos del glosario bien escritos, los términos que aparecen sin haberse dicho y el tiempo por minuto de audio.

## Lo que falta (verificado en el código)

La lista describe `main`. Si algo ya está hecho en una rama, se indica.

- **Barreras de tema** (responder solo sobre COLFLUX): solo una instrucción en el prompt, que el modelo no cumple. En la rama ya hay un filtro con JEV, y en la última corrida el bot respondió bien 14 de las 15 preguntas fuera de tema; la otra, B44, quedó parcial ([[#Un solo agente (28 de diciembre de 2026)]]).
- **Mapeo de columnas con IA:** las herramientas están en la rama `feature/test-vivi`, sin integrar a `main` ([[Carga de datos y plantillas#Dónde entra la IA]]).
- **Evaluación automática de las respuestas:** no existe en `main`. En la rama `feat/linea-base-bot` ya está, solo para el chat ([[#Evaluación con banco de preguntas y modelo juez]]); falta que corra sola en cada pull request.
- **Evaluación de Whisper:** no existe, tampoco en las ramas.
- **WhatsApp:** no existe.
- **Búsqueda híbrida e índice vectorial:** no existen.
- **Pruebas automáticas:** no existen en `main`. En la rama `feat/arquitectura-modular` ya las hay ([[#Motor modular (21 de diciembre de 2026)]]).
- **Las mediciones del chat no llegan a la plataforma**, porque el backend no tiene un endpoint de escritura con campo de origen.
- **Consentimiento y Habeas Data** (F58): no existen.
- **OCR:** no existe.
- **Observaciones cualitativas como registros estructurados** (F63): hoy viven solo en los grupos de Telegram.
- **El enrutador de herramientas solo mira la pregunta**, no el historial, así que un seguimiento como "¿y el promedio?" puede quedar mal enrutado.
- **La caché geográfica del MCP no caduca.**
- **Retención de las conversaciones:** la tabla `messages` guarda cada turno para siempre (quién, rol, texto completo, herramientas usadas y fecha). No hay borrado, vencimiento ni forma de pedir que se borre el historial. El modelo solo usa los últimos 6 turnos, pero en la base queda todo. En cambio, los audios de los grupos se borran a los `GRUPOS_DIAS_AUDIO` días y los Excel del chat a los 7 días.
- **Las propuestas de `pending_confirmations` no vencen:** un «confirmo» escrito días después guarda una propuesta vieja. Al confirmar solo se marca `resolved = true`; nunca se borran. Esa tabla la usa solo `registrar_medicion` → `guardar_medicion`.
- **La tabla `conversations` no tiene uso:** se crea en `app/db/session.py`, pero ninguna parte del código la lee ni la escribe.
- **Las trazas solo quedan en los registros del contenedor** (herramienta, argumentos y los primeros 400 caracteres del resultado), no en la base.
- **La protección contra unidades mezcladas solo cubre flujos**, no biomasa ni COS.

## Hallazgos de riesgo

> [!bug] 1. El historial del chat no está protegido (privacidad)
> `GET /chat/historial?usuario=X` (`app/api/routes.py:147`) devuelve los mensajes recientes de **cualquier** usuario sin autenticación, porque `usuario` lo manda el cliente. Pasa algo parecido con `POST /chat` y `usuario=X`: se puede escribir dentro de la conversación de otra persona. Las personas sin sesión comparten el historial `anonimo`; la spec lo reconoce y dice que "se corrige aparte". En Telegram el usuario es `telegram-<id>`. **Juan no lo verificó en producción** (la prueba se bloqueó por permisos). Hay que confirmarlo con [[Daniel Ubaque]] antes de ampliar el bot.

> [!success] 2. ~~Probable falla del chat en HTTPS~~ (descartado)
> El código hacía pensar que el frontend llamaba a `http:/ia/chat`, pero el chat funciona en producción (Juan lo confirmó el 3 de diciembre de 2026).

> [!warning] 3. Otros
> - `POST /ingest` no tiene autenticación en el código; en producción solo lo cierra nginx (`return 403`).
> - CORS permite cualquier origen (`allow_origins=["*"]`).
> - `/descargas/excel` y `/documentos/imagen` son públicos a propósito: dan enlaces temporales de 1 hora.

## Cómo encaja con las líneas de trabajo de IA

| Línea de trabajo | Qué existe | Qué falta (espacio de aporte) |
| --- | --- | --- |
| 1. Integración con APIs de IA | 5 proveedores con respaldo, sin reintentos y con pausas | Plan de pago o capacidad, y decidir qué proveedor queda como principal |
| 2. Flujo RAG | Wiki + diccionario + archivos, con sincronización y depuración | Evaluación sistemática de la calidad de recuperación |
| 3. Embeddings y búsqueda híbrida | e5 multilingüe, en producción | **Búsqueda híbrida (pgvector + texto en español de PostgreSQL), índice vectorial y vocabulario local** |
| 4. Tool calling | 9 o más herramientas, MCP, patrón confirmar/ocultas | Escritura real en el backend; enrutador que tenga en cuenta el historial |
| 5. Contexto e historial | Historial por usuario, con ventana de tiempo | **Identidad verificada en el historial (hallazgo 1)** y control del tamaño |
| 6. Latencia y tokens | **En `main`:** trazas en el registro, con el costo estimado. **En la rama:** conteo real, suma por conversación, registro de cada llamada y alerta diaria ([[#Medición propia de tokens y costo]]) | Fusionar y desplegar la medición; **tablero en Grafana, consumo visible para el equipo e informes periódicos** |
| 7. Lineamientos éticos | Audios que se borran a los 5 días; descripciones en privado | **Consentimiento, Habeas Data y lineamientos escritos** |
| Transversal | **En `main`:** nada. **En las ramas:** pruebas automáticas ([[#Motor modular (21 de diciembre de 2026)]]) y evaluación del chat con banco versionado y modelo juez ([[#Evaluación con banco de preguntas y modelo juez]]) | Fusionar las ramas, **correr la evaluación en cada pull request** y **barreras de tema con un orquestador** (ver la propuesta abajo) |

## Propuesta de orquestador (2 de diciembre de 2026)

Salió de la [[2026-12-02 Revisión de la plataforma]], a partir de una idea de [[William Herrera]] y de lo que propuso Juan:

1. **Detectar el tipo de entrada por código** (texto, imagen, audio, video, PDF, DOCX), sin gastar modelo.
2. **Filtro de tema:** si la pregunta no es del proyecto, responder que solo se puede ayudar con COLFLUX. Conviene hacerlo con un clasificador barato, no con el LLM principal; el candidato que propuso Juan es **JEV, de Typesafe**. Hoy la regla existe **solo en el prompt del sistema** y el modelo no la cumple.
3. **Clasificar la intención** y pasarla a un **agente especializado** por tipo de tarea. Un solo agente con muchas funciones pierde precisión.
4. **Indexar las descripciones de las herramientas MCP**, para no mandarlas todas. El `ToolRouter` ya hace algo parecido con las 3 herramientas más parecidas.
5. **Un agente auditor** que revise las conversaciones y reporte las fallas, como palabras locales que no entendió.
6. **Métricas por tipo de entrada** (texto, audio, video), para priorizar lo que más llega.

El primer entregable es un **diagrama de flujo**. Ojo con el costo: cada paso extra gasta tokens ([[Daniel Ubaque]]).

La comparación con la arquitectura actual y el diseño de cómo medirlas (corridas A0 a A3, banco, métricas y regla de decisión) están en [[Documentos#Comparación de arquitecturas]] (7 de diciembre de 2026). Agrega una salida «dudosa o mixta» hacia el agente general, para que una intención mal clasificada no deje al agente sin la herramienta correcta.

**Estado al 28 de diciembre de 2026** (Juan). Todo está en una rama, no en `main` ([[#Un solo agente (28 de diciembre de 2026)]]):

| Punto | Qué existe | Qué falta |
| --- | --- | --- |
| 1. Tipo de entrada | El motor modular ya separa seis entradas | Audio y video no están entre ellas. El audio de Telegram se transcribe antes, con Whisper |
| 2. Filtro de tema | Hecho en la rama, con JEV | Medirlo aparte (A1) y desplegarlo |
| 3. Intención y agentes especializados | Hecho y medido: **43,1 %**, peor que la línea base. El clasificador se conservó, pero solo para escoger las herramientas de un único agente | Decidir con William si se retoma |
| 4. Selección de herramientas | En `un-agente`, por los temas que detecta JEV, que también ve la pregunta anterior si la persona inició sesión. En `main` sigue el `ToolRouter` | Desplegarlo |
| 5. Agente auditor | Nada: no hace parte de lo entregado | El agente completo |
| 6. Métricas por tipo de entrada | Nada: no hacen parte de lo entregado | Las métricas completas |

El clasificador de intención y los agentes especializados se midieron juntos el 21 de diciembre de 2026 ([[Banco de evaluación#Avance de las corridas]]).

## Dónde la wiki está desactualizada

| La wiki dice | El código dice |
| --- | --- |
| `ia-functions` no está desplegado en producción | Sí lo está, en `colflux.com/ia` |
| Las mediciones por chat responden `NO_DISPONIBLE` | Funcionan; se guardan en `mediciones_chat` |
| No hay transcripción de audio | Whisper en el bot de Telegram |
| Solo hay 4 proveedores de LLM | 5, con respaldo (también Cerebras) |
| Usa MiniLM | En producción corre e5 multilingüe (confirmado por Dani) |
| La guía de desarrollo local no menciona el servidor MCP ni `BACKEND_API_BASE_URL`, y la base del backend arranca vacía (solo migraciones) | Las herramientas de datos consultan la API del backend por MCP; para tener datos en local hay que correr `seed_ghg_data` (demostración) o restaurar `data/dump.sql` con `make db-restore`, que hoy no está en el repo (revisado el 9 de diciembre de 2026) |

Relacionado: [[Arquitectura y repositorios]] · [[Catálogo de funcionalidades y roadmap]] · [[Carga de datos y plantillas]]
