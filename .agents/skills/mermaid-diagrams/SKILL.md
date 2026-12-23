---
name: mermaid-diagrams
description: Dibuja diagramas pequeños en la terminal con caracteres Unicode. Usar al mostrar un flujo, una arquitectura o una secuencia en el chat, o cuando el usuario pida un diagrama o un Mermaid.
---

# Diagramas en la terminal

Hasta 8 nodos, dibujar el diagrama a mano, con caracteres Unicode y en un bloque `text`:

- Cajas con `┌─┐│└┘`, bases de datos con `╭─╮│╰─╯`, puntas `▼ ▲ ► ◄` y cada etiqueta junto a su línea.
- De arriba hacia abajo, con las ramas en paralelo y 80 columnas como máximo.

Está listo cuando cada conexión tiene su punta en el nodo correcto y los bordes están alineados.

Con más de 8 nodos, si el usuario pide el código o si el destino es un documento, entregar el bloque `mermaid`, que se puede ver en Mermaid Live.
