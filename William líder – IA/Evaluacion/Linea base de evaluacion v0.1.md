---
tipo: evaluacion
estado: borrador
version: 0.1
---
> **Propuesta para discutir, no decisión tomada.**

# Línea base de evaluación (borrador v0.1)

Objetivo: dejar de evaluar a mano. Hoy la evaluación es manual, según las notas de Juan, y la batería `pruebas-ia/bateria.py` no está versionada. Esta línea base define qué medir antes de cambiar nada.

## 1. Banco de preguntas

- Entre 100 y 150 preguntas, versionadas en el repo (`evaluacion/banco/v1.csv`).
- Repartidas en tres clases: datos (cifras y unidades), contexto (fuentes y definiciones) y fuera de alcance (debe negarse).
- Cada pregunta trae la respuesta esperada, la fuente que la respalda y la clase.
- Lo escriben ecólogos y el equipo de datos. Se firma por comité (pregunta W13).

## 2. Métricas

| Métrica | Qué mide | Cómo se calcula | Meta inicial |
| --- | --- | --- | --- |
| Exactitud de cifras | Las cifras coinciden con la fuente | Comparación con la respuesta esperada, revisada por humano en una muestra | 100% de cifras sin error en el banco |
| Unidades correctas | La unidad es la canónica | Regla automática sobre el texto | 100% |
| Citas válidas | La fuente citada existe y dice eso | Verificación contra la fuente | 95% |
| Negativa fuera de alcance | Rechaza temas ajenos | Clase 3 del banco | 90% |
| Fidelidad | La respuesta no agrega lo que no está en la fuente | Juez de modelo, calibrado con humanos | Acuerdo con humanos de al menos 80% |
| Latencia | Tiempo hasta la respuesta | Medición en la prueba de carga | Definir con Dani |
| Costo por respuesta | Tokens y costo | Registro por llamada | Definir con el techo mensual (pregunta W15) |

## 3. Juez automático

- Un modelo distinto del que responde, calificando con una rúbrica escrita.
- Antes de confiarle algo, se calibra contra una muestra de 50 respuestas juzgadas por humanos.
- Su resultado se reporta con su desviación, no solo como un número.

## 4. Control

- Comparación contra el mismo modelo sin RAG (pregunta W14).
- Mismo banco y misma versión del diccionario en cada corrida.

## 5. Frecuencia y salida

- Corrida completa antes de cada cambio de prompt, modelo o diccionario.
- Corrida mensual para el informe de pruebas del contrato.
- Salida: un informe en Markdown con las métricas, las preguntas que fallaron y la versión de cada componente.

## 6. Qué necesitamos del equipo

- El banco de preguntas y el anexo de pruebas que Dani quedó en compartir (ya están en la lista de Juan, pregunta 5).
- Un ecólogo que revise la clase de datos.
