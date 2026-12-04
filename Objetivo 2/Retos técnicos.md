---
tipo: tecnico
---
# Retos técnicos abiertos

## 1. Estandarización y ETL de datos semiestructurados

- El **modelo de datos** se construyó con base en la información de la PUJ.
- Cada institución genera sus propios CSV. En metodologías como COS (carbono orgánico del suelo), cada investigador mide variables distintas.
- Las torres Eddy Covariance y los sensores de flujos también entregan CSV, cada uno con su formato.
- La idea era construir **módulos ETL** que adapten cualquier formato al modelo y, de paso, extraigan más contexto y detalle. Pero **no saben qué herramienta usar y le pidieron ayuda al equipo de IA.**
- Hoy subir un archivo semiestructurado con otra estructura (por ejemplo, de biomasa) **no funciona**.
- **Lo que ya existe:** plantillas por metodología, una pantalla de mapeo manual de columnas y contadores de validación. Detalle y problemas conocidos en [[Carga de datos y plantillas]].
- **Por dónde empezar:** el equipo de datos preparó dos conjuntos de RENARE, uno "fácil" y uno "difícil", para que el equipo de IA pruebe la adaptación automática a la plantilla. Los formatos de torres de distintos fabricantes (LI-COR, Campbell) también nos tocan a nosotros.
- Los aliados todavía no han enviado sus datos de monitoreo, y la meta es reunir toda la información de carbono que exista en Colombia. El volumen de formatos distintos va a crecer.

Origen del problema: [[Contexto científico#Objetivo 1 — Investigación y campo]].

## 2. Ingesta multiformato y validación

La plataforma tiene que aceptar y validar entradas no estructuradas antes de guardarlas o mostrarlas en el [[Geoportal]]:

- audios,
- fotos,
- texto libre,
- archivos.

**Datos estructurados:** la validación de calidad es el siguiente paso de desarrollo ([[Viviana Bautista]]). Las reglas que salieron de las pruebas de carga (normalizar códigos EPSG, tildes y mayúsculas; permitir vacíos en campos opcionales) están en [[Carga de datos y plantillas#Problemas conocidos]].

**Datos no estructurados:** hoy solo existe la validación básica de fotos (¿es de carbono?, ¿es un paisaje?). Ver [[Asistente IA y bot#Qué hace hoy (dic. 2026)]]. El resto se recibe y se procesa a medias. Cómo validar la información no estructurada **todavía no se ha pensado**, y es necesario para no publicar información incorrecta.

## 3. Geolocalización, privacidad y marco legal

**Lo que hay hoy:** el usuario comparte su ubicación actual o la describe (vereda, municipio, páramo, etc.). Los datos se muestran por escalas para no exponer la casa de los participantes. Ver [[Asistente IA y bot#Flujo para reportar un dato]].

**Ideas que surgieron en la [[2026-12-01 Reunión de inicio]]:**

1. **Trazabilidad por marca de tiempo:** cruzar la hora de la foto (metadatos EXIF) con la lectura del sensor en ese momento, y que el bot exija esos metadatos en lugar de dejarlo a elección del usuario.
2. **Plausibilidad con la última ubicación registrada** del dispositivo: detectar reportes imposibles, por ejemplo alguien que está en Santa Marta y 3 horas después reporta desde un humedal. Lo propuso [[William Herrera]], y queda por validar si es legal.
3. **Foto anclada al punto, como en Google Maps:** con un aviso de consentimiento explícito que explique por qué se necesita la ubicación.

**Lo que dice la wiki:**

- **F58 (Habeas Data, Ley 1581 de 2012):** no hay nada en el código. No existe política de privacidad, consentimiento ni anonimización. Está planeado para después del RBAC completo, en 6–12 meses.
- **F54 y F63:** tienen abierto el pendiente de consentimiento para extraer indicadores de las conversaciones.
- **Login o datos abiertos:** el grupo de Nariño pidió restringir todo el acceso sin login. Ver [[Catálogo de funcionalidades y roadmap#Riesgos que pueden mover el roadmap]].

**Lo que falta resolver:**

- Cómo aplicar esto a cada formato: fotos, descripciones, archivos y audios.
- El equilibrio entre poder verificar el dato en campo y proteger la privacidad y la seguridad de los habitantes.
- Alinearlo con los consentimientos informados que está revisando **jurídica**, incluido el uso de la IA.

Tareas relacionadas: ver [[Pendientes]].
