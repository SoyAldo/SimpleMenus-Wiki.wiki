# ¿Cómo hacer animaciones en tus menús?

## Linear
Las animaciones "linear" comienzan desde el menor número hasta el mayor número de los pasos.
Ejemplo:
```YML
title: "Ejemplo: linear"
rows: 1

animations:
  linear:
    type: "linear"
    speed: 5
    steps:
      0: [ "0:limePanel" ]
      1: [ "0:reset", "1:limePanel" ]
      2: [ "1:reset", "2:limePanel" ]
      3: [ "2:reset", "3:limePanel" ]
      4: [ "3:reset", "4:limePanel" ]
      5: [ "4:reset", "5:limePanel" ]
      6: [ "5:reset", "6:limePanel" ]
      7: [ "6:reset", "7:limePanel" ]
      8: [ "7:reset", "8:limePanel" ]
      9: [ "8:reset" ]

items:
  grayPanel:
    material: "gray_stained_glass_pane"
    slots: [ "0-8" ]
  limePanel:
    material: "lime_stained_glass_pane"
```

***

## Linear loop
Similar a "linear" pero una vez termina vuelve a iniciar.
Ejemplo:
```YML
title: "Ejemplo: linear loop"
rows: 1

animations:
  linear:
    type: "linear loop"
    speed: 5
    steps:
      0: [ "0:limePanel" ]
      1: [ "0:reset", "1:limePanel" ]
      2: [ "1:reset", "2:limePanel" ]
      3: [ "2:reset", "3:limePanel" ]
      4: [ "3:reset", "4:limePanel" ]
      5: [ "4:reset", "5:limePanel" ]
      6: [ "5:reset", "6:limePanel" ]
      7: [ "6:reset", "7:limePanel" ]
      8: [ "7:reset", "8:limePanel" ]
      9: [ "8:reset" ]

items:
  grayPanel:
    material: "gray_stained_glass_pane"
    slots: [ "0-8" ]
  limePanel:
    material: "lime_stained_glass_pane"
```

***

## Linear reverse
Las animaciones "linear reverse" comienzan desde el menor número hasta el mayor número de los pasos y una vez llega al final vuelve al inicio, desde el mayor número, hasta el menor número de los pasos.
Ejemplo:
```YML
title: "Ejemplo: linear reverse"
rows: 1

animations:
  linear:
    type: "linear reverse"
    speed: 5
    steps:
      0: [ "0:limePanel" ]
      1: [ "0:reset", "1:limePanel" ]
      2: [ "1:reset", "2:limePanel" ]
      3: [ "2:reset", "3:limePanel" ]
      4: [ "3:reset", "4:limePanel" ]
      5: [ "4:reset", "5:limePanel" ]
      6: [ "5:reset", "6:limePanel" ]
      7: [ "6:reset", "7:limePanel" ]
      8: [ "7:reset", "8:limePanel" ]
      9: [ "8:reset" ]

items:
  grayPanel:
    material: "gray_stained_glass_pane"
    slots: [ "0-8" ]
  limePanel:
    material: "lime_stained_glass_pane"
```

***

## Linear reverse loop
Similar a "linear reverse" pero una vez termina vuelve a iniciar.
Ejemplo:
```YML
title: "Ejemplo: linear reverse loop"
rows: 1

animations:
  linear:
    type: "linear reverse loop"
    speed: 5
    steps:
      0: [ "0:limePanel" ]
      1: [ "0:reset", "1:limePanel" ]
      2: [ "1:reset", "2:limePanel" ]
      3: [ "2:reset", "3:limePanel" ]
      4: [ "3:reset", "4:limePanel" ]
      5: [ "4:reset", "5:limePanel" ]
      6: [ "5:reset", "6:limePanel" ]
      7: [ "6:reset", "7:limePanel" ]
      8: [ "7:reset", "8:limePanel" ]
      9: [ "8:reset" ]

items:
  grayPanel:
    material: "gray_stained_glass_pane"
    slots: [ "0-8" ]
  limePanel:
    material: "lime_stained_glass_pane"
```

***

## Reverse
Las animaciones "reverse" comienzan desde el mayor número hasta el menor número de los pasos.
Ejemplo:
```YML
title: "Ejemplo: linear"
rows: 1

animations:
  linear:
    type: "linear"
    speed: 5
    steps:
      0: [ "0:limePanel" ]
      1: [ "0:grayPanel", "1:limePanel" ]
      2: [ "1:grayPanel", "2:limePanel" ]
      3: [ "2:grayPanel", "3:limePanel" ]
      4: [ "3:grayPanel", "4:limePanel" ]
      5: [ "4:grayPanel", "5:limePanel" ]
      6: [ "5:grayPanel", "6:limePanel" ]
      7: [ "6:grayPanel", "7:limePanel" ]
      8: [ "7:grayPanel", "8:limePanel" ]
      9: [ "8:grayPanel" ]

items:
  grayPanel:
    material: "gray_stained_glass_pane"
    slots: [ "0-8" ]
  limePanel:
    material: "lime_stained_glass_pane"
```

***

## Reverse loop
Similar a "reverse" pero una vez termina vuelve a iniciar.

***

## Reverse linear
Las animaciones "reverse linear" comienzan desde el mayor número hasta el menor número de los pasos y una vez llega al final vuelve al inicio desde el menor número hasta el mayor número de los pasos.

***

## Reverse linear loop
Similar a "reverse linear" pero una vez termina vuelve a iniciar.

***

## Random
Las animaciones "random" no tienen un orden definido.

***

## Random loop
Similar a "random" pero una vez termina vuelve a iniciar.