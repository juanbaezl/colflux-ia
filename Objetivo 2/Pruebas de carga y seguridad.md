---
tipo: pruebas
fecha: 2026-12-29
---
# Pruebas de carga y seguridad del asistente

Pruebas sobre el motor modular ([[Motor de IA (ia-functions)]]), hechas por el frente de IA contra una instancia de prueba aparte y el bot publicado. No tocan `colflux.com`.

## Carga

El 29 de diciembre se midió cuántas personas a la vez aguanta el asistente, con la versión `08ca99e` de `feat/arquitectura-modular`, en una instancia de 2 procesadores y 6 GB, con Cerebras real y una copia de los datos del 22 de diciembre.

| Personas a la vez | Espera típica | 95 % hasta |
|---|---|---|
| 20 | 2,0 s | 3,0 s |
| 30 | 4,7 s | 7,2 s |
| 40 | 6,2 s | 12,5 s |
| 80 | 11,7 s | 15,7 s |
| 120 | 19,6 s | 25,3 s |

- Meta: 95 % en 10 s o menos. Se cumple hasta 30 personas a la vez.
- Con 120 siguió contestando sin fallas; la más lenta tardó 32,8 s.
- La cola se forma en el asistente (unas 5 preguntas por segundo). Cerebras respondió en 0,6 s y no rechazó ninguna.
- Ninguna conversación se mezcló con otra. Costo total: unos USD 4,50 con los precios de la línea base.

Sugerencias para el motor: atender el chat con más de un proceso (hoy `uvicorn` arranca con uno solo), guardar el cálculo de búsqueda de cada pregunta, reutilizar las conexiones a la base (`app/db/session.py`) y probar `OMP_NUM_THREADS=1`.

El script quedó en la rama `pruebas/carga`, sacada de `feat/arquitectura-modular` (sin fusionar todavía). El informe para el equipo está en la carpeta compartida, en `Plataforma / Inteligencia Artificial`.

## Seguridad

Se preparó una prueba de seguridad de la información (inyección de prompts, fuga del sistema y de infraestructura, abuso de herramientas, datos personales). Falta correrla. Los hallazgos se comparten en privado con Dani y Viviana, no en este repo ni en los repos públicos.

## Pendiente

- Repetir la carga cuando el motor cambie y comparar versiones.
- Correr la prueba de seguridad y pasar los hallazgos a Dani y Viviana.
- Confirmar con Juan los precios por token del modelo.
