# Complemento Open Enocean

Este complemento permite la compatibilidad con Enocean.

# Configuración

## Configuración del complemento

> **Consejo**
>
> Para utilizar el complemento, debes descargarlo, instalarlo y activarlo como cualquier otro complemento de Jeedom.

> **Importante**
>
> Lo más importante aquí es seleccionar tu controlador USB (puedes elegir «Auto», que funcionará con el adaptador Enocean USB300). Para cualquier otro modelo, es mejor seleccionarlo de la lista:

-   USB300: EnOcean\_GmbH EnOcean\_USB\_300\_DB
-   USB310: FTDI FT232R\_USB\_UART
-   Jeedom Smart: ttyS1

La otra opción disponible en esta página es: **Eliminar automáticamente los dispositivos excluidos**. Esta opción permite eliminar los dispositivos de Jeedom cuando se excluyen.

También puedes comprobar el estado de las dependencias y volver a ejecutarlas. En caso de problemas con el complemento, vuelve a ejecutar siempre las dependencias, aunque estén en orden; en caso de duda, hazlo.

## Compatibilidad

Puedes encontrar [aquí](https://compatibility.jeedom.com/index.php?v=d&p=home&plugin=openenocean) la lista de módulos compatibles con el complemento

# El complemento

Ve al menú «Plugins/Protocolo» para encontrar el plugin.

En esta página podrás ver los módulos que ya están incluidos.

En la parte superior de esta página hay varios botones (visibles dependiendo de si estás en modo experto o no)

-   Botón «Añadir»: permite añadir determinados módulos que no requieren emparejamiento o que necesitan que se les envíen comandos desde Jeedom
-   Botón «Inclusión»: este botón permite poner Jeedom en modo «Inclusión» (hay varios modos, aunque por el momento solo está disponible el primero).
-   Botón «Exclusión»: este botón permite poner Jeedom en modo «Exclusión»
-   Botón «Configuración»: este botón permite abrir la ventana de configuración del complemento
-   Botón «Salud»: este botón te permite obtener una visión general del estado de todos tus módulos

# Equipamiento

Al hacer clic en uno de tus módulos, accederás a su página de configuración:

-   Asignar un nombre al módulo
-   Activarla/mostrarla o no
-   Elegir el objeto principal
-   Asignarle una categoría
-   Definir un tiempo de espera de supervisión de la comunicación para determinados módulos
-   Deja un comentario

En la parte derecha encontrarás:

-   El perfil del equipo (normalmente se detecta automáticamente si el módulo lo permite)
-   Elige un modelo si hay varios disponibles para este perfil
-   Ver la imagen

# Equipos con configuración

En algunos módulos es posible que haya un botón «Configurar»; al hacer clic en él, accederás a una página que te permitirá configurarlo.

> **Importante**
>
> Aquí solo tienes que seleccionar todas las opciones y hacer clic en «Aplicar». (Atención: se enviarán todos los parámetros, así que asegúrate de confirmar bien todos ellos)

# Lista de compatibilidad

Encontrarás [aquí](https://compatibility.jeedom.com/index.php?v=d&p=home&search=&plugin=openenocean) una lista de compatibilidad de módulos con sus procedimientos de inclusión, en caso de que sean específicos.
