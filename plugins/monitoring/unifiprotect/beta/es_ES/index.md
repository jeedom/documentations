# Complemento UniFi Protect

Jeedom se conecta directamente a la consola UniFi Protect a través de su [API de integración oficial](https://developer.ui.com/protect). El complemento detecta el NVR, las cámaras y los timbres. Recibe los eventos de las cámaras a través de WebSocket y actualiza el estado de los dispositivos mediante HTTPS.

## Actualización desde la versión anterior

El usuario y la contraseña registrados en el complemento se eliminan al actualizar. Prepara una clave API y comprueba los escenarios que utilizan los comandos eliminados antes de iniciar la búsqueda de dispositivos. Los dispositivos existentes solo se migran mediante esta búsqueda iniciada manualmente: la sincronización automática diaria crea los nuevos dispositivos, pero no modifica los de la versión anterior.

Durante el proceso de detección, Jeedom reutiliza los dispositivos existentes y conserva los identificadores de los comandos compatibles. Los siguientes comandos ya no están disponibles en la API oficial verificada con Protect 7.4.119 y se han eliminado de los perfiles.

- **Cámaras**: estado de grabación, reproducción y cambio del modo de grabación, registro del último evento y última comunicación con Protect.
- **Timbres** — última comunicación con Protect.
- **NVR**: tiempo de funcionamiento, última comunicación, estado de SSH, código de error y métricas del procesador, la memoria y el almacenamiento.

La configuración de notificaciones por usuario ya no está disponible.

## Configuración

1. En la consola UniFi, abre **Protect → Integraciones** o **Configuración → Control Plane → Integraciones**, según la versión. Crea una clave API con acceso a Protect y cópiala.
2. En la configuración del complemento, introduce la dirección IP local o el nombre de host de la consola, el puerto HTTPS (443 por defecto) y la clave API.
3. Guarda los cambios, haz clic en **Buscar dispositivos UniFi Protect** y, a continuación, reinicia el demonio del complemento. El demonio tendrá en cuenta cualquier cambio posterior en la dirección o la clave API sin necesidad de reiniciarlo.
4. Si es necesario, ajusta la **frecuencia de actualización** de los estados (3 segundos por defecto). El flujo de eventos es independiente de este intervalo.

## Información disponible

- **NVR** — Accesibilidad de la API y versión de Protect.
- **Cámaras y timbres** — estado de conexión. El modelo y la dirección MAC se muestran cuando la consola los facilita.
- **Complemento de cámara**: si se instala este complemento, las cámaras se crean automáticamente y se puede acceder a las instantáneas en formato JPEG desde Jeedom.

## Eventos en directo

El demonio recibe los nuevos eventos, su fecha, el último movimiento y el último pitido. En caso de detección inteligente de zona, el comando **Evento** recoge el primer tipo detectado, por ejemplo `person` o `vehicle`. El control del timbre aparece de forma predeterminada en los modelos de timbre compatibles.

La conexión WebSocket es local. Tras una interrupción, el demonio se vuelve a conectar automáticamente. Los eventos que se hayan producido durante la interrupción no se recuperan. Una actualización manual solo actualiza los estados.
