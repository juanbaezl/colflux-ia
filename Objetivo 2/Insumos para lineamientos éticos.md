---
tipo: tecnico
revisado: 2026-12-02
---
# Insumos para los lineamientos éticos

Este es el material de base para el **"Documento de lineamientos éticos y técnicos para el uso de IA en COLFLUX"**, uno de los productos del frente de IA. Aquí está lo que ya existe y las brechas encontradas.

## Lo que existe

| Fuente | Qué cubre | Qué falta |
| --- | --- | --- |
| **Anexo 2, aspectos éticos** | Comités de ética de la PUJ, cuidado de animales (CICUA) y permisos de colecta de especímenes | **No dice nada de datos personales, IA ni consentimiento digital** ([[Anexo 2 - Documento técnico#Aspectos éticos]]) |
| **Formato 01, consentimiento de mayores** | Autorización de uso de imagen, audio y video; enfoque de derechos de autor (licencias, Creative Commons) | **No es una autorización de tratamiento de datos personales** (Ley 1581 de 2012). No dice la finalidad, cuánto tiempo se guardan los datos, quién es el responsable del tratamiento, los derechos del titular (ARCO) ni si se procesan con IA |
| **Formato 02, autorización de menores** | Lo mismo, para menores | Lo mismo, más los requisitos especiales para datos de menores |
| **Formato 05, obras audiovisuales** | Cesión de uso de obras | Solo una cláusula en la que quien firma garantiza que tiene autorización de terceros |
| **Código de `ia-functions`** | Los audios se borran a los 5 días (la transcripción se queda); las descripciones se hacen en privado; los grupos solo se consultan con sesión | No hay consentimiento en el flujo del bot, ni anonimización. **Las conversaciones se guardan para siempre**, con el texto completo y sin forma de pedir que se borren. **El historial del chat no está protegido**, y **la ubicación del dispositivo de quien sube un archivo queda consultable por cualquiera** ([[Hallazgos de seguridad y calidad]], hallazgos 4 y 7) |
| **Wiki F58** | Identifica la necesidad de cumplir Habeas Data | "No hay nada implementado" |
| **Reunión de bienvenida** | Jurídica está revisando los consentimientos informados, incluido el uso de la IA | Ver [[#Lo que salió de jurídica (14 de diciembre de 2026)]] ([[2026-12-01 Reunión de inicio]]) |

## Temas que deben cubrir los lineamientos

1. **Tratamiento de datos personales (Ley 1581 de 2012 y Decreto 1377 de 2013):**
   - una autorización previa, expresa e informada, **dentro del bot y de la plataforma** y no solo en papel;
   - la finalidad;
   - quién es el responsable;
   - los derechos del titular y el canal para ejercerlos.
2. **Ubicación:** cuándo se captura (GPS de la foto, del dispositivo o descrita), con qué precisión se publica (por escalas) y cómo se protege a quien mide en su casa. Hoy las coordenadas exactas del dispositivo se indexan junto con el archivo y el asistente se las puede mostrar a cualquiera ([[Retos técnicos#3. Geolocalización, privacidad y marco legal]]).
3. **Voz e imagen:** consentimiento para grabar y transcribir audios, cuánto tiempo se guardan y quién puede ver las transcripciones.
4. **Uso de proveedores de IA externos:** qué datos salen hacia Groq, Cerebras, Gemini u otros; si el proveedor los usa para entrenar; en qué región se procesan.
5. **Transparencia:** aclarar siempre cuándo una respuesta es una sugerencia de la IA y cuándo es un dato medido y validado (ya es un patrón en F63 y en las reglas del diccionario).
6. **Validación previa con las comunidades** antes de aplicar los lineamientos. Se puede conectar con el [[Contexto científico#Objetivo 3 — Componente social y apropiación|Objetivo 3]] y con la cocreación ([[Cocreación con aliados]]).
7. **Menores de edad** en los grupos de observación.
8. **Datos de terceros en archivos subidos**: correos, nombres, fotos de personas.
9. **Retención:** cuánto tiempo se guardan las conversaciones, las transcripciones y las ubicaciones, y cómo pide una persona que se borren. Hoy solo los audios (5 días) y los Excel del chat (7 días) tienen plazo.

## Lo que salió de jurídica (14 de diciembre de 2026)

Lo contó [[Milena González]] en la [[2026-12-15 Reunión semanal del equipo]]:

- **La cláusula debe decir qué datos se usan y para qué.** Un uso que no esté ahí obliga a volver a firmar todos los consentimientos.
- **Formato:** la Vicerrectoría de Investigación tiene uno base y lo va a enviar. El equipo lo adapta y lo devuelve para que lo validen.
- **Aceptación en el bot o la plataforma:** [[William Herrera]] propuso un botón con una advertencia clara y un aviso cuando cambien los términos. Falta que la Universidad diga si eso vale como respaldo.
- **El anonimato se pregunta, no se asume:** algunas personas quieren aparecer con su nombre.
- **Sin definir:** cuánto tiempo se guardan las conversaciones.
- **Actualización (22 de diciembre de 2026):** según contó [[Andrea Chaparro]], [[Juan Carlos Benavides]] quiere un registro más formal, **con firma**, además de la casilla en la plataforma. El formato de la Javeriana todavía no llega ([[2026-12-22 Reunión semanal del equipo]]).
- **Maqueta del aviso en el bot (22 de diciembre de 2026):** [[William Herrera]] mostró cómo se vería antes de reportar.
  - El texto de la maqueta: «si nos envías una medición, una foto o tu ubicación, la guardamos para la investigación de COLFLUX. No publicamos tu nombre ni tu ubicación exacta. Puedes pedir en cualquier momento que corrijamos o borremos tus datos».
  - Lleva los botones «Autorizo» y «No autorizo».
  - Es un ejemplo para discutir. **Falta definir qué texto se usa, desde cuándo se pide y dónde queda guardada la respuesta** ([[Preguntas abiertas]]).

**Usos del asistente que deberían quedar en la cláusula** (propuesta del frente de IA, por validar): las conversaciones, los audios y sus transcripciones, las fotos, la ubicación, el envío a proveedores de IA y el entrenamiento.

## Propuesta de primer mensaje y consentimiento (29 de diciembre de 2026)

Propuesta de [[William Herrera]] para discutir. Parte de la maqueta del 22 de diciembre. **No se usa con la comunidad hasta que jurídica la valide.**

**1. Primer mensaje**

> Hola, soy el asistente de COLFLUX. Puedo contarte qué se ha medido en páramos, humedales, sabanas inundables y morichales, y explicarte palabras del trabajo de campo.
>
> Soy un programa de inteligencia artificial y puedo equivocarme. Tus preguntas pasan por servicios externos para poder responderte, así que no escribas datos personales.
>
> ¿Qué lugar o qué dato quieres consultar?

**2. Antes de recibir una medición, una foto, un audio o una ubicación**

> Si nos envías una medición, una foto, un audio o tu ubicación, los guardamos para la investigación de COLFLUX. Una inteligencia artificial de servicios externos ayuda a procesarlos.
>
> Mostramos la zona del reporte y no tu ubicación exacta. Puedes pedir que corrijamos o borremos tus datos en [correo por definir]. Los guardamos durante [plazo por definir].
>
> ¿Autorizas este uso?

Botones: «Autorizo», «No autorizo» y «Leer el texto completo».

**3. Preguntas aparte**

- «¿Quieres que tu nombre aparezca junto a tu aporte?» Botones: «Sí, con mi nombre» y «No, anónimo».
- «¿Eres mayor de edad?» Si no lo es, no se reciben sus datos por el bot y se usa la autorización para menores.
- Quien no autoriza puede seguir haciendo preguntas, pero no enviar datos.

**Qué falta para poder usarla**

| Tema | Qué hay que definir | Con quién |
| --- | --- | --- |
| Formato y firma | Recibir el formato de la Javeriana y saber si el botón sirve como respaldo | [[Andrea Chaparro]] y jurídica |
| Usos de los datos | La lista completa, incluido si se usan para entrenar modelos | Equipo y jurídica |
| Responsable y contacto | Quién responde por los datos y a qué correo se escribe | Universidad |
| Plazo | Cuánto tiempo se guardan conversaciones, fotos y transcripciones | Jurídica |
| Lo que el texto promete | Que funcionen el borrado a pedido y la ubicación por zona, y dónde queda guardada cada respuesta | Juan |

## Decisiones de diseño del frente de IA

Tomadas por Juan el 7 de diciembre de 2026, antes de la reunión con jurídica del 14 de diciembre, que no definió plazos. Siguen vigentes:

- **Ubicación por zona:** el asistente muestra la zona del reporte (por ejemplo, Chingaza), nunca las coordenadas del dispositivo.
- **Anonimización** de los datos personales que se guardan. Hay que ajustarla para quien autorice que aparezca su nombre.
- **Borrado a pedido:** dejar listo el borrado de los chats y de la información de una persona cuando lo pida.
- **Borrado periódico configurable** de las conversaciones, para ajustar el plazo a lo que digan los abogados sin tocar el código.
- **Si se roban la base de datos, que no se vea nada relevante:** cifrar o seudonimizar lo sensible. Va con la recomendación 6 de la DTI (cifrado en reposo) ([[Infraestructura y proveedores de IA#Recomendaciones de la DTI]]).

## Fuentes que hay que consultar

- La política de tratamiento de datos de la PUJ.
- El formato base de la Vicerrectoría de Investigación, cuando llegue.
- El [[Anexo 2 - Documento técnico|Anexo 2]], en lo que pide sobre el bot y la IA.

Relacionado: [[Motor de IA (ia-functions)]] · [[Hallazgos de seguridad y calidad]]
