---
tipo: reunion
fecha: 2026-12-01
hora: "11:30"
duracion: 50 min grabados
asistentes: ["[[Milena González]]", "[[Fabio Rodríguez]]", "[[Paola Lozano]]", "[[Andrea Chaparro]]", "[[Jenny Díaz]]", "[[Viviana Bautista]]", "[[Daniel Ubaque]]", "[[Alex González]]", "[[William Herrera]]", "Juan Baez"]
fuente: Grabación de pantalla, transcrita localmente con Whisper
---
# Reunión semanal del Objetivo 2 — 1 de diciembre de 2026

Es la primera reunión semanal a la que asistieron William y Juan. Fue en Teams, de 11:30 a. m. a 1:00 p. m. La reunión se repite **todos los martes a esa hora hasta el 31 de diciembre**.

> [!info] Sobre la fuente
> - La grabación empezó hacia el **minuto 25** de la reunión, así que la primera parte se perdió.
> - Los asistentes y quién habla en cada bloque salen de los nombres en pantalla de Teams y de quién estaba compartiendo.
> - La transcripción es automática. Algunos nombres propios pueden estar mal escritos (RENARE, MOM, Calostros).

## 1. Diseño: accesibilidad y sistema de diseño ([[Fabio Rodríguez]])

- **Tabla de accesibilidad.** Revisó los 56 criterios de evaluación de MinTIC y las versiones 2.1 y 2.2 de WCAG. Envió un Excel que indica, para cada criterio, si se cumple y quién es responsable. La mayoría de los pendientes son de diseño; algunos son de contenido.
- **Tokens de color y foco.** Muchos colores de marca **no cumplen el contraste** que piden MinTIC y WCAG. Propuso ajustes pequeños.
- **Pregunta abierta para Daniel:** el manual de marca no define colores para web. ¿El equipo puede decidir los ajustes, o hace falta aprobación de comunicaciones? En el correo de Fabio se ve la propuesta: usar `#147A69` en vez de `#198A77`.
  - Milena le propuso reunirse con **Camilo Chica**, de comunicaciones, que tenía tiempo la mañana siguiente. Fabio prefirió escribirle por correo.
- **Sistema de diseño v0.0.1.** Envió un zip con la documentación en HTML de los primeros componentes: botón, campo de formulario, selector y alerta. Incluye modo claro y oscuro, estados y zonas táctiles de mínimo 44 px. La documentación va a crecer a medida que se rediseñen los flujos.
- **Guía para quien publica contenido.** Son 3 páginas con 7 criterios y una lista de chequeo: subtítulos en videos y audios, texto alternativo en imágenes, buen uso de iconos y gráficas, etc.
- **Libro de artefactos.** Reúne hipótesis, JTBD y la evidencia de las sesiones de alcance, prioridades y restricciones.
- **Dónde guardar los entregables:** Milena creó la carpeta `Objetivo 2 > Plataforma > Diseño` y dijo que iba a crear otra para IA.

Más detalle en [[Diseño y accesibilidad]].

## 2. Diseño: referentes ([[Paola Lozano]])

- Analizó como referente el sitio **Alianza por los Bosques, sección Mapa Pueblos**. Elementos que se pueden aprovechar:
  - fichas territoriales;
  - cajas de herramientas interactivas;
  - descargables y guías;
  - publicaciones, incluidas las que suban las comunidades;
  - cápsulas sonoras;
  - piezas audiovisuales;
  - el mapa interactivo.
- El marco metodológico y el benchmarking técnico los va a explicar en una sesión aparte.
- **Propuesta:** organizar por territorios, diferenciados con colores, iconos, plantas y animales.
- Revisó los tokens y el CSS de Fabio. Esta semana hacen sesiones para juntar la arquitectura de información (Paola) con el diseño visual (Fabio).
- Antes de pedir reuniones con otros equipos, necesitan hablar con personas clave de cada tema.

## 3. Datos: RENARE y plantillas (no se identifica quién habla; probablemente Milena)

- Ya están cargados los datos de **RENARE**. Eligieron dos conjuntos:
  - uno **"fácil"** y uno **"difícil"**, los dos de biomasa;
  - de flujos solo hay uno, de una hidroeléctrica, y no les convenció.
- **La idea es que el equipo de IA use esos datos externos para adaptarlos automáticamente a la plantilla.**
- Ya existen plantillas para **flujos, biomasa, COS y MOM**.
  - La plantilla de biomasa falló al cargar. Se reunieron con Viviana el viernes, y en teoría ya quedó corregida, pero falta volver a probar.
- Los datos que no vengan en la plantilla se les pasan a William y a Juan, para diseñar un flujo que los maneje.
- **Las primeras semanas de William y Juan son de inducción.** Mientras tanto, el equipo de datos sigue probando la carga de los archivos estructurados.

## 4. Datos: prueba de carga de COS de Ecopetrol ([[Andrea Chaparro]])

Pasó los datos de su plantilla a la plantilla de la plataforma, los cargó y documentó lo que encontró:

- **Campos vacíos:** unidad de muestreo y unidad experimental quedaron vacías. Falta definirlas con el Objetivo 1.
- **Fecha:** las plantillas no tienen la fecha del experimento. Se había acordado quitar la fecha de instalación de la parcela, no la del experimento, y la fecha sirve para filtrar por año.
- **Materia orgánica:** la plantilla de COS no tiene campo de materia orgánica. Según Martín, el COS es "más o menos la mitad" de la materia orgánica, así que habría que ajustar la conversión.
- **Coordenadas:** faltan las coordenadas de 7 registros; las tiene que pasar Gerald. La latitud y la longitud son obligatorias, la altitud no.
- **Tipo de localización:** la validación dice que "Localización exacta" tiene 19 caracteres y el máximo es 12.
- **Sistema de referencia:** la validación rechaza `EPSG:4326`. Por lo que se dijo, la plataforma parece esperar guion bajo (`EPSG_4326`) en vez de dos puntos.
- **Responsable:** al descargar, aparece como responsable quien subió los datos. Todavía no hay gestión de usuarios ni de roles.
- **Filas sin carbono:** aunque quitó las filas sin datos de carbono, la fuente aparece como "promovida". Hay que revisarlo.
- **Respuesta (probablemente Viviana):** con estos hallazgos se arma la validación de **calidad del dato**, que es el siguiente paso. También hay que revisar los tipos de dato (enteros, texto).

## 5. Datos: metadatos y prueba de carga de flujos ([[Jenny Díaz]])

- Trabajó con Andrea en el mockup y en el resumen de funciones para Paola.
- **Análisis del ejercicio de Telegram**, sobre todo del grupo de Calostros, que tiene más datos. Le falta muestrear los audios para comprobar si coinciden con lo que la IA extrae en la plantilla.
- **Plantilla de metadatos:**
  - falta el campo *sitio* en la plantilla de flujos (se había acordado quitar región y municipio, pero dejar el sitio);
  - algunas variables adicionales salen como obligatorias sin serlo: unidad experimental, su descripción y nombre de unidad de muestreo;
  - en *estado de conservación* se usa la escala de "estado actual", porque al Objetivo 1 no le gustó "natural". Valores: intacto, ligeramente degradado, moderadamente degradado, severamente degradado, en recuperación natural.
  - la variable *momento* (medida inicial o final) **se elimina**. En las cámaras de flujo se mide al inicio y al final para calcular el flujo, pero el dato no es relevante para la plataforma.
- **Validaciones que hay que ajustar:**
  - aceptar tanto `EPSG:4326` como `EPSG_4326`;
  - normalizar tildes, mayúsculas y minúsculas (por ejemplo, "probabilístico" y "probabilistico" deben valer lo mismo);
  - permitir vacíos en las variables opcionales de muestra ambiental (por ejemplo, 124 valores vacíos de presión atmosférica no deberían bloquear la carga);
  - separar **quién carga** los datos de **quién es responsable** del proyecto, con su correo de contacto.
- En la pantalla de mapeo, a los usuarios les cuesta saber a qué campo del modelo corresponde cada variable "sin mapear".

## 6. Coordinación (Milena)

- Esta semana habrá reuniones con Viviana para corregir lo encontrado. Después se valida con el Objetivo 1.
- Las coordenadas faltantes quedan quietas hasta que la carga funcione. Se le enviará a **Gerald** un solo correo, detallado por metodología, explicando qué datos no encontraron.

## 7. Desarrollo: la plataforma ([[Viviana Bautista]])

- **Cómo funciona la carga:** para cada metodología (flujos, COS, biomasa, torres) hay una plantilla con atributos obligatorios. Si los datos vienen en la plantilla, "pasan derecho" a la plataforma.
- **Estado:** la plantilla ya funciona y los datos ya cargan. **El siguiente paso es validar los valores aceptados**, por ejemplo que el tipo de muestreo no traiga un enlace.
- **Botón "Validación":** nació para que el usuario pueda corregir los datos dentro de la plataforma, sin volver al Excel. Todavía no hace nada.
- **Arreglos de esta semana:** la carga mostraba el flujo anterior, y los datos no aparecían en la plataforma. Los dos quedaron corregidos.
- **Torres:** ya funciona la subida, porque casi todas usan el mismo formato. Falta una reunión con **Alejo** sobre visualización y validaciones. En el geoportal, los datos de torres se muestran **promediados por día**.
  - Se preguntó qué pasa con torres de otros fabricantes, como LI-COR o Campbell, cuyos archivos pueden variar. Viviana respondió que eso se resolverá con el trabajo que va a hacer el equipo de IA (Juan y William).
- **SWAMP:** los datos ya están cargados, pero sin metadatos. Hay que revisar si basta con agregarlos o si hay que volver a cargarlos. Lo revisan Viviana y Jenny.
- Se propuso revisar torres el **viernes 4 de diciembre**.

Pantalla de gestión de datos y detalle técnico: [[Carga de datos y plantillas]].

## 8. Anuncios y varios

- **Gerald** puede reunirse el martes 8 a las 2 p. m., pero ese día es festivo. Esta semana se va a campo, así que la reunión queda para la semana siguiente. Antes se le envía el correo detallado.
- **Ejercicio de Telegram** (ver [[Asistente IA y bot#Monitoreo participativo (con el Objetivo 3)]]):
  - en las últimas fotos respondió muy poca gente: casi solo el equipo de Jonas, Edna y el equipo social. Del Objetivo 2, nadie;
  - en Calostros, la gente se cansaba a mitad de cuestionario y empezaba a responder "no sé" o "no aplica". Por eso se pasó de 31 preguntas a una sola: "describe la foto";
  - en Monquentiva solo respondieron 8 personas;
  - propuesta: dos grupos más (cuatro fotos, dos semanas) y un correo recordatorio. **William y Juan también van a participar.**
- **Sensor (¿de CO₂?):** Andrea y Martín ya investigaron bastante. Falta que Juan Carlos, que vuelve el 8, decida si se cotiza para construirlo o si se queda solo en un artículo.
- **Servicios de nube:** esa tarde había una reunión con la universidad para definir qué servicios se compran, a partir de la cotización inicial. Hay que comprarlos **antes de que termine el año**, porque el trámite es lento. Pidieron invitar a Viviana y a Paola.
- **Certificado SSL (pregunta de [[William Herrera]]):** la carga se hace desde la página, que hoy funciona sin HTTPS. Activarlo después puede causar problemas de compatibilidad. [[Daniel Ubaque]] respondió que **el SSL está previsto, pero no implementado**: hasta ahora estaban montando la infraestructura de pruebas.
- Daniel quedó en confirmar con María si ya contactó a las personas de la dirección. Tiene que ver con los datos; la reunión con Juliana ya no se puede hacer.
- Milena va a agregar a William y a Juan al **grupo de WhatsApp** del equipo.
- Algunos del equipo fueron al **workshop de LI-COR** el 30 de noviembre, que fue solo sobre torres. Milena dijo que se puede reportar en el informe del mes.

## Acuerdos y pendientes del equipo

- Agendar la reunión con comunicaciones (Camilo Chica) sobre los colores de marca.
- Reunión con Viviana sobre las correcciones de carga y sobre torres. Después, sesión con Alejo.
- Enviarle a Gerald el correo detallado sobre Ecopetrol.
- Arrancar reuniones con William y Juan desde la tarde del 1 de diciembre (la [[2026-12-01 Reunión de inicio]]).

Las tareas del frente de IA están en [[Pendientes]].
