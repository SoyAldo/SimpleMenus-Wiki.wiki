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

![Layout example](https://cdn.discordapp.com/attachments/1027441172509102170/1094057422085169163/image.png)

***

## ¿Existe una forma de acortar la colocación de los objetos en un layout?
La respuesta es que si existe una manera, el cual mostraremos en el siguiente ejemplo con el anterior ejemplo pero de la versión acortada.

Ejemplo:
```YML
title: "Layout example"
rows: 3

layout:
  - "panel*9"
  - "panel,-*7,panel"
  - "panel*9"

items:
  panel:
    material: "purple_stained_glass_pane"
```
Resultado:

![Layout example](https://cdn.discordapp.com/attachments/1027441172509102170/1094057422085169163/image.png)
