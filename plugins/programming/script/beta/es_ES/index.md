# Script de plugin

Complemento que permite ejecutar scripts (shell, PHP, Ruby…), realizar peticiones HTTP y recuperar información en formato XML o JSON.

# Configuración del complemento

La configuración es muy sencilla: una vez descargado el complemento, solo tienes que activarlo y ya está.

![configuración](../images/configuration.png)

La única opción es la carpeta donde Jeedom guarda los scripts por defecto; se recomienda no modificarla.

# Configuración de los dispositivos

Se puede acceder a la configuración de los dispositivos Script desde el menú «Plugin/Programación».

Así es como se ve la página del complemento Script (aquí ya con un dispositivo):

![lista de equipos](../images/liste_equipement.png)

Aquí encontrarás la lista de tus scripts. Al hacer clic en un dispositivo, aparecerá lo siguiente:

![equipos](../images/equipement.png)

Aquí encontrarás toda la configuración de tu equipo:

- **Nombre del dispositivo de script**: nombre de tu dispositivo de script
- **Categoría**: las categorías del equipo (puede pertenecer a varias categorías)
- **Activar**: permite poner en funcionamiento tu equipo
- **Visible**: lo muestra en el panel de control
- **Objeto principal**: indica el objeto principal al que pertenece el equipo
- **Actualización automática**: permite configurar una tarea Cron de actualización automática para todos los pedidos de tipo «info».
- **Tiempo de espera antes de actualizar la información tras una acción**: Introduce un número de segundos

![controles](../images/commandes.png)
Aquí encontrarás la lista de comandos:

- **Nombre**: Este campo contiene el nombre que desea asignar a su pedido o información.
- **Icono**: Este campo te permite asociar un icono a tu nombre (en este caso, Jeedom sustituye el nombre por el icono en el panel de control).
- **Tipo de script**:
  - El tipo **script**: se utiliza principalmente para ejecutar scripts internos de Jeedom. El ejemplo que servirá de referencia para el tipo script será la configuración del script de monitorización de la temperatura de la Raspberry Pi.
  - El tipo **http**: permite enviar una solicitud a un dispositivo externo sin necesidad de esperar necesariamente una respuesta a dicho comando. El ejemplo que servirá para ilustrar el tipo http será la configuración de una solicitud a un Vera para encender una luz.
  - El tipo **XML**: permite recuperar información codificada en XML desde un dispositivo remoto. El ejemplo que servirá de base para el tipo XML será la configuración del script para consultar un Eco-Device.
  - El tipo **JSON**: permite recuperar información codificada en JSON desde un dispositivo remoto. El ejemplo que servirá de referencia para el tipo JSON será la configuración del script para consultar Sickbeard (o XBMC).
- **el tipo** y el **subtipo**
- El campo **solicitud**
  - Este campo debe contener la consulta en sí misma o la ruta del script si el campo «tipo de script» es «script». El botón «Examinar» permite seleccionar el archivo que se encuentra en la carpeta interna de Jeedom.

        > Se puede acceder a esta carpeta mediante SSH en ``/var/www/html/plugins/script/data/``. A título informativo, el comando SSH para que ``www-data`` el propietario de un archivo es: ``sudo chown www-data:www-data NOMDUSCRIPT.EXTENSION``. Hay que tener en cuenta que, para ejecutar un script, este debe pertenecer a ``www-data``.

  - El botón **Editar**: permite editar, mediante un editor de código interno, cualquiera de los archivos contenidos en el directorio, lo que permite acceder al código del archivo.
  - El botón **Nuevo**: permite crear un archivo de comandos.

        > No olvides introducir el nombre del archivo y su extensión completa, ya que, de lo contrario, tu magnífico script podría no funcionar. Sin la extensión, Jeedom no podrá reconocer el lenguaje asociado a tu archivo. Es posible sortear este comportamiento especificando el intérprete en la línea shebang o colocando el intérprete en primera posición de la línea de comandos; este punto se detalla más adelante.

  - El botón **Eliminar**: permite eliminar un archivo de comando.

- El campo **Opciones**: campo con opciones variables en función del tipo de script seleccionado.
- **unidad**: unidad de medida (puede estar vacía).
- **mín./máx.**: límites del dato (pueden estar vacíos).
- **registrar**: permite registrar los datos.
- **Mostrar**: permite mostrar los datos en el panel de control.

> **Importante**
>
> Hay que evitar, en la medida de lo posible, los caracteres especiales en la ruta del script o en sus parámetros. Los caracteres permitidos son: números y letras (mayúsculas o minúsculas).

> **Importante**
>
> En el campo de consulta (para http, json, xml), puedes introducir json; solo tienes que anteponerle `json::`, ejemplo `json::{"clef":"valeur"}`

# La opción HTTP

![ejemplo](../images/exemple.png)

Permite acceder a una URL u obtener la respuesta de una URL.

- una casilla de selección «No verificar SSL»: si se marca, permite que Jeedom no envíe los campos «Usuario» y «Contraseña» en la solicitud. Jeedom no intentará autenticarse en el sitio web o equipo remoto.
- una casilla de selección «Permitir respuesta vacía»: si se marca, permite que Jeedom no espere una respuesta o que ignore cualquier respuesta a la trama enviada. Por lo general, se marca si Jeedom nos devuelve un «Error de Curl: respuesta vacía del servidor».
- una casilla de selección «No notificar nunca los errores»: permite no enviar ninguna alerta en caso de error.
- un campo «timeout»: si no se rellena, el tiempo de espera de la solicitud es, por defecto, de 2 segundos; en caso contrario, es el valor introducido.
- un campo «Pruebas máximas»: 4 pruebas como máximo por defecto.
- un campo «Usuario»: para introducir un nombre de usuario.
- un campo «Contraseña»: para introducir una contraseña.

# La opción HTML

![script HTML](../images/script_html.png)

Permite recorrer una página web (archivo HTML) para obtener un valor de la misma. La sintaxis es la misma que la de jQuery.

El campo de opciones incluye un campo denominado «URL del archivo HTML»: este campo contiene, por tanto, el enlace al servidor que aloja el archivo HTML en cuestión.

# La opción XML

![script XML](../images/script_xml.png)

Permite recuperar un archivo XML y buscar un valor concreto en él.

El campo de opciones incluye un campo denominado «URL del archivo XML»: este campo contiene, por tanto, el enlace al servidor que aloja el archivo XML en cuestión.

> **Importante**
>
> Solo es posible recuperar valores; los atributos no se pueden recuperar.

# La opción JSON

![script JSON](../images/script_json.png)

Permite recuperar datos JSON y buscar un valor concreto en ellos.

El campo de opciones incluye un campo denominado «URL del archivo JSON»: este campo contiene, por tanto, el enlace al servidor que aloja el archivo JSON en cuestión.

# Ejemplos

## HTTP: Control de un Vera

El ejemplo se basa en un dispositivo Vera y consiste en controlar una bombilla regulable. No voy a extenderme sobre cómo controlar un dispositivo Vera mediante una solicitud HTTP, ya que el foro de TLD está repleto de respuestas al respecto. Además, el ejemplo se ajusta a mi tipo de equipo y deberá adaptarse al tuyo.

> **Consejo**
>
> Un consejo para quienes tienen dificultades a la hora de escribir solicitudes HTTP: comprueba primero la sintaxis en tu navegador y solo después pasa a la configuración en Jeedom. Cuando un script de acción no funciona, cambiar a un script de información u otro tipo permite ver el error devuelto.

Vamos allá:

- Creamos un dispositivo: por ejemplo, LUM COCINA (creo que todos tenemos una cocina a mano)
- Se asocia a un objeto principal: por ejemplo, VERA; a mí me permite centralizar todos los controles relacionados con VERA en un único objeto principal.
- Elige tu categoría.
- Activa tu equipo, no marques la casilla «visible»; ya veremos más adelante cómo asociarlo a un dispositivo virtual (más atractivo, con mayor aceptación por parte de la pareja).
- Para la actualización automática, no introduzcas nada, ¡se trata de un comando por impulsos vinculado a la pulsación de un botón o a un escenario!
- Añadir un comando de script
- No olvides hacer una copia de seguridad

Explicaciones:

- Nombre: 100 %, ya que vamos a encender una luz a plena potencia
- Tipo de script: http
- Tipo: Acción (es un comando)
- Subtipo: por defecto
- Consulta:

```url
http://<IP_VERA>:3480/data_request?id=lu_action&output_format=json&DeviceNum=12&serviceId=urn:upnp-org:serviceId:Dimming1&action=SetLoadLevelTarget&newLoadlevelTarget=100
```

> **Consejo**
>
> El «100» al final de la consulta corresponde al porcentaje de potencia que se va a asignar, por lo que poner «0» al final de la consulta equivale a apagar la bombilla.

¡El botón «prueba» te permite probar tu pedido!

Así pues, puedes crear varios controles en el mismo dispositivo, por ejemplo, configurando uno al 60 % para una luz tenue, creando un tercero al 30 % para los desplazamientos nocturnos y combinándolos en un escenario, etc.

También es posible crear un control de tipo deslizador añadiendo la etiqueta `#slider#` en la consulta:

```url
http://<IP_VERA>:3480/data_request?id=lu_action&output_format=json&DeviceNum=12&serviceId=urn:upnp-org:serviceId:Dimming1&action=SetLoadLevelTarget&newLoadlevelTarget=#slider#
```

> **Consejo**
>
> Si tu comando es de tipo mensaje, puedes utilizar las etiquetas `#message#` y `#title#`, lo mismo ocurre con un comando de tipo «color» con la etiqueta `#color#`, o de tipo deslizante con `#slider#` o lista con `#select#`

## HTTP: Enviar una notificación a XBMC

Objetivo: Enviar una notificación a XBMC cuando se abra la puerta de entrada.

- Nombre: PUSH XBMC
- Tipo de script: http
- Tipo: Acción (es un comando)
- Subtipo: fallo
- Consulta:

```url
http://IP_DE_XBMC:8080/jsonrpc?request={ %22jsonrpc%22:%222.0%22,%22method%22:%22GUI.ShowNotification%22,%22params%22:{ %22title%22:%22Mouvement%20Détecté%22,%22message%22:%22Porte%20Entrée%22},%22id%22:1}
```

¡Prueba esto en un escenario, por ejemplo!

API de XBMC [aquí](http://wiki.xbmc.org/index.php?title=JSON-RPC_API/v6) (solo son obligatorios los campos marcados como «required»)

Objetivo: Enviar una notificación a XBMC cuando la temperatura descienda por debajo de un umbral determinado

Fíjate en el ejemplo anterior:

- sustituir `Mouvement%20Détecté` por `Risque%20de%20gel`
- sustituir `Porte%20Entrée` por `Température%20extérieur%20:%20#[EXTERIEUR][EXTERIEUR][TEMPERATURE]#`

Pruébalo en un escenario `#[EXTERIEUR][EXTERIEUR][TEMPERATURE]# < 5` por ejemplo

Acción: ¡Ejecuta el script a través de un dispositivo virtual vinculado a tu script!

## GUION

Es lo más divertido, pero no lo más fácil de explicar.

**Requisitos previos: saber desarrollar un script**

>**IMPORTANTE**
>
> - Si el script que aparece en primera posición en la línea de comandos contiene una línea shebang, el complemento script iniciará un shell que lo ejecutará siguiendo la directiva de la primera línea (shebang).
> - Si el primer elemento de la línea de comandos es un ejecutable reconocido por el sistema, por ejemplo `/usr/bin/python3`, el complemento de script iniciará un shell que ejecutará esta línea de comando.
> - Si el script que aparece en primera posición en la línea de comandos no contiene una línea shebang Y el primer elemento de la línea de comandos no es un ejecutable reconocido por el sistema, la extensión de tu script debe coincidir obligatoriamente con su tipo. De hecho, el complemento de script se basa entonces en la extensión del script para determinar el ejecutable que debe ejecutarse.

En este último caso, si el nombre de tu archivo no termina en .php, .py, .pl o .rb, el complemento de script iniciará un shell que lo ejecutará como en la línea de comandos.

Ejemplos de líneas shebang:

```
#!/bin/csh -f
#!/bin/ksh
#!/usr/bin/env python3
#!/usr/bin/env php
#!/usr/bin/env node
```

El script de monitorización de la temperatura de la Raspberry servirá de ejemplo para el uso de este tipo de script: Script

Una vez descargado el script, el botón «Examinar» te permite seleccionar el archivo temp\_rasp.php.

Si tienes curiosidad, puedes ver el contenido del archivo pulsando el botón «Editar»; deberías obtener el siguiente código:

¡Este es un script PHP que se puede reutilizar perfectamente fuera de Jeedom!

```php
<?php
$temp = shell_exec("cat /sys/class/thermal/thermal_zone0/temp");
$temp = $temp / 1000;
$temp = round($temp,1);
echo $temp;
?>
 ```

Nota: en la práctica, es la función «echo» de PHP la que asignará el valor a Jeedom

### Los parámetros

Recuperar la información de Jeedom para utilizarla en un script. La recuperación depende del tipo de script que se utilice:

- En la línea: `/var/www/html/plugins/script/data/my_script.php my_value`, el argumento `my_value` es una cadena de caracteres (fija) obtenida del script PHP en la matriz de argumentos `$argv` ver <https://www.php.net/manual/fr/reserved.variables.argv.php> para más información.
- Ya hemos visto anteriormente que es posible recuperar valores dinámicos desde Jeedom.
- En la línea: `/var/www/html/plugins/script/data/radio.py VOL #slider#`, el argumento `#slider#` se recupera de esta manera `$argv[2]`. Cuando Jeedom ejecute el script, sustituirá automáticamente `#slider#` mediante el valor (numérico) del control deslizante. Consulta Google para obtener más detalles sobre cómo recuperar parámetros en Python.

- Más potente: en principio, todas las variables a las que puede acceder Jeedom pueden ser utilizadas por el complemento de script:
  - ¿Quieres recuperar el valor de la temperatura de la cocina para guardarlo en un historial fuera de Jeedom?
  - Siguiente `#[MAISON][CUISINE][Température]#` como parámetro del script y Jeedom lo sustituirá por el valor leído en el momento del envío.

Recomendación para probar los parámetros en el script PHP:

```php
if (isset($argv)) {
    foreach ($argv as $arg) {
        $argList = explode('=', $arg);
        if (isset($argList[0]) && isset($argList[1])) {
            $_GET[$argList[0]] = $argList[1];
        }
    }
}
```

## XML sencillo

Este es el formato típico del XML:

```xml
<root>
    <led0>1</led0>
    <leds>
        <led1>toto</led1>
    </leds>
</root>
```

Si quieres obtener el valor de led0 en la consulta, escribe led0. Si quieres obtener el valor de led1, que es un elemento de leds, escribe leds &gt; led1.

Ten en cuenta que no es necesario especificar el elemento raíz &lt;root&gt; en el campo de consulta.

## XML complejo

```xml
<root>
    <led0>1</led0>
    <leds>
        <led1>toto</led1>
    </leds>
    <leds>
        <led1>tata</led1>
    </leds>
</root>
 ```

La sintaxis es:

`leds > 1 > led1` ¡que devuelve «tata» como respuesta, siendo 1 el número de índice de la matriz!

## XML más complejo

```xml
<AKT_Data ID="SMS-Liste" ZeitSt="01.05.2017 18:55">
    <MesPar DH="HBCHa" StrNr="2167" Typ="02" Var="02">
        <Name>Tresa - Ponte Tresa, Rocchetta</Name>
        <Datum>01.05.2017</Datum>
        <Zeit>18:50</Zeit>
        <Wert>268.56</Wert>
        <Wert dt="-24h">268.51</Wert>
        <Wert Typ="delta24">0.051</Wert>
        <Wert Typ="m24">268.52</Wert>
        <Wert Typ="max24">268.56</Wert>
        <Wert Typ="min24">268.50</Wert>
    </MesPar>
    <MesPar DH="HBCHa" StrNr="2265" Typ="03" Var="02">
        <Name>Inn - Tarasp</Name>
        <Datum>01.05.2017</Datum>
        <Zeit>18:50</Zeit>
        <Wert>4.85</Wert>
        <Wert dt="-24h">7.98</Wert>
        <Wert Typ="delta24">-3.130</Wert>
        <Wert Typ="m24">6.15</Wert>
        <Wert Typ="max24">7.98</Wert>
        <Wert Typ="min24">4.85</Wert>
    </MesPar>
    <MesPar DH="HBCHa" StrNr="2270" Typ="02" Var="32">
        <Name>Doubs - Combe des Sarrasins</Name>
        <Datum>01.05.2017</Datum>
        <Zeit>18:00</Zeit>
        <Wert>500.65</Wert>
        <Wert dt="-24h">500.65</Wert>
        <Wert Typ="delta24">0.000</Wert>
        <Wert Typ="m24">500.65</Wert>
        <Wert Typ="max24">500.65</Wert>
        <Wert Typ="min24">500.64</Wert>
    </MesPar>
</AKT_Data>
```

Para recuperar la información del campo «Wert» del primer bloque:

`MesPar>0>Wert>0` que, por lo tanto, devuelve «268,56»

Para devolver el siguiente elemento de la «estructura» Wert, basta con indicar el número de orden en la estructura. Lo que da como resultado, para el elemento `<Wert Typ="delta24">0.051</Wert>` el siguiente código:

`MesPar>1>Wert>2`

Para pasar al siguiente bloque «MesPar», hay que cambiar el índice en consecuencia: el 1 por 2, por ejemplo.

ATENCIÓN: Si en el archivo XML cambia el orden, la consulta deja de funcionar. Será necesario adaptar la consulta en función del orden devuelto.

## JSON

Al igual que con el formato XML, es posible leer información procedente de una respuesta JSON.

Para explicarlo, me basaré en la información JSON de la aplicación Sickbeard (¡buuu… no está bien!), pero aquí lo que importa es solo la técnica, ¡no la herramienta!

Se puede acceder a este archivo a través de la siguiente URL:

`http://<IP_DELAMACHINEQUIEBERGESICKBEARD>:8083/api/XXXX/?cmd=history&limit=3`

NOTA: XXXX es el número de clave API específico de cada SICKBEARD.

En primer lugar, antes de empezar a configurar el plugin de script JSON, hay que identificar correctamente la información que se va a recuperar, ya que aquí vamos a incorporar el concepto de matriz en los resultados.

Comprueba que la información se muestra correctamente en tu navegador (probado en Chrome).

Ejemplo de respuesta:

```json
{
    "data": [
        {
            "date": "2014-09-10 01:37",
            "episode": 4,
            "provider": "RNT",
            "quality": "SD TV",
            "resource": "XXX",
            "resource_path": "XXXX",
            "season": 2,
            "show_name": "Totovaalaplage S2E4",
            "status": "Downloaded",
            "tvdbid": XXXXX
        },
        {
            "date": "2014-09-10 01:36",
            "episode": 3,
            "provider": "RNT",
            "quality": "SD TV",
            "resource": "XXXX",
            "resource_path": "XXX",
            "season": 2,
            "show_name": "Totovaalaplage S2E3",
            "status": "Downloaded",
            "tvdbid": XXXXX
        },
        {
            "date": "2014-09-10 01:21",
            "episode": 1,
            "provider": "Cpasbien",
            "quality": "SD TV",
            "resource": "XXXX",
            "resource_path": "XXXX",
            "season": 1,
ICI -->     "show_name": "Totovaplusauski mais Totovaalaplage S1E1",
            "status": "Snatched",
            "tvdbid": XXXX
        }
    ],
    "message": "",
    "result": "success"
}
```

En el caso de que quisiéramos devolver el «show\_name» del tercer elemento en PHP (como se indica AQUÍ), habría que hacer lo siguiente: data > 2 > show\_name, ya que el índice del array de retorno empieza por cero.

En este ejemplo, al pulsar el botón «Probar» obtendremos como resultado «Totovaplusauski pero Totovaalaplage S1E1».

Notas:

Toma nota de la sintaxis del comando «Consulta»: es del tipo elemento0 > índice de la matriz > elemento1

Inconvenientes:

- Este método solo permite recuperar un elemento cada vez.
- Si se desea mostrar todos los valores de «show\_name», lamentablemente no es posible; habrá que duplicar el script tantas veces como sea necesario.

## HTML

Aquí vamos a intentar descargar la última versión de VDM.

En primer lugar, hay que configurar la URL:

``http://www.viedemerde.fr``

A continuación, hay que encontrar la «ruta» del último VDM. Para ello, hay que ir a la página web, hacer clic con el botón derecho del ratón sobre el elemento deseado e inspeccionar el elemento; se obtiene:

![Ejemplo HTML 1](../images/exemple_HTML_1.png)

Esta es la parte más compleja y la que requiere un poco de análisis. Aquí mi texto está dentro de una etiqueta «a», que a su vez se encuentra dentro de un elemento de tipo «p», que es un «div» de clase «post article». Por lo tanto, tengo que seleccionar el primer elemento `div` con las clases «post» y «article», luego el primer elemento `p` y recuperar todo lo que haya dentro de las etiquetas «a» que contenga. Así que tengo: «div.post.article:first p:first a».

Así pues, obtenemos:

![Ejemplo HTML VDM](../images/exemple_HTML_VDM.png)

Para una actualización en tiempo real, se puede configurar una tarea Cron de actualización.

> **Consejo**
>
> Al configurar una tarea Cron de actualización, Jeedom marcará automáticamente la casilla «Evento»; esto es totalmente normal.

Bueno, pues ya te puedes imaginar un escenario en el que te envíe por SMS el último vídeo de «VDM».
