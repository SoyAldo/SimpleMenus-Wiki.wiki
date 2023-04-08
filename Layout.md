# ¿Para qué sirven los Layout?
El layout es una forma de establecer un diseño a un menú de una manera más fácil.

## ¿Cómo colocar el layout?
Para colocar un layout simplemente se necesita agregar el atributo "layout" en un menú. Luego agregar una lista de texto en donde colocaremos nueve objetos divididos por una coma.

Ejemplo:
```YML
title: "Layout example"
rows: 3

layout:
  - "panel,panel,panel,panel,panel,panel,panel,panel,panel"
  - "panel,-,-,-,-,-,-,-,panel"
  - "panel,panel,panel,panel,panel,panel,panel,panel,panel"

items:
  panel:
    material: "purple_stained_glass_pane"
```
Resultado:

![Layout example](https://cdn.discordapp.com/attachments/1027441172509102170/1094056632884924416/image.png)