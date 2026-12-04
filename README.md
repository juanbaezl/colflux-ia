# COLFLUX · Frente de IA

Base de conocimiento compartida del frente de IA del Objetivo 2 de COLFLUX. Es un vault de Obsidian: se abre la carpeta del repositorio como vault y los enlaces entre notas funcionan solos. Las convenciones están en `CLAUDE.md`.

## Mapa

| Área | Notas |
| --- | --- |
| **Proyecto** | [[Ficha del proyecto]] · [[Contexto científico]] · [[Aliados]] · [[Anexo 2 - Documento técnico]] · [[Cocreación con aliados]] |
| **Plataforma (Objetivo 2)** | [[Objetivo 2]] · [[Geoportal]] · [[Dashboard]] · [[Wiki COLFLUX]] · [[Asistente IA y bot]] · [[Plan de trabajo OE2]] |
| **Técnico** | [[Motor de IA (ia-functions)]] · [[Infraestructura y proveedores de IA]] · [[Hallazgos de seguridad y calidad]] · [[Backend y frontend (código)]] · [[Arquitectura y repositorios]] · [[Catálogo de funcionalidades y roadmap]] · [[Stack técnico]] · [[Carga de datos y plantillas]] · [[Diseño y accesibilidad]] · [[Retos técnicos]] · [[Insumos para lineamientos éticos]] |
| **Documentos (HTML)** | [[Documentos]] |
| **Personas** | [[Directorio]] |
| **Recursos** | [[Recursos y accesos]] |
| **Seguimiento** | [[Pendientes]] · [[Preguntas abiertas]] |

## Pendientes

```tasks
not done
sort by due
```

## Últimas reuniones

```dataview
TABLE fecha, asistentes
FROM "Reuniones"
WHERE tipo = "reunion" OR tipo = "preparacion"
SORT fecha DESC
LIMIT 10
```

## Cómo empezar

1. Clonar el repositorio y abrir la carpeta como vault en Obsidian.
2. Activar los plugins de la comunidad cuando Obsidian lo pida (Dataview, Tasks y Excalidraw ya vienen configurados).
3. Para sincronizar: `git pull` antes de editar y `git pull` + `git push` al terminar. Se puede automatizar con el plugin Obsidian Git.
4. Instalar Graphify, que arma un grafo de las notas para que Claude Code consulte menos archivos:
   - `uv tool install graphifyy==0.9.126` y luego `uv tool update-shell`, para que el comando `graphify` quede en el PATH. Sin eso, los hooks de `.claude/settings.json` fallan en cada búsqueda;
   - después de editar notas, correr `graphify update .`;
   - las reglas de confidencialidad están en `CLAUDE.md`.
