---
tipo: indice
---
# Directorio

Cada persona tiene su propia nota en esta carpeta. Para agregar a alguien, crea una nota con el frontmatter `tipo: persona` y los campos `rol`, `frente`, `organizacion` y `correo`.

```dataview
TABLE rol AS "Rol", frente AS "Frente", correo AS "Correo"
FROM "Personas"
WHERE tipo = "persona"
SORT frente ASC, file.name ASC
```

## Otras personas mencionadas

Son personas que se nombraron en reuniones, pero de las que todavía no se sabe lo suficiente para crearles una nota. Cuando se sepa más, se les crea su nota.

| Nombre | Lo que se sabe | Fuente |
| --- | --- | --- |
| Gerald | Mujer. Tiene las coordenadas que faltan de los datos de Ecopetrol y sale a campo seguido. ¿Del Objetivo 1? | [[2026-12-01 Reunión semanal OB2]] |
| Alejo | Experto en torres Eddy Covariance. Valida la visualización y los datos de torres | [[2026-12-01 Reunión semanal OB2]] |
| Camilo Chica | Comunicaciones. Decide sobre el manual de marca | [[2026-12-01 Reunión semanal OB2]] |
| Jonas | Su equipo es el que más responde el ejercicio de Telegram | [[2026-12-01 Reunión semanal OB2]] |
| Edna | Equipo social (¿Objetivo 3?) | [[2026-12-01 Reunión semanal OB2]] |
| María | Contacto con "la dirección", por un tema de datos | [[2026-12-01 Reunión semanal OB2]] |
| Juliana | De la dirección. La reunión con ella ya no se pudo hacer | [[2026-12-01 Reunión semanal OB2]] |
