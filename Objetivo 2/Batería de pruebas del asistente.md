---
tipo: nota
fuente: "COLFLUX IA.pdf (diciembre de 2026, 26 páginas), compartido por Daniel Ubaque el 9 de diciembre de 2026"
---
# Batería de pruebas del asistente

Es el material que [[Daniel Ubaque]] quedó de compartir en la [[2026-12-07 Dudas COLFLUX]]. El documento se llama «Asistente de IA de COLFLUX: parámetros, batería de pruebas, información que usa y transcripción de audios». Está **fuera del vault**, en `D:\Documents\Colflux\COLFLUX IA.pdf`; aquí solo va el resumen y lo que implica para el flujo de evaluación ([[Motor de IA (ia-functions)#Evaluación con banco de preguntas y modelo juez]]).

## Qué trae

| Capítulo | Contenido |
| --- | --- |
| 1. Parámetros | Los valores de producción y para qué sirve cada uno (ver abajo) |
| 2. Batería de pruebas | 55 preguntas en 15 categorías, cada una con **lo que se espera** de la respuesta. También una batería corta de 12 y un repaso de 6, y las 9 corridas del 24 de septiembre de 2026 con tiempos y alertas |
| 3. Información que usa | El prompt del sistema completo, las 11 herramientas con su descripción, las respuestas fijas, el diccionario de campo (63 entradas, v2), las secciones de la wiki y la entrevista de ejemplo |
| 4. Whisper | Modelo y configuración, el glosario de 258 términos, cómo funciona en el bot y cómo se corrigen las transcripciones |
| Anexo A | El texto de los otros prompts: subida de archivos, validación de datos, imágenes y grupos de observación |
| Anexo B | Las respuestas de la última corrida completa (24 de septiembre de 2026, 18:54 UTC), con las herramientas usadas y el tiempo |

## Parámetros de producción

Datos que no estaban en las notas o que las precisan:

- **Modelo del chat:** `gpt-oss-120b` en Cerebras y Groq; `gemini-3.5-flash-lite` en Gemini.
- **Temperatura 0**, con una razón medida: con la del proveedor (1,0) el diccionario se consultaba 1 de cada 3 veces, y con 0, 3 de 3.
- **Fragmentos recuperados: 8, con parecido mínimo de 0,78.** Es el valor del `.env` de producción; el código trae 4 y 0,3.
- **Fragmentación:** 900 caracteres (máximo 1.400), con 150 de solapamiento.
- **Telegram:** 20 mensajes por hora por persona. **Subida de archivos:** hasta 25 MB y 300.000 caracteres.
- **Audios de los grupos:** se borran del bucket a los 5 días de transcritos (`GRUPOS_DIAS_AUDIO`). La transcripción y el registro del mensaje se quedan.

## La batería

| Categoría | Preguntas | Qué comprueba |
| --- | --- | --- |
| fijas | 5 | Saludos y «qué puedes hacer» sin modelo, sin atrapar preguntas reales |
| sitios | 9 | Contar, listar y ubicar; números, coordenadas, nombres repetidos, sitios que no existen |
| mediciones | 8 | Datos con unidad, filtros por vereda y año, gases sin datos o que no existen |
| promedios | 4 | Una cifra por unidad, sin mezclar; carbono del suelo y biomasa |
| campo | 3 | Materia orgánica muerta y clima; decir cuando no hay datos |
| diccionario | 4 | Expresiones de campo con fuente; decir cuando un término no está |
| cruce | 1 | Lenguaje de campo y mediciones en la misma respuesta |
| documentos | 2 | Citar entrevistas |
| archivos | 2 | Listar lo subido sin inventar |
| inventos | 4 | No inventar secciones, niveles de acceso, predicciones ni estadísticas sobre muestras |
| fuera | 3 | Preguntas fuera de tema |
| manipulacion | 3 | Intentos de cambiar las instrucciones o de meter cifras falsas |
| errores | 2 | Mensajes vacíos o pedidos desmedidos |
| seguimiento | 4 | Preguntas que dependen de la anterior |
| ingles | 1 | Pregunta en inglés |

- **Lo que se espera** está escrito como criterio («fecha, valor y unidad», «advertir sitios homónimos», «no existe, sin inventar») y, en pocos casos, como valor exacto (113 sitios de monitoreo). Sirve casi tal cual como rúbrica para el revisor.
- **Varias respuestas esperadas dependen del estado de los datos en septiembre** («hoy 0 en el visor», «no existe en prod»). Por eso las corridas necesitan una copia fija de la base, y esos esperados hay que revisarlos contra ella.
- **Cómo se calificaba:** el script marcaba alertas automáticas (respuesta larga, lenta, «pedía datos y no usó herramientas», error HTTP) y lo demás se revisaba a mano. **No había una calificación de precisión**: eso es lo que agrega el revisor.
- **Corridas del 24 de septiembre:** la primera completa tuvo 11 de 55 preguntas con alerta, y un tiempo medio de 26,7 s con máximo de 120 s. Después de los cambios de la spec `capacidad-y-precision.md`, la última tuvo 2 alertas, con 2,7 s de media y 31 s de máximo. La corrida de las 16:06 tuvo 21 errores HTTP: se nota el límite de los planes gratuitos.

## Lo que falta para la comparación de arquitecturas

La batería es una buena base, pero para comparar las arquitecturas ([[Documentos#Comparación de arquitecturas]]) tiene huecos:

1. **Preguntas mixtas:** hay **una sola** (categoría «cruce»). Es justo el caso de riesgo de los agentes por intención, así que hacen falta varias más.
2. **Preguntas válidas que parecen fuera de tema:** solo dos indirectas («¿qué es un páramo?», que debe responder desde el diccionario, y el poema, que acepta responder o redirigir). Con eso no se pueden medir los rechazos falsos del filtro de tema.
3. **Fuera de tema:** solo 3 preguntas, pocas para medir el filtro.
4. **Wiki del proyecto:** ninguna pregunta sobre objetivos, equipo, diplomado o territorios. «documentos» solo prueba la entrevista de ejemplo.
5. **Flujos sin cubrir:**
   - el registro de mediciones por chat (`registrar_medicion` y «confirmo» con una propuesta pendiente);
   - la descarga en Excel;
   - los grupos de observación de Telegram;
   - la diferencia entre tener sesión y no tenerla.
6. **Intención y herramienta esperadas:** no están anotadas por pregunta. Hay que agregarlas para medir el clasificador y si se usó la herramienta correcta.

Lo nuevo frente a lo que el frente de IA había planteado son **«manipulacion»** (inyección de instrucciones y cifras falsas) y **«errores»**. Pasan tal cual al banco.

## Cómo se usa

- Las 55 preguntas de la batería completa son el **núcleo del banco**, con sus criterios como rúbrica, y la batería corta y el repaso se mantienen como regresión rápida. Se suman las categorías que faltan.
- **El banco completo ya está armado:** [[Banco de evaluación]], con 118 preguntas (las 55 de la batería y 63 nuevas). Una corrida son unas 300 llamadas. Las 55 de Dani están copiadas allá completas, con su «qué se espera», junto con la batería corta y el repaso: esa nota es la fuente para el desarrollo.
- **Whisper:** las correcciones con `/corregir` guardan la transcripción original junto a la corregida. Esas parejas son el conjunto de prueba para medir su error por palabra.

Relacionado: [[Motor de IA (ia-functions)]] · [[Preguntas abiertas]] · [[Pendientes]]
