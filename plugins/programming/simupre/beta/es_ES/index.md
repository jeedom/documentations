# Complemento de simulación de presencia

Este complemento permite simular fácilmente y de forma creíble que hay alguien en casa cuando no estás (hora y duración aleatorias de los eventos).

Puedes encontrar [aquí](https://blog.jeedom.com/4266-simulation-de-presence/) un artículo que muestra un ejemplo de configuración del complemento

# Configuración de los complementos

Aquí no hay nada especial, solo hay que instalar y activar el complemento

# Configuración de las simulaciones

En la primera pestaña encontrarás toda la configuración de tu equipo:

- Nombre del dispositivo: nombre de tu dispositivo de simulación,
- Objeto principal: indica el objeto principal al que pertenece el equipo,
- Activar: permite poner en marcha tu equipo,
- Visible: hace que tu equipo aparezca en el panel de control.

A continuación, hay otros dos parámetros que debes configurar:

- Latitud y longitud de tu casa, lo que permite al complemento calcular localmente las horas de salida y puesta del sol

En la segunda pestaña encontrarás la configuración de las simulaciones:

- tienen un nombre (para encontrarlas más fácilmente)
- una condición de inicio; si la condición es falsa, la simulación no se llevará a cabo (si no se introduce nada, la configuración se iniciará en cualquier caso). Esta condición se evalúa en el momento del inicio de la simulación (y no en el momento de la programación).
- Acciones de entrada: se realizan al iniciar la simulación
- Acciones de salida (opcionales): se realizan al finalizar la simulación
- horas de inicio y duraciones:
  - La hora de inicio se puede fijar dentro de un intervalo (por ejemplo, entre las 18:30 y las 19:30; el complemento elegirá cada día una hora aleatoria dentro de ese intervalo).
  - la hora de inicio puede estar relacionada con la salida del sol (por ejemplo, de -20, para 20 minutos antes, a 30, para 30 minutos después, o de 6:00 y 30 min para que algo comience entre las 6:00 y 30 minutos después de la salida del sol)
  - la hora de inicio puede estar relacionada con la puesta de sol (por ejemplo, desde -10, que significa 10 minutos antes, hasta 15, que significa 15 minutos después)
- una duración o una hora de finalización
  - si se trata de una duración, basta con introducir 20 como mínimo y 40 como máximo para obtener una duración aleatoria entre 20 y 40 minutos
  - Para una hora de finalización fija entre las 19:05 y las 19:35, hay que introducir 19:05 como mínimo y 19:35 como máximo.
- Repetición: permite repetir X veces la acción de inicio/fin durante el periodo (atención: el periodo debe ser superior a 2 minutos; por ejemplo, no se pueden realizar 5 repeticiones en una simulación de 5 minutos de duración). Es importante tener en cuenta que se recomienda no establecer más de 5 repeticiones, ya que, de lo contrario, es posible que el sistema no las ejecute.

>**NOTA**
>
> El formato para las horas es hh:mm, por lo que para las 12:30 hay que poner 12:30

>**NOTA**
>
> Es necesario rellenar todos los campos; de lo contrario, el complemento no podrá calcular tu simulación y dará resultados erróneos.

>**IMPORTANTE**
>
> El complemento te muestra las horas previstas de la simulación para el próximo periodo (si tienes varios, solo verás el siguiente).

>**IMPORTANTE**
>
> El complemento funciona en ciclos de 24 horas, de las 00:00 a las 23:59; no se puede programar nada dentro del ciclo actual. En resumen, cualquier programación comenzará al día siguiente.
