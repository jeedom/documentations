# Sistema Ajax

## Configuración

>**IMPORTANTE**
>

Para obtener información en tiempo real, es ABSOLUTAMENTE NECESARIO que se pueda acceder a tu Jeedom desde el exterior (URL de acceso externo utilizada) mediante HTTPS con un certificado válido

La configuración del complemento es muy sencilla y se realiza en dos pasos:

- configuración de la conexión entre tu Jeedom y tu sistema de alarma,
- Se ha añadido la opción de compartir por correo electrónico para notificar los eventos.

>**IMPORTANTE**
>
>Un aspecto importante: Ajax no envía una alerta general cuando se activa una alarma, sino que comunica el estado del detector que la ha activado (comando «eventos»).

## Compatibilidad

Puedes encontrar [aquí](https://compatibility.jeedom.com/index.php?v=d&p=home&plugin=ajaxSystem) la lista de módulos compatibles con el complemento.

### Configuración de la conexión

Para configurar la conexión entre tu Jeedom y tu alarma Ajax, debes ir a «Plugin» -> «Gestión de plugins» -> «Ajax System» y, a continuación, hacer clic en «Conectar». Allí, introduce tus datos de acceso de Ajax y haz clic en «Validar».

>**IMPORTANTE**
>
>Si tienes una cuenta profesional, no la utilices aquí bajo ningún concepto; debes utilizar obligatoriamente una cuenta de usuario normal.

>**NOTA**
>
> Jeedom no guarda en absoluto tus credenciales de Ajax: la contraseña nunca se transmite sin cifrar (solo se envía su huella SHA-256, tal y como exige Ajax) y las credenciales solo se utilizan para la primera solicitud a Ajax y para obtener los tokens de acceso (_access token_) y de actualización (_refresh token_). El token de actualización permite obtener un nuevo token de acceso que tiene una vigencia de solo unas horas.

>**NOTA**
>
> Una vez establecida la conexión, todas las solicitudes pasan por nuestra nube Jeedom, pero en ningún momento la nube almacena tu token de acceso, por lo que no es posible activar tu alarma utilizando únicamente la nube Jeedom. Para cualquier acción sobre la alarma, es imprescindible la combinación del token de acceso de tu Jeedom y una clave que solo conoce nuestra nube.

### Autenticación de dos factores (2FA)

Si tienes activada la autenticación de dos factores en tu cuenta de Ajax, rellena además el campo **Código 2FA** de la ventana de inicio de sesión con el código de 6 dígitos que muestra tu aplicación de autenticación (Google Authenticator, Authy…). Introdúcelo en último lugar: cambia cada 30 segundos.

El código solo se utiliza una vez, en el momento de la conexión. No se guarda: a partir de ahí, Jeedom funciona con el token de actualización proporcionado por Ajax. Solo tendrás que introducir un nuevo código si necesitas volver a conectar el complemento.

### Duración de la conexión

Ajax limita la duración de cada conexión desde el momento en que haces clic en «Conectar»:

- **sin autenticación de dos factores: 7 días**,
- **con autenticación de dos factores (código 2FA que hay que introducir al iniciar sesión): 1 año**.

Jeedom no guarda tu contraseña de Ajax y, por lo tanto, no puede volver a conectarse por sí solo. Cuando caduca, aparece un mensaje en el centro de mensajes de Jeedom: basta con volver a hacer clic en «Conectar» en la configuración del complemento. Por lo tanto, recomendamos activar la autenticación de dos factores en la cuenta de Ajax que utiliza Jeedom.

>**CONSEJO**
>
>También puedes crear en la aplicación Ajax un usuario específico para Jeedom (una cuenta de usuario sencilla, con derechos limitados a lo estrictamente necesario) y utilizarlo para conectar el complemento. De este modo, mantienes tu cuenta principal separada de Jeedom.

>**IMPORTANTE**
>
>Tras varios intentos fallidos de conexión, Ajax bloquea temporalmente la cuenta. En ese caso, espera unos minutos antes de volver a intentarlo.

### Configuración del envío de eventos

Desde la aplicación Ajax hay que:

- ve al hub y luego
- En «Configuración» (la ruedecita dentada de la esquina superior derecha), ve a «Usuario» y
- Añadir aquí el usuario: `ajax@jeedom.com`.

>**NOTA**
>
>La invitación sigue y seguirá siempre pendiente; es normal.

## Equipamiento

Una vez realizada la configuración en «Plugin» -> «Gestión de plugins» -> «Ajax System», solo tienes que sincronizar; Jeedom creará automáticamente todos los dispositivos Ajax vinculados a tu cuenta de Ajax.

La sincronización se ejecuta en segundo plano: la página se recarga al finalizar. La nube de Jeedom limita el número de solicitudes por minuto; en una instalación grande, la sincronización puede alcanzar este límite. En ese caso, espera 60 segundos antes de continuar, por lo que puede tardar unos minutos. Si sales de la página, la sincronización continúa y cualquier error que se produzca aparecerá en el centro de mensajes y en el registro. `ajaxSystem`.

### Detector de movimiento

Una pequeña particularidad del detector de movimiento es que no transmite la detección de movimiento de forma continua. De hecho, solo la transmite cuando la alarma está activa y mediante el comando «Evento».

### Detector de apertura

Con este sistema no hay de qué preocuparse: dispones de información en tiempo real sobre si las ventanas y puertas están abiertas o cerradas.
