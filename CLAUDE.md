# Convenciones de esta base de conocimiento

Vault de Obsidian del **frente de IA del Objetivo 2 de COLFLUX** (Juan Baez y William Herrera). Se alimenta de forma progresiva con reuniones, correos, revisiones de código e instrucciones del equipo. Lo usan dos personas, así que se escribe en tercera persona ("Juan revisó", "William propuso") o en plural ("el frente de IA"), nunca en primera persona del singular.

## Estructura

- `README.md`: índice principal y cómo empezar.
- `Proyecto/`: qué es COLFLUX, sus objetivos y sus aliados.
- `Objetivo 2/`: la plataforma tecnológica: motor de IA, bot, datos, stack, hallazgos, retos y lineamientos éticos.
- `Personas/`: una nota por persona con frontmatter `tipo: persona`. `Directorio.md` las lista con Dataview.
- `Reuniones/`: una nota por reunión con el nombre `AAAA-MM-DD Tema.md` y frontmatter `tipo: reunion` (o `preparacion`), `fecha` y `asistentes` (con wikilinks).
- `Documentos/`: documentos en HTML (exploraciones, resúmenes, propuestas). `Documentos.md` los lista con un encabezado por documento, para enlazarlos con un wikilink a `Documentos#Título`.
- `Recursos/`: enlaces, carpetas y accesos.
- `Pendientes.md`: tareas con el formato del plugin Tasks (`- [ ] texto 📅 AAAA-MM-DD`).
- `Preguntas abiertas.md`: dudas por resolver. Cuando una se resuelve, se pasa el dato a su nota y se tacha la pregunta, con la fuente y la fecha.

## Reglas

- Cada dato vive en **una sola nota**. Las demás notas enlazan a ella con wikilinks, no copian el dato.
- Cuando entra información nueva (una reunión, un correo), se crea su nota en `Reuniones/` y **además** se actualizan las notas temáticas a las que afecta.
- Si una fuente nueva contradice algo, se actualiza el dato y se deja constancia de la fuente y la fecha.
- **Aquí no van temas personales** (contratos, pagos, informes de cada contratista): cada uno los lleva en su propio vault. Una nota de este repo no debe enlazar a notas que no estén en este repo.
- No se guardan datos científicos, código del proyecto ni copias de los Anexos: la cláusula de confidencialidad de los contratos los cubre. Solo van notas propias y enlaces.
- La carpeta compartida del proyecto (SharePoint de la PUJ) se descarga **fuera de este repo**. Se lee desde ahí y aquí solo se resume. Nunca se copian archivos de esa carpeta al repo.
- **Seguridad:** los repositorios de la organización `colflux` son públicos. Los hallazgos de seguridad se reportan en privado a Dani y a Viviana, no en issues. Este repo es privado y debe seguir así.
- Antes de hacer `push`, se hace `pull` para no pisar los cambios del otro.
- Todo se escribe en español de Colombia.

## Graphify (grafo de conocimiento)

- `graphify-out/` tiene un grafo de las notas (encabezados, enlaces y secciones). Se versionan `graph.json`, `GRAPH_REPORT.md` y `manifest.json`; la caché y `graph.html` no.
- Después de editar notas: `graphify update .` (local, sin modelo y sin costo).
- **Confidencialidad:** la pasada semántica (`/graphify . --update`) se hace solo desde Claude Code. **Nunca** con `graphify extract` ni con claves de APIs externas (Gemini, OpenAI, Kimi, etc.), porque mandaría las notas a terceros. Tampoco se conecta Graphify Cloud.
- Los hooks de `.claude/settings.json` llaman al comando `graphify`, que tiene que estar en el PATH (`uv tool install graphifyy==0.9.126` y `uv tool update-shell`).

## graphify

This project has a knowledge graph at graphify-out/ with god nodes, community structure, and cross-file relationships.

Rules:
- When graphify-out/graph.json exists, run `graphify query "<question>"` before your first grep, search or source-file read for a codebase question, and put this rule in every subagent prompt that explores code. Read raw files only for lines the graph or an earlier read already located. Use `graphify path "<A>" "<B>"` for relationships and `graphify explain "<concept>"` for focused concepts. When the answer is under a Markdown heading, `graphify section "<heading>"` prints that section's text, so the .md need not be opened. These return a scoped subgraph, usually much smaller than GRAPH_REPORT.md or raw grep output.
- If graphify-out/wiki/index.md exists, use it for broad navigation instead of raw source browsing.
- Read graphify-out/GRAPH_REPORT.md only for broad architecture review or when query/path/explain do not surface enough context.
- After modifying code, run `graphify update .` to keep the graph current (AST-only, no API cost).
- A committed graphify-out/graph.json is rewritten whole on every build, so a large diff to it in a pull request is expected. Do not flag it as churn or suggest skipping the graph rebuild or its hooks.
