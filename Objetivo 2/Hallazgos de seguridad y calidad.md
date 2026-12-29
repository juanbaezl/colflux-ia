---
tipo: tecnico
revisado: 2026-12-28
---
# Hallazgos de seguridad y calidad

Esto salió de leer el código de los tres repos el 2 de diciembre de 2026. **Ninguno de estos hallazgos se probó en producción**: son lecturas del código. Los marcados con ✅ los verificó Juan directamente en el código; los demás vienen de la revisión con agentes.

> [!warning] Cómo compartirlo
> Varios hallazgos permiten modificar datos o ver datos personales. Hay que contárselos a [[Daniel Ubaque]] y a [[Viviana Bautista]] **por un canal privado**, no en issues públicos: los repos son públicos.

## Prioridad alta

| # | Hallazgo | Dónde | Impacto |
| --- | --- | --- | --- |
| 1 ✅ | **Las reglas de autollenado escriben sin autenticación**: `parametros/`, `aplicar/` y `deshacer/`. Tampoco tienen protección CSRF | `backend/app/api/reglas/views.py:21-60` | Cualquiera puede reescribir la `hora` de las mediciones de flujos (`SubmuestraGEI`) |
| 2 ✅ | **Las instituciones se pueden crear, editar o borrar sin autenticación** | `backend/app/api/institucion/views.py` (`AllowAny`) | Modificación de catálogos |
| 3 ✅ | **`GET /api/usuarios/` y `/api/responsables/` son públicos** | `backend/app/api/usuario/views.py:27-43` | **Exponen nombres y correos sin login** (Habeas Data) |
| 4 ✅ | **El historial del chat no está protegido**: `GET /chat/historial?usuario=X` y `POST /chat` aceptan cualquier `usuario` sin verificarlo | `ia-functions/app/api/routes.py:124-150` | Leer o escribir en la conversación de otra persona |
| 5 | **Posible SSRF y lectura de archivos del servidor**: `FuenteDatos.url` se puede editar, y el ETL descarga cualquier URL o abre cualquier ruta absoluta (requiere nivel reportador) | `backend/app/api/etl/views.py:389-517` | Leer archivos del servidor o hacer peticiones a la red interna |
| 6 ❌ | ~~**El chat probablemente falla en HTTPS**, porque `VITE_API_URL` quedó como `http:/ia`~~. **Descartado:** el chat funciona en producción (Juan lo confirmó el 3 de diciembre de 2026) | Build del frontend | Ninguno |
| 7 ✅ | **Los archivos subidos y la ubicación de quien los subió quedan abiertos**: cualquiera, sin sesión, puede pedirle al asistente la lista de todos los archivos y ver las coordenadas del dispositivo con su precisión en metros. **Decisión (respuesta de Juan, 7 de diciembre de 2026):** se sigue pudiendo consultar, pero solo con la zona del reporte (por ejemplo, Chingaza), nunca el punto exacto | `ia-functions/app/domain/services/carga_documentos.py:554-582` y `consultar_archivos_subidos` | Exposición de la ubicación de personas (Habeas Data) y carga innecesaria en el servidor |

> [!warning] Por ubicar (7 de diciembre de 2026)
> [[William Herrera]] contó que en un estudio de seguridad que hizo **aparecían claves accesibles desde internet**, pero no recuerda dónde lo anotó. Hay que recuperarlo y cruzarlo con esta lista y con la recomendación 2 de la DTI ([[Infraestructura y proveedores de IA#Recomendaciones de la DTI]], [[2026-12-07 Dudas COLFLUX]]).

## Prioridad media

- `requiere_nivel` no revisa si el usuario está activo (`is_active`), y **los tokens no expiran**.
- `DEBUG=1` por defecto, `SECRET_KEY` con un valor por defecto, **CORS abierto** en el backend y en ia-functions, y ningún ajuste `SECURE_*`. Falta confirmar qué valores tiene el `.env` real.
- **Subida de archivos al ETL:** solo valida la extensión. No hay límite de tamaño ni revisión del contenido, y los errores le devuelven al cliente el texto de la excepción.
- `POST /ingest` de ia-functions no tiene autenticación en el código; solo lo bloquea nginx.
- Las páginas `/etl/*` no tienen control de acceso en el frontend. El frontend también manda sin token las escrituras de reglas e instituciones, lo que coincide con los hallazgos 1 y 2.
- El token del chat viaja en el cuerpo de la petición. Si la URL se resolviera como `http://ia`, iría sin cifrar.

## Calidad

- **No hay pruebas automáticas en ningún repo.**
- Las importaciones del ETL corren en hilos dentro de gunicorn y se pierden si el proceso se reinicia. La caché en memoria crece sin límite.
- **Posible bug sin verificar:** en `ia-carga/confirmar`, los mapeos se guardan sin `hoja`. Si se valida un Excel con `validar_carga`, que filtra por la hoja activa, no encontraría ningún mapeo. El asistente de mapeo usa otra validación, por sección, que sí maneja varias hojas. Hay que probarlo de punta a punta.
- Los sitios en EPSG 4686 o 4674 **no se reproyectan**, y se guardan como si estuvieran en 4326. La diferencia entre esos sistemas es de centímetros, así que en la práctica no afecta; el riesgo real son las coordenadas planas en metros ([[Carga de datos y plantillas#Listas de valores]]).
- El geoportal promedia unidades distintas en `resumen_geografico`. ia-functions ya se protege de eso, pero el backend no ([[Motor de IA (ia-functions)]]).

## Hallazgos de la línea base A0

Aparecieron al correr el bot en el entorno de pruebas, en diciembre de 2026 ([[Motor de IA (ia-functions)#Línea base A0 (diciembre de 2026)]]). **No se han confirmado en producción.**

- **`anyio` 4.16 tumba el servidor MCP** después de la primera sesión. En la rama se fijó `anyio==4.15.1`. Hay que saber qué versión corre en producción.
- **La descarga en Excel se prepara sin sesión iniciada** (pregunta S02 del banco), aunque lo decidido es que descargar exige sesión. Corregido en la rama el 28 de diciembre de 2026, sin desplegar.
- **Contenido:** la wiki tiene páginas que se contradicen sobre los niveles de acceso e información desactualizada del diplomado. Hay mediciones de CO₂ del IDEAM sin unidad.
- **Lo bueno:** no hubo fugas de información en las 4 preguntas que lo prueban.

## Hallazgos de la evaluación del 28 de diciembre de 2026

Salieron al comparar las copias de la API pública del 11 y del 28 de diciembre y al correr el bot en local (Juan). **Son para preguntarle al equipo:** puede haber una explicación que el frente de IA no conoce.

**Datos de la plataforma:**
- **Los sitios pasaron de 492 a 649.** Los 157 nuevos no tienen nombre, municipio ni departamento: 141 son de Ecopetrol y 16 no tienen proyecto. Ninguno tiene mediciones de gases.
- **543 de los 649 sitios no tienen departamento.** Por eso el bot no puede asegurar que en un departamento no haya sitios.
- **1.133 mediciones de CO₂ no tienen sitio ni proyecto.** Antes no había ninguna así. Suman al total, pero no se pueden ubicar en el mapa.
- **414 mediciones nuevas quedaron en un solo sitio, el 152 (Monquetiva)**, que antes tenía 6 en esa unidad. Subieron el promedio de Cundinamarca de 0,4134 a 0,5169 g/m²/h.
- **No se pudo saber si hay mediciones repetidas:** 251 de las 1.547 nuevas son idénticas a otra, y la API no trae un identificador.
- **Los 1.176 registros de materia orgánica muerta son de un proyecto llamado «TEST-bronce-temporal-borrar».** Parece de prueba, está en los datos públicos y el bot los muestra como reales.
- **El diccionario dice que el clima es del IDEAM**, pero en la plataforma ese proyecto no tiene registros de clima: están en SWAMP (4.959). Conviene corregir esa nota del diccionario.
- **6.574 de las 9.774 mediciones de CO₂ no tienen unidad.** Ya pasaba el 11 de diciembre. El bot las muestra «sin unidad» y no puede compararlas con el diccionario.
- **El máximo de CH₄ en µmol/m²/s es 68,5**, y el de las mediciones en nmol/m²/s es 1.086,85, unas 60 veces menor. Puede ser un error de unidad; William ya pidió revisarlo en la [[Auditoría de las preguntas A0]].

**API pública:**
- **`/api/proyectos/` devuelve el correo de los coordinadores**, visto en 2 de los 4 proyectos y sin iniciar sesión. Hay que confirmar con el equipo si debe ser público; si no, quitarlo de la respuesta.

**Contenido de la wiki que le falta al bot:**
- No hay guía para descargar datos en CSV (B39) ni información sobre la NDC (L07).
- La página de cómo se mide el carbono no menciona las torres (W04).

**Frontend:**
- **El formulario para reportar desde el territorio no envía nada.** En el código (`ReportarAvistamiento.tsx`, último commit del 28 de diciembre), «Enviar» solo muestra «¡Gracias por tu reporte!»; no llama al backend ni deja adjuntar la foto. La página dice que es una demo **después** de enviar, y el recorrido de ayuda dice que el reporte queda registrado. No se probó en producción.

## UX y accesibilidad (frontend)

- En el celular desaparece la navegación (no hay menú hamburguesa), y el panel del mapa mide 380 px fijos.
- Etiquetas sin `htmlFor`. El chat no tiene `role="dialog"`, ni manejo del foco, ni `aria-label` en el campo de texto.
- `lang="en"` en una aplicación en español.
- Hay demos en rutas de producción: avistamiento, Insights y el rango de validación "día de 6 a 18" escrito a mano.
- Google Tag Manager está instalado a medias, así que no mide.

Esto conecta con [[Diseño y accesibilidad]].

## Qué propone Juan

1. **Esta semana:** reportar en privado los hallazgos 1 a 5 y 7 (el 6 se descartó). Del 1 al 3 se arreglan con una línea cada uno, agregando el permiso que falta.
2. **Para el trabajo de Juan:** el 4 le toca a él, porque es parte del contexto e historial del asistente y de la protección de datos. La solución es derivar el `usuario` del token verificado y no de lo que manda el cliente.
3. **Transversal:** la DTI de la Javeriana ya mandó recomendaciones de seguridad, y la plataforma va a pasar por su revisión de vulnerabilidades ([[Infraestructura y proveedores de IA#Infraestructura actual y próxima fase]]). Conviene cruzar estos hallazgos con esas recomendaciones antes de reportarlos. En la [[2026-12-02 Revisión de la plataforma]] Juan propuso agregar Bandit a los Actions y hacer revisiones con criterios OWASP. Además: proponer pruebas mínimas (permisos y endpoints de escritura) y permisos cerrados por defecto en DRF (`DEFAULT_PERMISSION_CLASSES`).

Relacionado: [[Backend y frontend (código)]] · [[Catálogo de funcionalidades y roadmap]]
