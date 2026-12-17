# Registro de cambios de Ubiquiti Unifi Protect

# Registro de cambios de la cámara

>**IMPORTANTE**
>
>Recuerda que, si no hay información sobre la actualización, es porque esta se refiere únicamente a la actualización de la documentación, la traducción o el texto.

# 17/12/2026

- La conexión a UniFi Protect utiliza ahora una clave API. Introdúcela antes de volver a iniciar la búsqueda de dispositivos.
- Los movimientos, las alarmas y las detecciones se reciben en tiempo real. Tras un corte, la conexión se restablece automáticamente sin pérdida de datos.
- Se ha eliminado la opción «Desactivar eventos en directo»: los eventos se transmiten a través del canal oficial de Protect y siguen activos.
- Una detección inteligente de zona indica el tipo detectado (`person`, `vehicle`…) incluso cuando Protect solo lo transmite una vez que el evento ha comenzado.
- Se conservan los modelos, las ilustraciones disponibles y los identificadores de los mandos compatibles.
- Los dispositivos existentes solo se migran cuando tú mismo inicias la búsqueda de dispositivos, nunca mediante la sincronización automática diaria. Comprueba tus escenarios antes de iniciarla. Los comandos de modo y estado de grabación, puntuación, última comunicación y telemetría NVR ya no están disponibles.

# 16/12/2026

- Solución al problema de la pérdida de conexión con Unifi Protect cada ~4 h: la sesión se renueva de nuevo cada vez que caduca, y no solo la primera vez ([#16](https://github.com/jeedom/plugin-unifiprotect/issues/16))
- Si se produce un error al recuperar la información, el código HTTP se muestra en el registro y se abre una nueva sesión en la siguiente actualización.

# 24/08/2026

- Incorporación de nuevas cámaras

# 29/07/2026

- Se ha añadido la posibilidad de modificar el **modo de grabación** en las cámaras G4 y G5. Si tu instalación lo admite, puedes elegir entre los siguientes valores: *Siempre*, *Nunca*, *Programación*, *Detecciones*, *Adaptativo*; consulta la documentación de Ubiquiti para obtener más detalles. Si tienes otros modelos de cámaras compatibles, envíanos tus comentarios.
- Se ha corregido un error que se producía al guardar un dispositivo
- Revisión de la página de configuración del complemento

# 29/06/2026

- Se ha añadido compatibilidad con UCG Max
- Se ha añadido compatibilidad con la G5 Turret Ultra
- Corrección: la configuración mostraba el puerto por defecto «443», pero en realidad utilizaba el puerto «8443». Con Protect 7.1, se debe utilizar el puerto «443». Por lo tanto, comprueba la configuración del complemento y fuerza el uso del puerto «8443» si tu instalación lo requiere.
- Correcciones y optimizaciones menores
- Revisiones de traducciones automáticas

# 28/09/2024

- Compatibilidad con Unifi Protect 4.1 y 5.0

# 05/08/2024

- Se ha añadido compatibilidad con el timbre UVC G4 Doorbell Pro PoE y el UP Chime PoE

# 15/01/2024

- Preparación para Jeedom 4.4

# 05/06/2023

- Incorporación de UDM PRO SE
- Incorporación del UVC G5 Pro

# 26/04/2023

- Compatibilidad con Unifios 2.3.10
- Añadir el sitio web (para UDM PRO SE)

# 11/12/2021

- Compatibilidad con nuevas cámaras
