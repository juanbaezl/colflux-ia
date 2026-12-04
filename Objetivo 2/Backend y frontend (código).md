---
tipo: tecnico
revisado: 2026-12-02
---
# Backend y frontend (código)

> [!info] Fuente
> Lectura del código de [`backend`](https://github.com/colflux/backend) (commit `0ecfcee`, del 29 de noviembre de 2026, con 133 commits) y de [`frontend`](https://github.com/colflux/frontend) (commit `eb42344`). La autora principal de los dos es [[Viviana Bautista]]. Los hallazgos de seguridad están aparte, en [[Hallazgos de seguridad y calidad]].

## Backend (Django)

- **Una sola app, `app/`:**
  - modelos en `app/models/*.py`;
  - API en `app/api/<dominio>/views.py`, con las rutas en `app/api/urls.py`;
  - reglas de autollenado en `app/reglas/`;
  - 9 comandos de gestión, entre ellos `generate_catalogo` (genera `catalogo.json` y DBML) y las cargas de geometrías del DANE.
- **Permisos:**
  - la clase base `DataPortalModelViewSet` deja todo abierto (`AllowAny`, sin autenticación);
  - cada ViewSet le **suma** `TokenAuthentication` y la regla `EscrituraRequiere<nivel>`;
  - las vistas planas usan el decorador `@requiere_nivel`;
  - no hay permisos por defecto en `settings.py`. **Si alguien olvida agregar el permiso, la ruta queda abierta.**
- **Sin pruebas automáticas (0 tests) ni CI de pruebas.** El despliegue solo hace un `curl` a `/api/geo/sitios/` después de subir.
- **Operación:**
  - `gunicorn` con 4 workers;
  - las importaciones corren en **hilos dentro del proceso**: si se reinicia, se pierden;
  - los DataFrames se guardan en la caché en memoria **sin expiración** y no se comparten entre workers.

### Modelo de datos

| Dominio | Modelos |
| --- | --- |
| Geografía | `Region` → `Departamento` → `Municipio` → `Vereda`, con polígonos del DANE en SRID 4326 |
| Sitio y muestreo | `Sitio` (latitud y longitud son la fuente de verdad; `geom` se deriva **sin reproyectar** según el sistema de referencia) → `UnidadExperimental` → `UnidadMuestreo` → `Parcela`, `Transecto`, `MonitoreoParcela` |
| Flujos | `MuestraGEI` → `SubmuestraGEI` (fecha, hora, momento, `condicion_luz`, valor), `MuestraAmbiental` |
| Biomasa | `MuestraBiomasa` → `IndividuoArboreo` |
| MOM | `MuestraMOM` |
| COS | `CaracterizacionMuestreoSuelo`, `MonitoreoSuelo`, `SubmuestraSuelo` |
| Torre EC | `TorreEc` → `MuestraTorre` → `SubMuestraTorre` |
| Personas | `Usuario` (con nivel e institución), `RolUsuario`, `SolicitudNivel`, `Proyecto`, `Institucion` |
| Catálogos | Clasificaciones; cobertura, disturbio y ecosistema (modelos `*Manual`); publicaciones; reglas de autollenado |
| ETL | `FuenteDatos`, `CargaArchivo`, `MapeoColumna`, `FilaBronce`, `CeldaBronce` |

**Lo que no existe en el modelo de datos:**
- observaciones cualitativas;
- reportes del formulario "Reportar";
- consentimiento o Habeas Data;
- un **campo de origen por medición**. Solo `MuestraAmbiental` y `MuestraTorre` apuntan a su fuente; en flujos, biomasa, MOM y COS, la procedencia solo se puede reconstruir desde un JSON (`CargaArchivo.pks_importados`).

### Endpoints útiles para el asistente

- **Lectura pública:**
  - `geo/sitios`, `geo/series` (sin paginación), `geo/resumen` (con `nivel` y `categoria`), `geo/resumen-categorico`;
  - `reportes/{biomasa,cos,mom}`;
  - `etl/campos-destino` y `etl/plantilla/detalle`, que devuelve el **diccionario de datos en JSON**.
- **Escritura por IA:** `ia-carga/subir/` y `ia-carga/<id>/confirmar/`, con nivel reportador. Pero **no hay endpoint para escribir mediciones individuales**: todo entra como archivo.
- **Identidad:** el asistente solo puede verificar el token del propio usuario con `GET /api/auth/me/`. No hay token de servicio ni auditoría de lo que hace el chat.

## Frontend (React)

- **Stack:** React + TypeScript + Vite + Tailwind + MapLibre. El estado usa **Zustand + TanStack Query**, no Redux.
- **Sesión:** el token se guarda en `localStorage` (clave `colflux-auth`). No hay un control central de rutas: cada página se protege por su cuenta.
- **Rutas y acceso:**

| Ruta | Acceso | Nota |
| --- | --- | --- |
| `/`, `/mapas`, `/dashboard`, `/reset-password` | Público | |
| `/reportar` | Público | El botón "Subir" pide nivel reportador |
| `/reportar/formulario` | Reportador | Mapeo asistido por IA real (`ia-carga`), pero **no hay ningún enlace que lleve ahí** |
| `/reportar/avistamiento` | Reportador | **Demo:** no envía nada y la "foto" es un elemento decorativo. Tampoco tiene enlace |
| `/etl/*` (7 rutas) | ⚠️ **Sin control de acceso** | Bronce, torre, mapeo, datos y reglas |
| `/db` | Investigador | Diagrama ERD y catálogo |
| `/data` | Reportador | Proyectos y fuentes |
| `/team` | Administrador | Usuarios, instituciones y solicitudes de nivel |

- **Chat** (`ChatWidget`, en todas las páginas):
  - envía `{message, usuario, token}`, con `usuario = usuario-<id>` si hay sesión o un id anónimo por pestaña si no;
  - el historial vive en memoria;
  - permite subir archivos en tres pasos, con la geolocalización del dispositivo;
  - **no renderiza markdown y no tiene audio**;
  - muestra miniaturas, el botón de Excel y las fuentes.
- **Variable del chat:** `VITE_API_URL` (por defecto `http://localhost:8001`). El valor que causa el bug (`http:/ia`) **no está en el repo**: viene del `.env` del servidor.
- **Insights IA:** es texto escrito a mano y no tiene ruta (en el menú aparece como "próximamente"). Se retiró a propósito para no mostrar datos de ejemplo ([[Catálogo de funcionalidades y roadmap]]).
- **Otros detalles:**
  - un workflow de GitHub Pages ya no funciona;
  - Google Tag Manager solo tiene la parte `noscript`, así que **no mide a nadie**;
  - `index.html` tiene `lang="en"` y el título "frontend-colfux";
  - **en el celular desaparece la navegación**, porque no hay menú hamburguesa.

## Prototipos antiguos (solo referencia)

- **`PrototipoCOLFLUX`:** Spring Boot + JavaScript puro. Tiene el diccionario de campo original (`wiki_colflux.csv`, 82 términos con reglas), las valoraciones de la comunidad (F60) y el notebook de correlaciones de Guatavita (F62).
- **`colflux-backend-ia`:** el antecesor del backend actual. Cargó las geometrías del DANE (33 departamentos, 1.121 municipios y unas 550.000 veredas y manzanas) y diseñó una tabla de resumen geográfico mensual (`ResumenGeoMensual`) que no se implementó.

Relacionado: [[Arquitectura y repositorios]] · [[Carga de datos y plantillas]] · [[Motor de IA (ia-functions)]]
