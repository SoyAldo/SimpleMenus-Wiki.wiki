```YML
# Título del menú.
title: ""

# Tamaño del menú.
# Valores aceptados: 9, 18, 27, 36, 45, 54
slots: 54

# Tamaño del menú.
# Valores aceptados: 1, 2, 3, 4, 5, 6
# Este atributo reemplaza "slots"
rows: 6

# Requisitos de apertura.
# Seguir la guía de https://github.com/SoyAldo/requirement-api
open_requirement: "requirement-api"

# Requisitos de apertura.
# Similar a "open_requirement"
# Seguir la guía de https://github.com/SoyAldo/requirement-api
# Este atributo reemplaza "open_requirement"
openRequirement: "requirement-api"

# Acciones de apertura.
# Seguir la guía de https://github.com/SoyAldo/action-api
open_commands: "action-api"

# Acciones de apertura.
# Similar a "open_commands"
# Seguir la guía de https://github.com/SoyAldo/action-api
# Este atributo reemplaza "open_commands"
openActions: "action-api"

# Acciones de apertura.
# Seguir la guía de https://github.com/SoyAldo/action-api
close_commands: "action-api"

# Acciones de apertura.
# Similar a "open_commands"
# Seguir la guía de https://github.com/SoyAldo/action-api
# Este atributo reemplaza "close_commands"
closeActions: "action-api"

# Intervalo de actulización del menú.
# El valor es en ticks.
# Valor por defecto es 0.
update_interval: 1

# Intervalo de actulización del menú.
# Similar a "update_interval"
# Este atributo reemplaza "update_interval"
updateInterval: 1

# Comando de apertura.
open_command: "command"

# Comando de apertura.
# Este atributo reemplaza "open_command"
openCommand: "command"

# Registrar el comando de apertura.
register_command: true

# Registrar el comando de apertura.
# Este atributo reemplaza "register_command"
registerCommand: true

# Comandos alternativos de apertura.
aliases:
  - "alias1"
  - "alias2"

# Argumentos del comando de apertura.
args
  - "{first}"
  - "{second}"
  - "{last}"

# Mensaje de utilización.
args_usage_message: ""

# Mensaje de utilización.
# Similar a "args_usage_message"
# Seguir la guía de https://github.com/SoyAldo/action-api
# Este atributo reemplaza "args_usage_message"
argsUsageActions: "action-api"

# Comando de apertura.
# Seguir la guía de https://github.com/SoyAldo/action-api
# Este atributo reemplaza "close_command, openCommand, register_command, registerCommand, aliases, args, args_usage_message, argsUsageMessage"
command: "command-api"

# Diseño predefinido del menú.
# Los objetos se definen en "items"
# Cada nueva linea de la lista es una fila del menú.
# Valores predefinidos:
# - : Vacio
layout:
  - "panel*9"
  - "panel,-*7,panel"
  - "panel*9"

# Animaciones del menú.
# Seguir la guía de https://github.com/SoyAldo/
animations: "animations-page"

# Objetos que se usaran en el menú.
# Seguir la guía de https://github.com/SoyAldo/
items: "items-page"
```