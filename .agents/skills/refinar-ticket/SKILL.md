---
name: refinar-ticket
description: Refina un ticket y devuelve solo las preguntas que debe responder su dueño.
---

Refinar en **solo lectura**, también en el gestor de tickets, el ticket que indique el usuario por link, texto o archivo. Partir de su intención y llegar al mínimo de preguntas para su dueño (negocio o producto).

1. **Leer todo**: ticket, comentarios, adjuntos, enlaces y tickets relacionados.
2. **Resumir la intención** en una o dos frases.
3. **Contrastar con el código**, si hay repositorio, cada comportamiento que el ticket pide o da por hecho, incluidos reglas, permisos, estados, errores y a quién más afecta. Si un paso puede fallar, comprobar que esté definido cómo sigue el flujo. Los hechos se averiguan, no se preguntan.
4. **Filtrar** cada duda. Va como pregunta solo si sus respuestas posibles cambian el comportamiento, la decisión es de negocio y no se puede inferir del ticket, su intención, el sistema actual, los estándares del repositorio o la lógica común. Al inferir:
   - Lo que se amplía conserva sus requisitos y permisos actuales; lo que el ticket no pide queda fuera del alcance.
   - Una función nueva no hereda por sí sola las restricciones de otras: si aplicarlas cambia quién puede hacer qué, es una decisión de negocio.
   - Un supuesto afirma un solo comportamiento y tiene respaldo en esas fuentes; si no, la duda no se puede inferir.
5. **Responder** en breve, solo con:
   - La intención.
   - Las preguntas, en un bloque de código listo para pegar, o el aviso de que no hay. Cada una empieza por la pregunta, concreta y fácil de responder; en la línea siguiente, hasta 50 palabras de contexto: qué pasa hoy, si se sabe, y una propuesta. Usar los términos del ticket, sin nombres de código ni conceptos técnicos ajenos.
   - Aparte, si los hay, los supuestos importantes, los acuerdos técnicos y lo que no se pudo abrir, porque podría resolver alguna duda. Omitir los detalles menores.
6. **Revisar las respuestas** cuando el usuario las traiga: indicar qué sigue abierto y qué contradice al ticket. Redactar el comentario con las definiciones solo si lo pide; lo publica el usuario.
