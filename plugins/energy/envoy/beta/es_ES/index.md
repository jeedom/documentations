# Enphase Envoy

El complemento lee los datos fotovoltaicos de la red local del Enphase Envoy o del IQ Gateway. La información disponible depende de los microinversores, las pinzas de medición y las baterías instaladas.

## Configuración

1. En la configuración del complemento, indica la dirección IP local de la pasarela. Reserva esta dirección en tu router para evitar que cambie.
2. Elige el modo de conexión correspondiente al **firmware del gateway**.
3. Guarda la configuración, abre el complemento y haz clic en **Sincronización**. Jeedom creará el dispositivo **Global** y los dispositivos individuales detectados.

### A partir de la versión 7, incluida la versión 8

La pasarela utiliza un token JWT para las comunicaciones locales mediante HTTPS. Hay dos modos disponibles.

- **Renovación automática** — Introduce el nombre de usuario de Enphase, la contraseña de la cuenta y el número de serie del gateway. Durante la primera configuración, deja el campo **Token JWT** en blanco. Jeedom se pone en contacto con los servidores de Enphase para obtener o renovar el token.
- **Ficha manual** — En el [portal de Enphase](https://entrez.enphaseenergy.com/), inicia sesión y genera un token para la pasarela correspondiente. Copia solo el token en **Token JWT**. Deja vacíos los tres campos de Enphase. Cuando caduque, sustituye el token y guarda la configuración.

Si la pasarela deniega el acceso (error 401), Jeedom intenta primero restablecer la sesión local con el token existente. Si se rechaza el token, la renovación automática requiere los tres campos de Enphase y una conexión a Internet. En caso de que se rechace la cuenta o se requiera una autenticación adicional, utiliza un token manual. Mantén el token, las cookies y las credenciales confidenciales.

### Antes de la versión 7

Introduce el nombre de usuario local de la pasarela (por defecto `envoy`) y su contraseña local (por defecto, los seis últimos caracteres del número de serie). Deja en blanco los campos reservados para las versiones V7 y posteriores.

## Equipamiento Global

Jeedom consulta la pasarela cada minuto. Las potencias instantáneas se expresan en vatios (W) y la energía en vatios-hora (Wh).

| Medidas | Mandos disponibles según la instalación |
| --- | --- |
| Producción solar | Potencia instantánea, energía del día, de los últimos siete días y desde la puesta en servicio |
| Consumo total de la vivienda | Potencia instantánea y energías en los mismos periodos |
| Consumo neto | Potencia y energías teniendo en cuenta los intercambios con la red. Un valor negativo corresponde a un excedente inyectado |
| Importación y exportación | Energía consumida e inyectada desde la medianoche |
| Microinversores | Número de microinversores activos |
| Baterías | Número, estado, potencia y nivel de carga en % |

### Consumo energético de hoy y de los últimos siete días

Algunos firmwares, en concreto el D8.3.5528 y el D8.3.6022, pueden mostrar el total acumulado desde la puesta en servicio en lugar de los consumos del día y de los últimos siete días. Esta anomalía puede producirse aunque las potencias sigan variando.

El complemento mantiene la coherencia de los valores. Cuando detecta una anomalía, da prioridad a la diferencia entre los índices de un mismo contador físico. En su defecto, utiliza los totales acumulados registrados por Jeedom. Las lecturas se toman a medianoche, según la zona horaria de Jeedom. Los últimos siete días incluyen el día actual y los seis días anteriores.

Por ejemplo, si la producción acumulada es de 15 622 358 Wh al mediodía y de 15 620 358 Wh a medianoche, la producción diaria es de 2 000 Wh.

- Conserve el historial de los comandos **Producción desde el inicio**, **Consumo total desde el inicio** y **Consumo neto desde el inicio** durante al menos siete días. El suavizado de los archivos puede reducir la precisión de los cálculos.
- Tras una primera instalación, un corte prolongado o un reinicio, puede faltar algún dato de referencia. En ese caso, Jeedom conserva el último valor conocido del comando en cuestión. Comprueba la fecha en que se recopiló. La siguiente recopilación diaria se realiza cerca de medianoche. Se tarda hasta siete días en disponer de todos los datos de referencia.
- Cuando se dispone de los índices separados de la red con su referencia, el complemento puede medir directamente las importaciones y exportaciones del día. De lo contrario, las calcula a partir de la potencia neta. Una interrupción en la recopilación de datos de más de cinco minutos queda excluida de este cálculo.

**Tras la actualización**, los mandos existentes conservan sus identificadores. Los escenarios, los mandos virtuales y los paneles de control siguen vinculados a los mismos mandos. Los valores erróneos anteriores ya registrados en Jeedom o en otro complemento no se modifican.

## Equipos individuales

La potencia y la potencia máxima de los microinversores se actualizan cada minuto. El inventario se consulta cada 30 minutos para conocer los estados de producción, comunicación y aprovisionamiento. En el caso de las baterías compatibles, también proporciona el nivel de carga y la temperatura máxima de las celdas en °C.

## Diagnóstico

- **Ninguna medida** — Comprueba la dirección IP, el acceso local desde Jeedom y el modo de conexión. Inicia una sincronización si los dispositivos aún no se han creado.
- **Solo se registra la producción** — Comprueba que las pinzas de consumo estén presentes y activadas en el gateway. Una instalación que no cuente con estas medidas no permite calcular el consumo de la vivienda.
- **Los datos de consumo parecen incoherentes** — Compara los totales acumulados y sus historiales en torno a la medianoche. Comprueba la zona horaria de Jeedom y la fecha de recogida de los comandos. Si envías un informe, indica el firmware, el modelo, el tipo de medición (consumo total o neto) y si hay baterías. Oculta los números de serie y la información de conexión en los extractos del registro.
