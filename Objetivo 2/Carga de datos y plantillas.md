---
tipo: tecnico
---
# Carga de datos y plantillas

Así entran hoy los datos estructurados a [colflux.com](https://colflux.com). Es la base del reto [[Retos técnicos#1. Estandarización y ETL de datos semiestructurados]] y el punto donde entra el equipo de IA.

## Cómo funciona (dic. 2026)

1. Cada metodología tiene una **plantilla**. Hoy existen para **flujos, biomasa, COS y MOM**, y las torres tienen su propio formato de subida.
2. La plantilla define **atributos obligatorios**, que en pantalla aparecen en amarillo.
3. Si el archivo viene en la plantilla, "pasa derecho" a la plataforma.
4. Si no, hay una **pantalla de mapeo** donde cada columna del archivo se asigna a una entidad y un campo del modelo (*modelo → campo → Mapear*). Las columnas sin asignar quedan como "sin mapear".
5. Cada columna muestra un contador de **Validación** con los registros que tienen problemas. El botón está pensado para corregir los datos dentro de la plataforma, pero **todavía no hace nada**.

### Reportes desde el asistente (7 de diciembre de 2026)

Según Dani ([[2026-12-07 Dudas COLFLUX]]):

- Se usa la plantilla de "Reportar" de la plataforma, a la que le falta una última revisión de los científicos que van a campo.
- **La plantilla es la misma para todos; lo que cambia es qué trae cada dato.** Si la Universidad del Rosario no mide la radiación fotosintética y la Javeriana sí, el dato del Rosario no se desecha: se acomoda si cumple los mínimos, y lo que traiga de más se guarda.
- **Lo reportado hoy queda en la base no estructurada** y por eso **no aparece en el mapa**. A futuro se valida y, si cumple los mínimos (latitud, longitud y una medida), se muestra.

### Estados y capas de calidad

- **En el backend:** el modelo `CargaArchivo` tiene los estados `subido → mapeado → validado → importado`. Funcionan **por archivo completo, no por registro**.
  - También guarda `origen_mapeo` (`manual` o `ia_chat`), `validado_por` y `fecha_validacion`.
  - `MapeoColumna` admite transformaciones: búsqueda en tablas, regex, escala, etc.
- **En el frontend:** hay rutas `/etl/upload-bronce`, `/etl/upload-torre`, `/etl/mapeo`, `/etl/datos` y `/etl/reglas/{campo,detalle,validacion}`, y las fuentes aparecen como "promovidas".
- **Capas de calidad (bronce, plata, oro):** es una **propuesta escrita en la wiki, todavía no decidida**:
  - **Bronce:** el dato crudo tal como llegó. Se guarda siempre.
  - **Plata:** el dato que pasó las reglas duras (tipos, rangos, obligatorios, duplicados) o que alguien con el rol adecuado corrigió.
  - **Oro:** el dato curado, listo para publicar y para alimentar modelos.
- **Roles que propone:** quién sube, quién valida o corrige, quién *solicita* una corrección (pensado para Martín, el ecólogo) y quién define las reglas.
- **Primera versión propuesta:** reglas duras automáticas primero; el módulo de reglas personalizadas queda para una segunda fase.
- **Por qué surgió:** Martín le estaba diciendo directamente al Objetivo 1 que sus datos "están mal", y eso generó roces. La revisión de calidad se hace hoy a mano en una reunión de los martes a las 2 p. m.

Fuente: wiki, [Calidad de datos: zonas, roles y reglas de validación](https://colflux.github.io/context/arquitectura/calidad-datos-zonas/).

## Entidades del modelo de datos

Se ven en la lista desplegable de mapeo:

| Grupo | Entidades |
| --- | --- |
| Unidad experimental | UnidadExperimental |
| Unidad de muestreo | UnidadMuestreo |
| Detalles de muestreo | Parcela, Transecto |
| Sitio | Sitio |
| Muestra ambiental | MuestraAmbiental |
| Cobertura y vegetación | CoberturaManual, Vegetacion |
| Carbono orgánico del suelo (COS) | SubmuestraSuelo |
| Biomasa y otras | La lista sigue (no se alcanzó a ver completa) |

Campos que se mencionaron o se vieron:

- **Ubicación y muestreo:** `sitio`, `tipo_localizacion`, `latitud`, `longitud`, `sistema_referencia`, `tipo_unidad_muestreo`, `nombre_unidad_experimental`, `estado_actual` (estado de conservación).
- **Cobertura y uso:** `cobertura_IPCC`, `cobertura_CLC`, `cobertura_IGBP`, `cobertura_Nombre_Local`, `uso_suelo_IPCC`, `tipo_disturbio`.
- **Muestra ambiental (flujos):** `valor_flujo`, `unidad_flujo`, `soil_temp`, `air_temp`, `atm_press`, `relat_humid`, `dew_point`, `water_level_cm`, `pH`.

### Listas de valores

- **`sistema_referencia`:**
  - `EPSG:4326` (WGS84);
  - `EPSG:4686` (MAGNA-SIRGAS, el oficial de Colombia);
  - `EPSG:4674` (SIRGAS2000);
  - OTRO, indicando el código EPSG.

  > [!info] Qué es un código EPSG
  > Es el número con el que se identifica un **sistema de referencia de coordenadas**: dice desde qué modelo de la Tierra se miden la latitud y la longitud. Los tres de la lista son coordenadas geográficas en grados:
  > - **4326 (WGS84):** el del GPS y de casi todos los mapas web;
  > - **4686 (MAGNA-SIRGAS):** el oficial de Colombia (IGAC);
  > - **4674 (SIRGAS 2000):** el regional de Suramérica.
  >
  > Los tres están alineados con el mismo marco internacional, así que entre ellos la diferencia es de centímetros. Que el backend guarde 4686 o 4674 como si fuera 4326, sin reproyectar, **no cambia nada visible en el mapa**.
  >
  > El problema real serían las **coordenadas planas, en metros**: por ejemplo el Origen Nacional (CTM12, EPSG 9377) o MAGNA-SIRGAS Bogotá (EPSG 3116), comunes en cartografía colombiana. Un valor como `4900000, 1000000` interpretado como grados no tiene sentido. Hoy esos sistemas solo caben en "Otro" y no se convierten.
- **`tipo_localizacion`:**
  - exacta;
  - aproximada a nivel de vereda (centroide de la vereda según el DANE);
  - aproximada a nivel de municipio (centroide según el IGAC);
  - inferida (coordenada aproximada según el ecosistema y el sitio).
- **Tipo de muestreo:** probabilístico o no probabilístico.
- **`estado_actual`:** intacto, ligeramente degradado, moderadamente degradado, severamente degradado, en recuperación natural, etc.

## Proyectos y fuentes cargadas

En la pantalla de gestión de datos, el 1 de diciembre de 2026:

| Proyecto | Fuentes | Estado |
| --- | --- | --- |
| Ecopetrol (PUJ) | 2 | 2 pendientes |
| IDEAM — Flujos GEI humedales altoandinos | 14 | 1 completa, 13 pendientes |
| SWAMP | 3 | 2 completas, 1 pendiente (falta agregar metadatos) |
| TEST-bronce-temporal-borrar | 5 | 5 pendientes |
| **Total** | **29** | 3 completas, 26 pendientes, 0 con errores |

Además están los datos de **RENARE**, ya separados en un conjunto "fácil" y uno "difícil" (de biomasa), para probar la **adaptación automática a la plantilla** que haría el equipo de IA. Cuál es cada uno: [[#RENARE y datos externos]].

### Lo que traen los archivos fuente (revisado el 3 de diciembre de 2026)

Detalle por fuente en la sección 9 de [[Documentos#Exploración del proyecto|Exploración del proyecto]]. Lo más importante:

- **IDEAM:** los archivos tienen 4 códigos de metadato en los PNN Chingaza y Los Nevados, con 12 sitios entre biomasa, MOM y COS. No está claro de dónde salen las "14 fuentes" de la pantalla. **Los flujos de CH₄ están vacíos**: el metano se midió con viales y cromatógrafo, así que hay que calcular el flujo.
- **SWAMP** es un solo sitio en los archivos: la turbera de la Reserva Vista Hermosa (Guatavita), con 76 unidades de muestreo y datos de 2021 a 2025.
- **Ecopetrol** tiene dos versiones de biomasa ("nuevo" y "viejo"), y `Datos Mile` duplica casi todo `Proyectos`, pero con algunas versiones distintas bajo el mismo nombre. Hay que definir cuál es la vigente.
- **Amazonas y Chemonics** no están cargados. Chemonics no tiene coordenadas y trae nombres de propietarios.
- **Unidades mezcladas en todas las fuentes de flujos:** µmol/m²/s, nmol/m²/s (escrito incluso `nomol`) y g/m²/h.
- **Datos personales en los archivos fuente:** correos personales en las hojas `Responsables` y nombres de propietarios. No deben indexarse ni publicarse.
- **El Objetivo 1 tiene una base armonizada de flujos** (4.439 de CO₂ y 1.800 de CH₄, de Ecopetrol, IDEAM y SWAMP 1 y 2), con unidades unificadas, una marca de calidad por medición y el metano del IDEAM ya calculado. Puede ser mejor fuente que los archivos del Objetivo 2.
- **Sin plantilla todavía:** las series de tiempo de las torres EC, los sensores, la química del agua y las dataciones de turba. Las series de las torres y los sensores todavía se están modelando, según nos dijo el equipo; no se pregunta por ahora (3 de diciembre de 2026).

- **Hoy el mapeo de columnas se hace a mano.** La idea es automatizar el flujo y dejar una **aprobación manual** antes de importar (Juan lo confirmó el 3 de diciembre de 2026).

## Qué dice el código (2 de diciembre de 2026)

Esto explica los errores que encontraron Andrea y Jenny en la [[2026-12-01 Reunión semanal OB2]]:

- **La validación compara los valores permitidos de forma exacta**, sin normalizar tildes ni mayúsculas. La única salida es configurar `mapeo_valores` columna por columna.
- **`sistema_referencia` guarda `EPSG_4326`, `EPSG_4686`, `EPSG_4674` u `Otro`.** Por eso `EPSG:4326` se rechaza. En la capa bronce, si el valor viene vacío se rellena con `EPSG_4326`.
- **`tipo_localizacion` tiene un máximo de 12 caracteres** y acepta solo `exacta`, `vereda`, `municipio` e `inferida`. "Localización exacta" falla por longitud y porque no es uno de esos valores.
- Un campo es obligatorio **solo si el modelo no permite vacío ni nulo**. Los nulos en campos opcionales no deberían generar error. El caso de los 124 vacíos de `atm_press` hay que revisarlo en la regla específica de muestra ambiental.
- **Capa bronce:**
  - cada celda se guarda tal cual llegó (`FilaBronce` y `CeldaBronce`);
  - las filas pasan por los estados pendiente, válida, inválida y **promovida**. "Promovida" significa que ya pasó a las tablas estructuradas y deja de ser editable;
  - las celdas se corrigen desde la interfaz;
  - aplica a las hojas de la plantilla: metadato y dato de flujos, biomasa, COS y MOM.
- **Medallion:** solo existen bronce y las tablas estructuradas (que harían de "plata"). **No hay capa oro.**
- **Torre EC:** se importa la salida de EddyPro directamente, agregada por día, sin mapeo ni capa bronce.
- **El mapeo automático solo empareja por nombre exacto** de columna. Ese es el hueco que la IA puede cubrir.
- **Ninguna compuerta humana:** nunca se asignan `validado_por`, `fecha_validacion` ni el estado `validado`. Una carga mapeada por IA puede importarse sin que nadie la revise.

Detalle completo en [[Backend y frontend (código)]].

### Valores permitidos y ecosistemas (15 de diciembre de 2026)

De la [[2026-12-15 Reunión semanal del equipo]]:

- [[Martín Otálora]] definió los valores y límites de los atributos. Si un dato se sale, la plataforma debe generar una alerta. Falta MOM. [[Viviana Bautista]] lo implementa.
- **Los datos de los proyectos ya están en la carga, pero no pasan a la plataforma hasta que exista esta validación.**
- **Escritura:** todo en español. La idea es no distinguir mayúsculas y aceptar otras formas del mismo valor, como PNN o las variantes de EPSG:4326.
- **El ecosistema queda como campo abierto.** La cobertura ya se clasifica con Corine Land Cover e IGBP, y el ecosistema es otra cosa.
- **Mapa de ecosistemas del IDEAM:** 91 categorías, publicado en 2025 con datos de 2017. Es demasiado detalle para pedírselo a quien reporta, pero sirve para validar por ubicación. Habría que pedirle autorización al IDEAM. **Actualización (22 de diciembre de 2026):** no se pide hasta que se firme el convenio con el IDEAM, que no salió en 2026 ([[#Validación y torres (22 de diciembre de 2026)]]).
- **Pendiente:** hablar con el equipo de geografía, que trabaja en las coberturas de alta montaña.

### Validación y torres (22 de diciembre de 2026)

De la [[2026-12-22 Reunión semanal del equipo]]:

- **Validación por atributo:**
  - [[Viviana Bautista]] mostró un menú que, por cada atributo, enseña la distribución de los datos y qué valor falla;
  - también propone una corrección que se aplica con un botón, por ejemplo `NA` a vacío o coma a punto decimal;
  - **solo está lista la de flujos.** Las correcciones se probaron con sus datos de prueba (COS, IDEAM y Ecopetrol), y el equipo de datos debe subir los demás conjuntos para validar los flujos de corrección;
  - [[Martín Otálora]] pidió que, cuando un error se repita, haya **corrección masiva**.
- **Fechas comprometidas:** flujos en producción el 23 de diciembre y biomasa completa hacia el 28 de diciembre.
- **Torres EC:**
  - el TXT del paquete de EddyPro solo trae datos de los sensores, y la información del sitio está en la plantilla de metadato que el equipo armó con Alejo;
  - **va a haber tres opciones de subida:** el archivo de ReddyProc o EddyPro, el TXT y la plantilla.
- **MOM:** Martín subió los valores. Hay atributos que nadie reconoce, como «Condición» en biomasa. Se quedan, y se consultan el año entrante.
- **Prueba del ETL con RENARE desde el chat:**
  - Martín la consideró un éxito: los datos de carbono se cargaron bien;
  - hubo problemas con los identificadores y los nombres;
  - **solo acepta coordenadas en grados decimales**, y RENARE las traía en grados, minutos y segundos;
  - [[Daniel Ubaque]] tiene los videos de los errores.
- **IDEAM:** el convenio no se firmó en 2026. Hasta que se firme no se piden sus datos, incluido el mapa de ecosistemas. Para las coberturas se usa el mapa del equipo espacial, y para la vegetación, el diccionario anterior.
- **Gerald** envió los metadatos corregidos, pero el documento no responde lo que se le preguntó. Viviana le pide una reunión.

### ETL con IA desde el chat (29 de diciembre de 2026)

[[Daniel Ubaque]] compartió el documento «ETL con IA de COLFLUX», el Excel de prueba (`Estimaciones_Actuales`, el conjunto difícil) y un resultado, para conversarlo el lunes. Los archivos están **fuera del vault**, en `D:\Documents\Colflux\archivos etl`. Juan los revisó sin entrar al laboratorio.

**Qué hace:**
- reconoce si el archivo es de flujos, biomasa, COS o MOM; propone el mapeo, pregunta lo dudoso de a una pregunta y entrega un Excel. **Todavía no carga a la base**;
- la IA solo propone: la limpieza, los cálculos y el Excel los hace el código;
- la biomasa árbol por árbol se suma por parcela, y las coordenadas en grados, minutos y segundos ya se convierten a decimales;
- es la rama `feat/plantilla-biomasa` (`1a47f98`), que al 29 de diciembre no está en GitHub.

**Lo que se comprobó con los datos:**
- La regla corregida es la correcta: Estrato + Parcela_Numero da 243 parcelas, y la biomasa por hectárea coincide con la hoja «Resumen» en las 243.
- **El resultado compartido es el del segundo intento (16 de diciembre), anterior a las correcciones.** Trae 193 parcelas, 2.141 árboles sin parcela, biomasa y carbono vacíos, el DAP en `diametro_m` y 130 códigos para 193 parcelas. Falta un resultado de la versión final con la IA real.
- La parcela 12 del estrato 4.7.1 numera sus árboles del 1 al 33 y otra vez del 1 al 30: parecen dos parcelas con el mismo número. «Resumen» también las suma juntas, así que esa comparación no lo detecta.

**Observaciones (leídas en el código que muestra el documento, sin probarlas):**
- Si el modelo manda una sola respuesta con un número viejo, el código se la aplica a la pregunta actual.
- En área y fracción de carbono, «no, son 400» se toma como «no»: se pierde el 400 y el campo queda vacío.
- Que el Excel se genere solo cuando la persona lo pide depende de la instrucción al modelo; el documento no muestra un control en el código.
- Las hojas de 40 filas o menos se le mandan completas al proveedor de IA. En otros archivos ahí hay correos y nombres de propietarios ([[#Lo que traen los archivos fuente (revisado el 3 de diciembre de 2026)]]).

## Problemas conocidos

Detectados en las pruebas de carga de [[Andrea Chaparro]] y [[Jenny Díaz]]. Detalle en [[2026-12-01 Reunión semanal OB2]].

| Problema | Qué hay que hacer |
| --- | --- |
| La validación rechaza `EPSG:4326` (parece esperar `_`) | Aceptar los dos formatos y normalizarlos |
| Variantes de escritura ("probabilístico" / "probabilistico", mayúsculas) | Normalizar tildes y mayúsculas antes de validar |
| "Localización exacta" supera el límite de 12 caracteres | Revisar la longitud del campo o usar códigos |
| Campos opcionales vacíos marcados como error (por ejemplo, 124 vacíos de `atm_press`) | Permitir vacíos en los campos no obligatorios |
| Campos que deberían ser opcionales salen como obligatorios (unidad experimental, unidad de muestreo) | Ajustar la definición de la plantilla |
| Falta la fecha del experimento | Agregarla, porque sirve para filtrar por año |
| La plantilla de COS no tiene materia orgánica | Agregar el campo o la conversión (COS ≈ mitad de la materia orgánica) |
| Falta `sitio` en la plantilla de flujos | Agregarlo |
| La variable `momento` (inicial o final) sobra | Eliminarla |
| Quien sube los datos queda como responsable | Separar quién carga y quién es responsable. No hay sistema de usuarios ni de roles |
| Una fuente aparece como "promovida" aunque se quitaron filas sin carbono | Revisar la lógica de promoción |
| Los usuarios no saben qué campo corresponde a cada columna "sin mapear" | Mejorar la ayuda del mapeo. **Aquí la IA podría sugerir el campo** |

## Plantillas documentadas en la wiki

Cada plantilla tiene su página en la wiki, con el metadato y el dato:

- [Biomasa](https://colflux.github.io/context/arquitectura/plantilla-metadato-dato-biomasa/)
- [COS](https://colflux.github.io/context/arquitectura/plantilla-metadato-dato-cos/)
- [**MOM** (materia orgánica muerta)](https://colflux.github.io/context/arquitectura/plantilla-metadato-dato-mom/)
- [CO₂/CH₄/N₂O de cámaras](https://colflux.github.io/context/arquitectura/plantilla-metadato-dato-co2-camaras/)
- [CO₂ de torre EC](https://colflux.github.io/context/arquitectura/plantilla-metadato-dato-co2/)

Los nombres de columna siguen el estándar **BADM de AmeriFlux**.

## RENARE y datos externos

- **RENARE** es el Registro Nacional de Reducción de las Emisiones de GEI. El equipo revisó los proyectos registrados que están en estado de "implementación" y tienen sus datos en EcoRegistry, que los publica a través de CERCARBONO. El informe es `OBJETIVO 2/Datos/BD Externos (RENARE)/Informe EcoRegistry.docx`.
- **Descartados:**
  - las hidroeléctricas Santa Ana y Porce III, porque reportan emisiones *evitadas* y la plataforma solo guarda carbono emitido o capturado;
  - Bonanza Verde, porque solo tiene PDF.
- **Viables:**
  - reforestación en Antioquia (RIA): biomasa por individuo, con coordenadas;
  - Refosinú: sin coordenadas, se ubica en un punto general;
  - Custodiar: la ubicación está desordenada en un PDF;
  - fincas La Clara y Suebrá: solo hay ubicación por zona.
- **El informe recomendó** "Recuperación de suelos degradados con incentivos financieros" como **"la base para el testeo de la carga de archivos externos"**. Tiene 34 fincas en Antioquia, Caldas, Risaralda, Meta y Vichada, con biomasa por individuo, DAP, altura y coordenadas (mediciones de 2019).

**Estado (15 de diciembre de 2026):** las bases elegidas para el ETL son de biomasa. La carga desde el chat solo recibía flujos, y [[Daniel Ubaque]] la está adaptando. Después siguen [[Andrea Chaparro]] y [[Martín Otálora]], y el frente de IA revisa si el proceso es eficiente ([[2026-12-15 Reunión semanal del equipo]]).

### Los conjuntos "fácil" y "difícil"

> [!warning] Corrección del 3 de diciembre de 2026
> Antes esta nota decía que el conjunto "fácil" era el de Recuperación de suelos. Los nombres de las carpetas en `OBJETIVO 2/Datos/BD Externos (RENARE)/Implementacion - EcoRegistry/` dicen lo contrario: ese proyecto es el **difícil**.

**Qué son.** RENARE es el registro nacional de iniciativas de mitigación de gases de efecto invernadero. Algunos proyectos inscritos publican sus soportes en EcoRegistry, la plataforma de registro que usa el estándar CERCARBONO. Los archivos son los **anexos de cálculo de proyectos de reforestación**: inventarios forestales por árbol y el carbono que, según esos cálculos, capturan las plantaciones. Los dos conjuntos tienen la misma lógica:
1. ecuaciones alométricas (de DAP a biomasa);
2. estratos o lotes;
3. inventario por árbol;
4. resúmenes por parcela y por estrato;
5. remociones de CO₂ por año.

| | **Fácil** | **Difícil** |
| --- | --- | --- |
| Proyecto | Proyecto forestal en áreas degradadas por ganadería, fincas **La Clara y Suebrá** (Buriticá y Yolombó, Antioquia) | **Recuperación de suelos degradados con incentivos financieros** en el centro y oriente de Colombia (Finagro, con Certificado de Incentivo Forestal, CIF) |
| Archivo principal | `191219_V4_Ex-post_estimaciones.xlsx` | `191127_Estimaciones_Actuales.xlsx` |
| Hojas | Fuentes, Estratos, Valores defecto, Monitoreo, Línea base, Resumen, Remoción de emisiones, Reducción de emisiones neta | Fuentes, Estratos, Valores defecto, Monitoreo, Resumen, Estimaciones, Reducción de emisiones neta |
| Inventario por árbol (hoja Monitoreo) | ~2.900 filas, 10 columnas: estrato, finca, lote, especie, elegibilidad, parcela, individuo, DAP, biomasa (kg y t) | ~9.600 filas, 20 columnas: estrato, departamento, municipio, lote, CIF, especie, parcela, CAP, DAP, altura, observación y otras |
| Estratos | 19, con finca, lote, fechas de establecimiento y muestreo, área y edad | 33, con finca, especie, área elegible, precipitación y elevación, con sus fuentes |
| Ecuaciones | Una general (Yepes, 2011) | Una por especie (pino, eucalipto, acacia, ciprés…) |
| Ubicación | Solo por finca o zona | Departamento y municipio por fila; coordenadas según el informe |
| Por qué es "fácil" o "difícil" | Pocas columnas limpias, dos fincas, una sola ecuación | Más columnas y especies, columnas compuestas (`Departamento_Municipio`, `Lote_Especie_Estrato`), textos con espacios sobrantes (`"Risaralda "`) y fechas guardadas a veces como texto (`11/08/2019`) y a veces como fecha |

- **Otros archivos de la carpeta:**
  - `202607 BASE_RENARE.xlsx`: la base general de proyectos del registro;
  - la subcarpeta `Factibilidad` (proyectos Planeta Agradecido, en Guainía);
  - los proyectos descartados (hidroeléctricas y Bonanza Verde).
- **Un punto para tener en cuenta:** son plantaciones forestales, y COLFLUX trabaja en ecosistemas **no forestales**. Se entiende que sirven para probar la carga de archivos externos, no por su contenido científico. Hay que confirmarlo.

## Homologación entre la base de datos y la plataforma

Es el informe `OBJETIVO 2/Datos/Comparación BD y modelo/Informe_homologacion_BD_vs_plataforma.docx`. Cruza las variables de la base de datos histórica con el catálogo de campos de la plataforma:

- **Muchas variables están cargadas, pero la plataforma las "ignora" y no las muestra.** Pasa, por ejemplo, con la región, el departamento, la vereda, el nombre del sitio, la cobertura y el estado de conservación.
- **Variables sin campo en la plataforma:**
  - número de unidades de muestreo;
  - periodicidad del muestreo;
  - anillo;
  - volumen de la cámara;
  - pH;
  - **materia orgánica**;
  - cobertura CLC, IGBP y nombre local de la cobertura (hay un solo campo para todas las coberturas).
- Las torres EC se iban a revisar después.

## Dónde entra la IA

> [!info] Prioridad acordada el 2 de diciembre de 2026
> El ETL lo están trabajando [[Daniel Ubaque]] y [[Andrea Chaparro]], y nos van a consultar en reuniones. Lo que se busca es **subir un archivo desde el chat y que quede organizado en la plantilla que le corresponde**, por ejemplo uno de la Universidad del Rosario que viene en otro formato. Debe exigir unos **mínimos**: sin latitud y longitud, el dato no se puede mostrar en el geoportal ni en el dashboard. Lo que el archivo traiga de más debe quedar consultable. Las plantillas, como `plantilla_flujos.xlsx` con sus hojas *Metadato*, *Dato* y *Diccionario de datos*, todavía están en revisión ([[2026-12-02 Revisión de la plataforma]]).

- **El mapeo asistido por IA está a medias** (verificado en el código el 2 de diciembre de 2026):
  - el **backend** tiene `/api/ia-carga/subir/`, `/api/ia-carga/<id>/` y `/api/ia-carga/<id>/confirmar/`, con `origen_mapeo="ia_chat"`;
  - el **frontend** tiene `useCargaChat` e `iaCarga.service`;
  - pero las herramientas `proponer_mapeo_columnas` y `confirmar_mapeo_columnas` de `ia-functions` **solo existen en la rama `feature/test-vivi`** ([[Viviana Bautista]], 24 de noviembre de 2026), **no en `main`**.
  - **El punto de partida es terminar e integrar esa rama, no empezar de cero.**
- **Adaptación automática a la plantilla:** sugerir o hacer el mapeo de columnas, empezando por los conjuntos de RENARE.
- **Formatos que varían según el fabricante,** por ejemplo torres de LI-COR y Campbell.
- **Normalización de valores** antes de validar: tildes, códigos EPSG, listas de valores.
- **Ejercicio de Telegram:** comparar lo que la IA extrae de los audios con lo que la persona reporta. Ver [[Asistente IA y bot]].
