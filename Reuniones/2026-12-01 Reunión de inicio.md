---
tipo: reunion
fecha: 2026-12-01
hora: "15:39"
duracion: 38 min
asistentes: ["[[Milena González]]", "[[Daniel Ubaque]]", "[[William Herrera]]", "Juan Baez"]
fuente: Transcripción automática de la videollamada
---
# Reunión de bienvenida — 1 de diciembre de 2026

> [!info] Quién habla
> La transcripción pone todas las intervenciones a nombre de Juan Baez, porque él estaba compartiendo pantalla para grabar. Los hablantes de esta nota están **inferidos por el contexto**:
> - **[[Milena González]]** presentó el proyecto y el Objetivo 2. Dani habla del "Anexo 5 que Mile les contó" (en realidad era el Anexo 2; ver abajo).
> - **[[Daniel Ubaque]]** (Dani) explicó el bot de Telegram y el monitoreo participativo, y respondió las preguntas sobre GitHub y los modelos. Se fue hacia el minuto 24 porque tenía otra reunión.
> - Las preguntas las hicieron [[William Herrera]] y Juan. No siempre se distingue cuál de los dos habla.

## Presentación del proyecto (Milena)

- Antes de ir a campo, el Objetivo 1 socializa el proyecto y consigue permisos y consentimientos firmados. Después arrancan las investigaciones. Ver [[Contexto científico]].
- El proyecto dura 3 años y le quedan casi 2.
- Actividades de investigación y quién las hace: ver [[Aliados]].
- Todos los aliados entregan bases de datos semiestructuradas. Ya están levantando los primeros monitoreos, pero **todavía no han enviado datos**.

## Objetivo 2 (Milena)

- Tiene cuatro equipos: datos, IA (nosotros), desarrollo y diseño. El organigrama está desactualizado.
- Hasta ahora todos han trabajado en todo, porque no había profesionales para cada frente. La idea es organizarse mejor ahora que llegamos.
- **Actividad 2.1:** ya recogieron y organizaron la información histórica del laboratorio de la PUJ (proyectos como Ecopetrol y SWAMP).
- **Actividades 2.2 y 2.3:** el prototipo y el despliegue. Aquí entran diseño, IA y datos.
- **Meta ampliada:** reunir en COLFLUX toda la información de carbono que exista en Colombia, no solo la de los aliados.
- La plataforma necesita **ingesta multiformato** (audios, archivos, imágenes) porque está pensada para uso territorial.
- Diseño ([[Paola Lozano]] y [[Fabio Rodríguez]]) está rediseñando [[Geoportal]], [[Dashboard]] y [[Wiki COLFLUX]]. Los requisitos son que sean intuitivos y que la información sea accesible.

## Bot y monitoreo participativo (Dani)

- El "Anexo 5" especifica **WhatsApp**. *Corrección del 2 de diciembre de 2026: era el [[Anexo 2 - Documento técnico|Anexo 2]].* La prueba se hizo en Telegram porque es gratis y fácil. La API de WhatsApp se paga.
- El ejercicio participativo se hizo con todo el equipo (Objetivos 1, 2 y 3 y aliados) y sigue en desarrollo.
- Detalle completo en [[Asistente IA y bot#Monitoreo participativo (con el Objetivo 3)]].

## Estado técnico (respuestas de Dani y Milena)

- **GitHub:** todo se despliega con GitHub Actions a los servidores. Lo van a explicar a fondo en otra reunión.
- **Modelos:** usan Cerebras para consultar datos. Para imágenes, la transcripción dice "Jin" (¿Gemini?). Ver [[Stack técnico]].
- **Torres y sensores:** no tienen módulo satelital. Los datos se descargan como CSV.
- **Datos semiestructurados:** el modelo de datos se hizo con base en la información de la PUJ. Querían construir módulos ETL que adapten cualquier formato, pero **no saben qué herramienta usar y nos piden ayuda**. Ver [[Retos técnicos#1. Estandarización y ETL de datos semiestructurados]].
- **Datos no estructurados:** el asistente recibe fotos, las interpreta y las guarda, pero "le falta un montón de trabajo". Todavía **no han pensado cómo validar** esa información. Ver [[Asistente IA y bot#Qué hace hoy (dic. 2026)]].

## Ideas que surgieron sobre ubicación y trazabilidad

- **Trazabilidad por marca de tiempo:** cruzar la hora de la foto con la lectura del sensor en ese momento, y que el bot exija esos metadatos. Respuesta: hoy ya se exige que cada foto tenga un dato medido a la misma hora.
- **Plausibilidad de la ubicación:** [[William Herrera]] propuso usar la última ubicación registrada del dispositivo para detectar reportes imposibles, por ejemplo alguien que está en Santa Marta y 3 horas después reporta desde un humedal. Le preguntó a Juan qué tan legal sería. Se quedó en que es un buen punto y hay que revisarlo.
- **Foto anclada al punto, como en Google Maps:** con un aviso de consentimiento que explique que la ubicación es necesaria. El problema es que también llegan descripciones, archivos y audios, y cada formato requiere su propio tratamiento.
- **Jurídica** está revisando los consentimientos informados, incluido el uso de la IA.

Todo esto quedó consolidado en [[Retos técnicos#3. Geolocalización, privacidad y marco legal]].

## Logística

- Compartieron la carpeta del proyecto. En `Objetivo 2` crearon una carpeta de IA para nosotros. Ver [[Recursos y accesos]].
- La carpeta `Formatos` (plan de trabajo e informes) se va a explicar en otra reunión.
- Para entrar a [colflux.com](https://colflux.com) hay que iniciar sesión con el correo que uno dio y pedir el código por correo. William tuvo problemas para entrar y Milena agregó su otro correo.

## Acuerdos

- Revisar el **Anexo 2** en las próximas dos semanas y traer preguntas.
- **Para la reunión del 2 de diciembre:**
  - leer la parte del Anexo 2 sobre herramientas de IA;
  - probar el asistente en colflux.com;
  - revisar GitHub, si Dani alcanza a enviar las invitaciones.
- **Reunión técnica: 2 de diciembre, después de las 11:00 a. m.** Alguien tenía un examen de 10 a 11.

Las tareas que salieron de aquí están en [[Pendientes]].
