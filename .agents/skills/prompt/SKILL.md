---
name: prompt
description: Escribe un prompt autocontenido para que otra sesión haga o continúe una tarea. Usar cuando el usuario pida un prompt para otra sesión.
---

Escribir un prompt para que otra sesión, sin acceso a esta conversación, haga la tarea que indique el usuario. Sin indicación, la tarea es continuar el trabajo actual.

El prompt está listo cuando esa sesión puede hacer la tarea sin preguntar nada que esta sesión ya sepa, y no lleva más que eso. Incluir lo que aplique:

- **Tarea**: qué hacer, qué resultado se espera y qué queda fuera.
- **Contexto**: rutas, rama base, decisiones tomadas y lo ya verificado. Al continuar trabajo, incluir estado actual, pendiente y siguiente paso. Referenciar planes, issues o commits por ruta o URL en vez de copiarlos.
- **Cambios**: qué hacer con ellos según lo que indique el usuario; si no indica nada, dejarlos sin commit en el working tree.
- **Validación**: los comandos o criterios que prueban que la tarea está hecha.
- **Reporte**: qué informar al terminar.

Marcar como "sin verificar" lo que no se comprobó.

Entregar solo el prompt, en un bloque de código para copiarlo de una pieza.
