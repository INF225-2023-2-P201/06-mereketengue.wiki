A continuación se presentan los ítems del Hito 2:

[Correcciones hito 1](Correcciones-hito-1)

[Link Task Board](https://trello.com/b/8XtcCwQL/task-board)

[Requisitos y riesgos](Requisitos-y-riesgos)

## Resultado sprint 1:

Se implemento un modulo de procesamiento de lenguaje natural en Python y se establecieron parámetros para que este entendiera una consulta o petición realizada por un usuario para una red, en este se definieron distintas parámetros para que se lograra entender la intención, actualmente identifica el acceso o bloqueo a la red, toma en cuenta el caso de una negación, es decir, cuando se recibe se realiza lo contrario a la acción, por ejemplo, la frase es "El nodo A no tiene acceso a internet", el programa identifica la palabra "acceso" y la palabra "no", ya que se tiene esta negación realizaría un bloqueo a la red del nodo, imprimiendo en pantalla un formato que próximamente será recibido por un router Cisco. Se modifico este sprint debido a su complejidad en donde no se va a realizar un entrenamiento de aprendizaje automático, por lo que se dejara para otro sprint futuro.

![imagen](https://github.com/INF225-2023-2-P201/06-mereketengue/assets/83144896/b69fb70e-c018-4bd4-96cc-477ddfb7ec8f)

La imagen se ve como se toma el token, que en este caso seria la frase a analizar, y la separa en variables según el tipo de palabra que haya encontrado.

## Sprint 2:

En el sprint 2 decidimos terminar la HU1, en esta vamos a terminar cualquier detalle que haya quedado con el código del sprint anterior.

También vamos a realizar parte de la HU5, específicamente la tarea 2, implementar un sistema de red, Debemos establecer que simulador utilizar y como será la organización de esta red, cuantos routers, switches y el firewall. La tarea 1 se dejara para un próximo sprint en donde se realizara la conexión.

 * Revisión de código
> Patricio Miranda 
> **Peso: 20**
 * Investigación simulador
> Ariel Pulgar, Sofía Rojas  
> **Peso: 15**
 * Implementación red
> Sofía Parada, Benjamín Riveros, Benjamín Gutiérrez 
> **Peso: 40**


