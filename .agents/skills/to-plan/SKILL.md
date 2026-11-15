---
name: to-plan
description: Convierte la conversación en un plan de implementación que otra sesión pueda ejecutar, guardado en `~/Projects/to-do/`. Usar cuando el usuario pida un plan para que otra sesión lo implemente.
---

Sintetizar lo ya conversado en un plan que otra sesión, sin acceso a esta conversación, pueda ejecutar. Si queda abierta una decisión que cambia el plan, preguntarla antes de escribir.

Guardarlo en `~/Projects/to-do/<carpeta-del-repo>/<NN>_<slug>.md`, salvo que las instrucciones indiquen otra carpeta. `NN` sigue la numeración de esa carpeta.

El plan está listo cuando quien lo ejecute no necesita preguntar nada que esta sesión ya sepa. Contiene:

- **Objetivo**: qué se consigue y por qué.
- **Decisiones**: lo ya decidido, para no volver a discutirlo.
- **Alcance**: qué archivos o módulos se tocan y qué queda fuera.
- **Fases** (F1, F2…): cambios, criterio de aceptación observable, cómo validarlo y de qué fases depende.
- **Validación final**: los comandos que deben pasar al terminar.

Usar rutas y nombres concretos. Verificar contra el repositorio las rutas, nombres y comandos citados; marcar lo que quede sin comprobar. Incluir código solo cuando fije una decisión, como un schema o una firma.

Al terminar, dar la ruta completa del plan.
