---
tipo: tecnico
---
# Arquitectura y repositorios

> [!info] Fuentes
> Wiki del equipo (secciones `arquitectura/`, revisadas entre agosto y noviembre de 2026), repositorios de GitHub y pruebas al servidor de producción el 2 de diciembre de 2026.

## Componentes

```mermaid
flowchart LR
  U([Usuario]) --> FE[frontend<br/>React + Vite + TS]
  FE -->|/api| BE[backend<br/>Django + DRF + PostGIS]
  FE -->|/ia| IA[ia-functions<br/>FastAPI + RAG]
  IA -->|MCP / HTTP| BE
  BE --> DB[(PostgreSQL/PostGIS<br/>Lightsail managed)]
  IA --> VDB[(Postgres + pgvector)]
  IA --> S3[(Bucket Lightsail)]
  TG([Telegram @COLFLUXBOT]) --> IA
```

## Repositorios

Están en la organización [github.com/colflux](https://github.com/colflux). Todos son **públicos**, excepto `demo-repository`.

| Repo | Para qué sirve | Última actividad |
| --- | --- | --- |
| [`backend`](https://github.com/colflux/backend) | API Django + PostGIS: modelos de datos, ETL de Excel y CSV, geoportal en GeoJSON, usuarios y roles | nov. 2026 |
| [`frontend`](https://github.com/colflux/frontend) | React + TypeScript + Vite. Mapa con MapLibre, módulo ETL, chat, wiki y equipo | nov. 2026 |
| [`ia-functions`](https://github.com/colflux/ia-functions) | Motor de IA y bot de Telegram. Ver [[Motor de IA (ia-functions)]] | nov. 2026 |
| [`context`](https://github.com/colflux/context) | Documentación interna del equipo (MkDocs). Publicada en [colflux.github.io/context](https://colflux.github.io/context/) | nov. 2026 |
| `colflux-backend-ia` | Prototipo anterior en Django ("Inventario GEI") | sep. 2026 |
| `PrototipoCOLFLUX` | Primer prototipo: tiene el diccionario de campo y el notebook de análisis estadístico | sep. 2026 |
| `help` | — | sep. 2026 |

## Producción

- **Servidor:** AWS Lightsail, IP `44.213.47.34`, Ubuntu con nginx. El dominio **colflux.com** apunta a esa misma IP.
- **HTTPS:** el 2 de diciembre de 2026 ya funcionaba, con certificado válido y redirección de HTTP a HTTPS. En la reunión del 1 de diciembre todavía no estaba.
- **Rutas de nginx:**
  - `/` → frontend, un build estático;
  - `/api/`, `/admin/`, `/static/`, `/media/` y `/docs/` → backend (puerto interno 8001);
  - `/ia/` → ia-functions.
- En el servidor corren **dos backends**, en los puertos 8000 y 8001. ia-functions usa otro puerto, por ejemplo 8003, y el servidor MCP el 8002.
- **Máquina:** una sola instancia, `colflux-4gb`, sin recursos de sobra. La próxima fase está en [[Infraestructura y proveedores de IA#Infraestructura actual y próxima fase]].
- **Bases de datos** (las dos administradas por Lightsail):
  - backend: `colflux-DB`, PostgreSQL 16 con PostGIS (exige `sslmode=require`);
  - ia-functions: `COLFLUX-IA`, PostgreSQL 18 con pgvector.
- **Archivos:** bucket de Lightsail.
- **Despliegue:** cada PR que se mergea a `main` dispara GitHub Actions, que entra por SSH al servidor y ejecuta `git reset --hard origin/main` + `docker compose build` + `up -d --wait`. En el servidor solo se edita el `.env`.

## Flujo de trabajo con Git

- Ramas `feature/*` y `fix/*`, que entran a `main` **solo por Pull Request aprobado**. El PR lo revisa el equipo antes de aprobarlo. [[Daniel Ubaque]] es el responsable de que cada cambio quede desplegado, y las llaves SSH viven en la máquina, a la que no todos tienen acceso ([[2026-12-02 Revisión de la plataforma]]).
- **Propuesta (de Juan, 2 de diciembre de 2026):** agregar a los Actions pruebas en cada PR y un análisis de seguridad con Bandit. Hoy los Actions solo despliegan. `main` está protegida, o lo va a estar.
- Antes de crear una rama: `git fetch && git checkout -b feature/x origin/main`, porque ya hubo un PR contaminado con commits de otra rama.
- El modelo de ramas (GitHub Flow) sigue pendiente de validar con el equipo.

## Desarrollo local

Cada repo tiene su propio `docker-compose.yml`, y para el flujo completo se levantan los tres:

| Servicio | Puerto local | Comando |
| --- | --- | --- |
| backend | 8000 (+ Postgres 5432) | `docker compose up --build` |
| ia-functions | 8001 (+ pgvector 5433, MCP 8002) | `cp .env.example .env` y `docker compose up -d db api mcp-backend` |
| frontend | 3000 | `docker compose --profile dev up` |

- Las variables `VITE_*` del frontend se **incrustan al compilar**. Cambiarlas exige reconstruir la imagen; reiniciar no basta.
- Si el backend se conecta a la base de Lightsail sin SSL, el error dice `password authentication failed`, pero la contraseña no es el problema.

Guía completa: [Levantar el ecosistema COLFLUX](https://colflux.github.io/context/arquitectura/guia-desarrollo-local/).

## Modelo de datos

- La fuente de verdad son los modelos de Django.
- La ruta `/db` del frontend muestra el diagrama ERD y el catálogo de campos. Se genera al compilar desde `catalogo.json` (comando `generate_catalogo`).
- También hay una copia editable en dbdiagram.io y dbdocs, que se sincroniza a mano con DBML.
- Hay propuestas pendientes de validar para torres EC, ecosistema, cobertura, disturbio, microtopografía y exposición externa.

## Rutas del frontend

`/` · `/mapas` · `/data` · `/dashboard` · `/db` · `/team` · `/reportar` (formulario y avistamiento) · `/etl/upload-bronce` · `/etl/upload-torre` · `/etl/mapeo` · `/etl/datos` · `/etl/reglas/campo` · `/etl/reglas/detalle` · `/etl/reglas/validacion` · `/reset-password`

Relacionado: [[Stack técnico]] · [[Carga de datos y plantillas]]
