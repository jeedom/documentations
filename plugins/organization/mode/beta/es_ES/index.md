# Plugin Mode

El complemento **Modo** te permitirá crear modos para gestionar fácilmente diferentes funciones *(hogar, alarma, presencia, etc.)* y realizar acciones automáticamente al pasar de un modo a otro.

# Configuración

Este complemento no requiere ninguna configuración especial y solo hay que activarlo tras la instalación.

## Configuración del equipo

Para acceder a los distintos equipos **Mode**, hay que ir al menú **Plugins → Organización → Mode**.

>**INFORMACIÓN**
>
>El botón «+ Añadir» permite añadir un nuevo dispositivo **Mode**.

Haz clic en un dispositivo en **Modo** para acceder a su página de gestión. La primera pestaña da acceso a las opciones de configuración del dispositivo:

- **Nombre del dispositivo**: Nombre del dispositivo Mode.
- **Objeto principal**: Indica el objeto principal al que pertenece el equipo.
- **Categoría**: Permite seleccionar la categoría del equipo.
- **Opciones**:
    - **Activar**: Permite activar el equipo.
    - **Visible**: Hace que el equipo sea visible.

- **Comando de bloqueo**: Casilla de selección para mostrar el comando de bloqueo en el widget.

La segunda pestaña nos permitirá definir los distintos modos del equipo, así como las acciones asociadas, si es necesario:

- **Añadir modo**: Haz clic en el botón para crear un nuevo modo en el dispositivo.

A continuación encontrarás la lista de los modos disponibles:

![Modos](../images/mode_screenshot1.png)

Haz clic en la línea de un modo para desplegar su configuración y acceder a la gestión de las acciones de entrada/salida. La ejecución de estas acciones puede estar condicionada por el modo desde el que se accede *(modo anterior)* en el caso de las acciones de entrada, o por el modo al que se va *(modo siguiente)* en el caso de las acciones de salida (véase [los ejemplos](#Exemples)).

>**INFORMACIÓN**
>
>Haz clic en el nombre del modo para cambiarlo. Atención: si se modifica el nombre de un modo, será necesario revisar todos los escenarios y dispositivos que hacían referencia a él con su nombre anterior.

# Controles

Se puede consultar la lista de comandos haciendo clic en el botón **Configuración avanzada** de un dispositivo en **Modo**. Cada modo creado en un dispositivo generará el comando de acción correspondiente, además de los comandos ya existentes:

- **Cierre**:
    - **Bloquear/Desbloquear**: Permite bloquear el termostato para evitar cualquier cambio de modo.
    - **Desbloquear**: Permite desbloquear el termostato.
>Debe marcarse la casilla **Control de bloqueo** para que este comando aparezca en el widget.

- **Modo**: Modo actual.
- **Modo anterior**: Modo anterior *(comando no visible por defecto)*.
- **Volver al modo anterior**: Permite volver al modo que estaba activo anteriormente.
- **Ir al modo siguiente**: Permite pasar al modo siguiente de la lista.

# Color de los botones de modo

Cada modo crea un comando de acción con el mismo nombre. En un widget personalizado, estos comandos disponen de tres parámetros:

- **#active_color#**: color del modo actual (por defecto `var(--bt-success-color)`) ;
- **#inactive_color#**: color de los demás modos (por defecto `var(--al-danger-color)`) ;
- **#current_color#**: toma el valor de #active_color# si el botón corresponde al modo actual; de lo contrario, toma el valor de #inactive_color#.

Los colores predeterminados se pueden cambiar en la configuración avanzada del control, en la pestaña **Pantalla**, en la sección **Parámetros opcionales del widget** (`active_color` y `inactive_color`). El widget se vuelve a mostrar cada vez que se cambia de modo.

# Ejemplos

## Modos de persiana

Ejemplo de dispositivo sin acciones de entrada ni de salida en los modos. Un dispositivo de este tipo puede resultar útil como desencadenante de un escenario o para condicionar acciones dentro de un escenario:

![Modo persiana](../images/mode_volet.png)

## Modos de presencia

Ejemplo de un dispositivo con acciones definidas al cambiar de modo. En este dispositivo, vamos a crear tres modos desde la pestaña **Modos** del dispositivo:

- **Presente**
- **Ausente**
- **Vacaciones**

![Modo «presencia»](../images/mode_presence_mode.png)

Cuando se activa el modo **Presente**, queremos que la alarma se desactive y que la calefacción pase al modo *Confort (2 acciones de entrada)*:

![Modo de presencia: acción de entrada](../images/mode_presence_entree.png)

Al salir del modo **Presente** para pasar al modo **Ausente** o **Vacaciones**, queremos que se active la alarma *(1 acción de salida)*:

![Modo de presencia: acción de salida](../images/mode_presence_sortie.png)

En cuanto a los modos **Ausente** y **Vacaciones**, vamos a crear en cada uno de ellos una acción de entrada para gestionar la calefacción: *Eco* para el modo **Ausente** y *Antihielo* para el modo **Vacaciones**:

![Modo «ausente por vacaciones»](../images/mode_presence_absent_vacances.png)

### Cómo funcionan los modos de presencia

- Al pasar del modo **Presente** al modo **Ausente**, se activa la alarma (acción de salida del modo **Presente**) y la calefacción pasa al modo *Eco* (acción de entrada al modo **Ausente**).
- Al pasar del modo **En casa** al modo **Vacaciones**, se activa la alarma (acción de salida del modo **En casa**) y la calefacción pasa al modo *Antihielo* (acción de entrada al modo **Vacaciones**).
- Al pasar del modo **Ausente** al modo **Presente**, la alarma se desactiva (acción de entrada al modo **Presente**) y la calefacción pasa al modo *Confort* (acción de entrada al modo **Presente**).
- Al pasar del modo **Ausente** al modo **Vacaciones**, la calefacción pasa al modo *Antihielo* (acción al activar el modo **Vacaciones**).
- Al pasar del modo **Vacaciones** al modo **Presente**, la alarma se desactiva (acción de entrada al modo **Presente**) y la calefacción pasa al modo *Confort* (acción de entrada al modo **Presente**).
- Al pasar del modo **Vacaciones** al modo **Ausente**, la calefacción pasa al modo *Eco* (acción al activar el modo **Ausente**).

## Modos de presencia alternativos

Modificamos ligeramente el ejemplo anterior para ilustrar el filtrado de acciones:

![Filtro](../images/mode_presence_filtre.png)

Para ello, la activación de la alarma ya no se realizará al salir del modo **Presente**, sino al entrar en los modos **Ausente** y **Vacaciones**. Tras la modificación, se obtiene el siguiente resultado:

![Presente](../images/mode_presence_bis_present.png)
![Ausente](../images/mode_presence_bis_absent.png)
![Vacaciones](../images/mode_presence_bis_vacances.png)

>**INFORMACIÓN**
>
>En los modos **Ausente** y **Vacaciones**, la alarma solo se activa si se viene del modo **Presente**. Si se pasa de **Ausente** a **Vacaciones** *(o al revés)*, la alarma ya está activada, por lo que no es necesario repetir la acción.

### Cómo funcionan los modos de presencia alternativos

- Al pasar del modo **Presente** al modo **Ausente**, se activa la alarma (acción de entrada en el modo **Ausente**) y la calefacción pasa al modo *Eco* (acción de entrada en el modo **Ausente**).
- Al pasar del modo **Presente** al modo **Vacaciones**, se activa la alarma (acción de entrada en el modo **Vacaciones**) y la calefacción pasa al modo *Antihielo* (acción de entrada en el modo **Vacaciones**).
- Al pasar del modo **Ausente** al modo **Presente**, la alarma se desactiva (acción de entrada al modo **Presente**) y la calefacción pasa al modo *Confort* (acción de entrada al modo **Presente**).
- Al pasar del modo **Ausente** al modo **Vacaciones**, la calefacción pasa al modo *Antihielo* (acción al entrar en el modo **Vacaciones**). La alarma no se activa.
- Al pasar del modo **Vacaciones** al modo **Presente**, la alarma se desactiva (acción de entrada al modo **Presente**) y la calefacción pasa al modo *Confort* (acción de entrada al modo **Presente**).
- Al pasar del modo **Vacaciones** al modo **Ausente**, la calefacción pasa al modo *Eco* (acción al activar el modo **Ausente**). La alarma no se activa.
