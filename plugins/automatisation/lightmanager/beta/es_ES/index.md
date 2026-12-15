# Light Manager (Gestión de la iluminación)

## Descripción

Este complemento permite encender o apagar la luz en función de la presencia de una persona y de la luminosidad exterior. Es capaz de gestionar el tiempo de retardo tras la ausencia de movimiento. También gestiona la función de desconexión para no apagar la luz demasiado pronto si la has encendido manualmente y no hay movimiento.

## Configuración

El complemento no requiere ninguna configuración específica.

## Equipamiento

### General

Aquí es donde se define el nombre del dispositivo, si está activo o no, la visibilidad...

### Iluminación

Aquí hay que dar la orden para encender la luz, para apagarla y para conocer su estado. Este complemento solo funciona con luces que tengan una señal de estado binaria (encendida o apagada).

### Movimiento

Aquí es donde configuras tus detectores de movimiento; puedes tener tantos como quieras.

### Iluminación

Configura el sensor de luminosidad y el umbral para encender la luz. Es posible instalar varios. En ese caso, si alguno de los sensores desciende por debajo del valor umbral, la luz se encenderá al detectar movimiento.

>**NOTA**
>
>También puedes indicar al complemento que recupere el valor mínimo de luminosidad de los últimos X minutos; ten en cuenta que, en ese caso, es imprescindible que el control de luminosidad se haya registrado históricamente.

### Temporizador

Aquí puedes:

- Establecer el tiempo de apagado cuando ya no se detecte movimiento,
- Activar o no la desconexión si la luz no se encuentra en el estado esperado (alguien la ha encendido),
- El tiempo que transcurre hasta que el complemento vuelve a hacerse cargo del control de la iluminación.

En cuanto a los dos últimos parámetros, el caso es bastante sencillo: alguien enciende la luz, pasa por delante del sensor y se marcha; al cabo de XX segundos, el sensor envía la información de que no hay nadie; y, transcurrido 1 minuto (en este ejemplo), el complemento debería apagar la luz. Con la desactivación, el complemento no hará nada y esperará 5 minutos antes de volver al modo automático y apagar la luz.</p>
