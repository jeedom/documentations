# Registro de cambios de Enphase Envoy

- Corrección de los datos de consumo de hoy y de los últimos siete días cuando el pasarela devuelve totales acumulados incoherentes, especialmente con el firmware D8.3.
- Corrección del consumo neto en siete días y del cálculo de las importaciones y exportaciones entre dos lecturas.
- Restablecimiento de la sesión local antes de renovar el token de Enphase y eliminación de los datos de autenticación de los registros de depuración.
- Actualización de la configuración y la documentación para las pasarelas V7 y posteriores.
- Compatibilidad con imágenes personalizadas de los dispositivos (Jeedom 4.5)
- Gestión de la cookie de sesión para las pasarelas que la solicitan.

# 25/08/2024

- Actualización de la documentación
- Mejora en la renovación del token

# 08/01/2024

- Preparación para Jeedom 4.4

# 12/07/2023

- Mejor gestión de errores con el firmware v7
- Incorporación de un sistema automático de recuperación de tokens para el firmware en la versión 7

# 07/07/2023

- Se ha añadido compatibilidad con los firmwares V7

>**IMPORTANTE**
  > Hay que reiniciar la sincronización desde la página del complemento; de lo contrario, aparecerán errores y nada funcionará.

# 05/05/2020

- Cambio del tiempo de espera a 10 s

# 26/04/2020

- Versión inicial
