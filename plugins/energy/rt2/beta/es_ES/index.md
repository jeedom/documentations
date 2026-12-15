# Complemento EcoRT2

Este complemento permite gestionar un IPX 800 v4.

# Configuración del complemento

Una vez descargado el complemento, solo tienes que activarlo; no es necesario realizar ninguna configuración.

> **NOTA**
>
> En esta página puedes ver el estado del demonio que supervisa el ecoRT2.

# Configuración de los dispositivos

Se puede acceder a la configuración de los dispositivos ecoRT2 desde el menú «plugin» y, a continuación, «protocolo de domótica»:

Aquí encontrarás toda la configuración de tu equipo:

-   **Nombre del dispositivo ecoRT2**: nombre de tu dispositivo ecoRT2.
-   **Objeto principal**: indica el objeto principal al que pertenece el equipo.
-   **Activar**: permite poner en funcionamiento tu equipo.
-   **Visible**: hace que tu equipo aparezca en el panel de control.
-   **Categoría**: las categorías del equipo (puede pertenecer a varias categorías).
-   **IP**: La dirección IP del ecoRT2.
-   **Clave API**: clave API de ecoRT2 (por defecto, la clave API es «apikey»).
-   **Extensión**: aquí hay que indicar las extensiones presentes en el ecoRT2 para que Jeedom pueda consultarlas. Por ejemplo, para enOcean hay que poner ENO (si tienes varias, hay que separarlas con comas (``,``)). Normalmente se admiten todas las extensiones; para saber qué código de la extensión hay que introducir, consulta la documentación de la misma.

El complemento predeterminado no crea nada. Tendrás que hacerlo tú mismo según tu configuración, pero se te guiará en el proceso.

# Controles

## Acción

Los tipos de acción son los siguientes:

-   **On**: permite establecer una salida (o entrada virtual) en 1, o asignar un valor a una entrada analógica (o contador).
-   **Off**: permite poner a 0 una salida (o entrada virtual).
-   **Conmutador**: permite invertir el estado de una salida (o entrada virtual).

Existen los siguientes tipos de actuadores:

-   **Relés**
-   **Salida virtual**
-   **Contador**
-   **Cable de control**

> **NOTA**
>
> Algunos tipos de actuadores pueden ocultarse en función del tipo de acción.

A continuación, en función del tipo de acción y del actuador, hay varios parámetros que pueden ser:

-   número del relé
-   número de la salida virtual
-   número del contador y operación (p. ej., +200 o -100)
-   número del cable de control y valor del comando (0 confort, 1 eco, 2 protección contra heladas, 3 parada, 4 confort-1, 5 confort-2)

## Información

Hay diferentes tipos:

-   Instantánea del puesto
-   Relés
-   Salida virtual
-   Entrada digital
-   Contador
-   EnOcean
-   Índice del contador
-   Índice de tore
-   Índice de consumo
-   Índice de distribución de la bobina toroidal
-   Índice de teleinformación
-   Índice de entradas
-   Índice/Entrada del día
-   Acumulación del precio del contador
-   Acumulación de precios de Tore
-   Acumulación de premios «Tore Consumo»
-   Precio acumulado de Tore Distribution
-   Acumulación de premios de teleinformación
-   Total del precio por partida
-   Precio acumulado/Día por puesto
-   Cable de control

Para cada tipo, Jeedom te pedirá el número de la información que desees.
