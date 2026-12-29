---
tipo: indice
---
# Documentos

Documentos en HTML del frente de IA. Se abren en el navegador y se imprimen a PDF desde ahí. Los diagramas cargan desde internet (Mermaid), así que al abrirlos hace falta conexión.

## Exploración del proyecto

[exploracion-proyecto.html](exploracion-proyecto.html). Es el contexto completo de COLFLUX para alguien de sistemas:
- el problema científico, los objetivos, las ventanas, los aliados y la gobernanza;
- cómo se mide el carbono;
- el Objetivo 2 y los perfiles de IA;
- el inventario de datos y su recorrido hasta la plataforma;
- para qué se usan, los riesgos y un glosario.

Versión 0.1 del 3 de diciembre de 2026, de Juan Baez.

## Exploración del motor de IA

[exploracion-motor-ia.html](exploracion-motor-ia.html). Cubre:
- cómo funciona hoy `ia-functions`, con diagramas sacados del código;
- el diagnóstico y las dudas abiertas;
- 11 propuestas de cambio que no rompen lo que existe.

Versión 0.1.1 del 2 de diciembre de 2026, de Juan Baez.

## Resumen para la integración con William

[resumen-integracion-william.html](resumen-integracion-william.html). Resume los dos documentos anteriores y termina con las preguntas del lunes 7 de diciembre. Lo preparó Juan Baez para la [[2026-12-04 Integración con William]].

## Comparación de arquitecturas

[comparacion-arquitecturas.html](comparacion-arquitecturas.html). Compara el asistente actual (`ia-functions` en `main`, commit `633e716`) con el orquestador propuesto por el frente de IA y diseña cómo medirlos con el flujo de evaluación:
- las dos arquitecturas, pieza por pieza;
- lo que se espera en costo y los riesgos de la propuesta;
- las corridas, una pieza a la vez (A0 a A3), el banco, las métricas y la regla de decisión;
- lo que hace falta para correrla y las preguntas para la reunión del 9 de diciembre.

Versión 0.1.5 del 21 de diciembre de 2026, de Juan Baez. Todo el equipo la aprobó en la [[2026-12-09 Reunión semanal del equipo]], en la versión 0.1.4. Ya hay resultados de A0 y de A1 y A2 juntas; A3 sigue sin correr (28 de diciembre de 2026). Las cifras están en [[Banco de evaluación#Avance de las corridas]]. El motor modular, con el que se van a armar A1 y A2, está descrito en [[Motor de IA (ia-functions)#Motor modular (21 de diciembre de 2026)]].

## Presentación de la reunión del 9 de diciembre

[reunion-equipo-2026-12-09.html](reunion-equipo-2026-12-09.html). Es la versión corta de la [[#Comparación de arquitecturas]] para mostrar en la reunión semanal de todo el equipo: el flujo de evaluación, las dos arquitecturas, la regla de decisión, la medición de tokens y lo que el frente de IA necesita del equipo. Preparada por Juan Baez el 9 de diciembre de 2026.

## Presentación de la reunión del 15 de diciembre

[reunion-equipo-2026-12-15.html](reunion-equipo-2026-12-15.html). Muestra a todo el equipo los resultados de la línea base A0: la precisión, el flujograma de la evaluación, el consumo del bot y del juez, las causas de las fallas y lo que sigue. Enlaza los artefactos de Claude con el detalle de las pruebas. Preparada por Juan Baez el 15 de diciembre de 2026 para la [[2026-12-15 Reunión semanal del equipo]].

## Presentación de la reunión del 22 de diciembre

[reunion-equipo-2026-12-22.html](reunion-equipo-2026-12-22.html). Página interactiva sobre la arquitectura modular del asistente: se escoge una arquitectura (la actual, A1 o A2) o el modelo del agente general, y se ve cómo cambian el recorrido de la pregunta y el archivo de configuración. Compara un cambio antes y después del motor modular, muestra las corridas de A0 y del motor modular, deja probar la regla de decisión con cifras de ejemplo y lista lo que queda fuera del archivo. A1 y A2 aparecen como «por construir». Preparada por Juan Baez el 22 de diciembre de 2026 para la reunión semanal. Versión para ver en línea, privada de Juan: [Arquitectura modular del asistente](https://claude.ai/artifact/BSbGKiLHRbYf5VhzNnYoVa).
