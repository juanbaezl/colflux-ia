---
tipo: reunion
fecha: 2026-12-09
asistentes: ["[[Milena González]]", "[[Paola Lozano]]", "[[Andrea Chaparro]]", "[[Jenny Díaz]]", "[[Viviana Bautista]]", "[[Daniel Ubaque]]", "[[Alex González]]", "[[William Herrera]]", "Juan Baez"]
fuente: Resumen de Juan después de la reunión (la grabación no se guardó)
---
# Reunión semanal del equipo — 9 de diciembre de 2026

Fue la reunión semanal de todo el equipo, que esta vez cayó en miércoles porque el martes 8 fue festivo.

> [!info] Sobre la fuente
> La grabación no se guardó. La nota sale de lo que Juan recordó al salir, así que solo registra lo que tiene que ver con el frente de IA y lo que se acordó. La lista de asistentes es la del equipo habitual, menos Fabio. No se verificó persona por persona.

## Asistencia

- Estuvo todo el equipo menos [[Fabio Rodríguez]], que **al parecer ya no sigue en el proyecto**. Falta confirmarlo.

## Lo que presentó el frente de IA

Juan presentó la [[Documentos#Presentación de la reunión del 9 de diciembre|presentación de la reunión]], con la [[Documentos#Comparación de arquitecturas|comparación de arquitecturas]] y el flujo de evaluación.

- **Todos aprobaron** la comparación, el flujo de evaluación (corridas A0 a A3) y la regla de decisión. Nadie pidió cambios.
- Juan dijo que el frente arranca ya con **el flujo de evaluación y la integración del orquestador propuesto** ([[Motor de IA (ia-functions)#Propuesta de orquestador (2 de diciembre de 2026)]]).
- El [[Banco de evaluación]] no se mostró. Tampoco se habló de la privacidad de quién registró una medición, del crecimiento del prompt ni de presupuesto para modelos.

## Decisiones

- **Acceso a Cerebras:** [[Daniel Ubaque]] lo comparte entre el 9 y el 10 de diciembre. Por ahora es lo único que se da para modelos; no hubo más presupuesto.
- **Datos para las pruebas:** se empieza con los datos de demostración del backend (`seed_ghg_data`). Después el equipo pasa una copia de los datos reales y las corridas se repiten con ella.
- **Dónde va el código:** en `ia-functions`, en una **rama nueva**.

## Próximas reuniones

- **Hoy, 9 de diciembre:** una reunión aparte sobre los temas administrativos.
- **Viernes 11 de diciembre (por confirmar):** una reunión para empezar a conocer el ETL ([[Retos técnicos#1. Estandarización y ETL de datos semiestructurados]]).
- **Martes 15 de diciembre:** la siguiente reunión semanal de todo el equipo.

Las tareas del frente de IA están en [[Pendientes]].
