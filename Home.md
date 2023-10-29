Bienvenido a la Wiki del grupo Mereketenge, en esta se documentaran el desarrollo del proyecto semestral, junto con las correcciones y avances de los hitos.

Integrantes: 

 -Ariel Pulgar

-Benjamín Gutiérrez

-Patricio Miranda

-Benjamin Riveros

-Sofía Rojas

-Sofia Parada

## Wikis:

[Correciones de hitos](Correciones-hitos)

[Diagrama de contexto](Diagrama-de-Contexto)

[Modelo de domino](Modelo-de-Dominio)

[Requisitos y riesgos](Requisitos-y-riesgos)

[Task Board](Task-Board)


## Sprints:

[Sprint 1](Sprint-1)

[Sprint 2](Sprint-2)

[Sprint 3](Sprint-3)




# HITO 1

**Objetivo**

Construir un sistema que permita administrar una red a través de
intenciones expresadas en castellano por los usuarios. Esta red consta
de 3 capas fundamentales:
-Capa Empresarial
-Capa de Intención 
-Capa de Red

**Actores relevantes**

Los actores relevantes que nosotros consideramos son Usuario Final que es la persona que va a utilizar esta red basada en intención y a la que esta dirigido este proyecto y el Administrador de Red que es aquel que va a manejar la infraestructura de la red y su mantenimiento.

**Historia de usuarios**

1. Como usuario, quiero que la red identifique la intención usando lenguaje natural
2. Como un gerente de seguridad, quiero tener la capacidad de aplicar políticas de seguridad específicas en la red para garantizar la integridad de los datos y proteger contra amenazas cibernéticas.
3. Como un administrador de red, quiero tener la capacidad de realizar análisis de tráfico y uso de recursos en la red para optimizar el rendimiento y asignar recursos de manera eficiente.
4. Como usuario, quiero tener sugerencias sobre las intenciones más comunes para poder facilitar la escritura.
5. Como usuario, quiero poder escribir múltiples intenciones y que el sistema me las interprete correctamente.
6. Como usuario, quiero tener una red que pueda ser modificada según mis intenciones

**Sprint Backlog 1**

HU: Como usuario, quiero que la red identifique la intención usando lenguaje natura
1. Implementar un módulo de procesamiento de lenguaje natural (NLP) que analice las consultas de los usuarios. Y los encargados de este sprint será Ariel Pulgar, Benjamín Gutiérrez, Sofía Parada
2.Definir un conjunto de intenciones previamente y entrenar al sistema para reconocerlas. Y el encargado de este sprint es Benjamín Riveros 
3. Configurar reglas de decisión o aprendizaje automático para identificar la intención en las consultas de los usuarios. Y los encargados de sprint Patricio Miranda, Sofía Rojas

HU: Como usuario, quiero que la red identifique la intención usando lenguaje natural
Limitaciones: Se requerirá un proceso de entrenamiento inicial para que el sistema reconozca intenciones específicas
Condición de Aceptación: Cuando un usuario ingrese una consulta, el sistema debe ser capaz de identificar y mostrar la intención reconocida junto a la respuesta

**Requisitos funcionales y extra-funcionales**

* Se debe crear una interfaz donde el usuario pueda escribir en castellano sus intenciones de red.
* Poder administrar los puertos, direcciones IP y direcciones MAC.
* Entregar sugerencias de las acciones más comunes.

**Riesgos**

* Frases ambiguas pueden ser interpretadas de una forma indeseada.
* En la HU de múltiples interpretaciones, se arriesga que no se entienda la frase y no funcione.
* La red puede no tener la seguridad deseada y fugas debido a malas implementaciones.

**Task Board**
* [Task Board](Task-Board)
* [link Task Board](https://trello.com/b/8XtcCwQL/task-board)


**Diagrama de Contexto**
* [Diagrama de Contexto](Diagrama-de-Contexto)

**Modelo de Dominio**
* [Modelo de Dominio](Modelo-de-Dominio)

**Anexo**
* [Link excel backlog](https://usmcl-my.sharepoint.com/:x:/g/personal/sofia_rojas_usm_cl/EU3T3f035UxDrovPq0y6UtcBabJkwZE0sSQX5IwO-ZELtQ?rtime=EfA8EA2z20g)

# HITO 2

A continuación se presentan los ítems del Hito 2:

[Correcciones hito 1](Correcciones-hitos)

[Link Task Board](https://trello.com/b/8XtcCwQL/task-board)

[Requisitos y riesgos](Requisitos-y-riesgos)

## Resultados Sprint 1

Se implemento un modulo de procesamiento de lenguaje natural en Python y se establecieron parámetros para que este entendiera una consulta o petición realizada por un usuario para una red, en este se definieron distintas parámetros para que se lograra entender la intención, actualmente identifica el acceso o bloqueo a la red, toma en cuenta el caso de una negación, es decir, cuando se recibe se realiza lo contrario a la acción, por ejemplo, la frase es "El nodo A no tiene acceso a internet", el programa identifica la palabra "acceso" y la palabra "no", ya que se tiene esta negación realizaría un bloqueo a la red del nodo, imprimiendo en pantalla un formato que próximamente será recibido por un router Cisco. Se modifico este sprint debido a su complejidad en donde no se va a realizar un entrenamiento de aprendizaje automático, por lo que se dejara para otro sprint futuro.

## Sprint 2

En el sprint 2 decidimos terminar la HU1, en esta vamos a terminar cualquier detalle que haya quedado con el código del sprint anterior.

También vamos a realizar parte de la HU5, específicamente la tarea 2, implementar un sistema de red, Debemos establecer que simulador utilizar y como será la organización de esta red, cuantos routers, switches y el firewall. La tarea 1 se dejara para un próximo sprint en donde se realizara la conexión.

 * Revisión de código: Patricio Miranda
 * Investigación simulador: Ariel Pulgar, Sofía Rojas
 * Implementación red: Sofía Parada, Benjamín Riveros, Benjamín Gutiérrez


# HITO 3
## Resultados Sprint 2

En el Sprint 2, Se obtuvo un diagrama de la red que se divide en tres partes: "red", "outside", "inside" y "dmz". En el diagrama se incluyen los hosts de las redes locales, lo que proporciona una representación visual de la estructura de la red. Se llevó a cabo la implementación del entorno de red (configurada con las IP's) señaladas en la imagen utilizando dispositivos de Cisco, incluyendo:
* 2 switchesen dmz y en inside.
* 1 router en outside.
* 1 firewall que se encuentra en el centro de la topología de la red.

Además, se revisó y corrigió el código de la Historia de Usuario 1.

![Sin título](https://github.com/INF225-2023-2-P201/06-mereketengue/assets/83144896/40418251-6ecc-476d-b2fe-5cdaef202d49)


También se implemento una interfaz básica con la que comenzar a trabajar, usando como GUI DearPyGui.

![Captura de pantalla 2023-10-08 222637](https://github.com/INF225-2023-2-P201/06-mereketengue/assets/55902337/ef9694a7-9607-4f39-9515-f8daad0bb528)

La interfaz esta conectada al modulo de procesamiento creado en el sprint 1. 

## Sprint 3
En este Sprint, el objetivo principal es establecer una base de datos funcional que permita almacenar información relevante de la red y conectarla de manera efectiva con el sistema de red. Esto es fundamental para que el sistema pueda operar de acuerdo a las intenciones del usuario y almacenar datos importantes para futuros análisis y gestión.
Trabajaremos Historia de Usuario 2: Implementación de Capa Red (Tareas 3 y 4)
Tareas del Sprint:
* Implementar la base de datos que permita almacenar información relacionada con la red.
> Sofía Parada, Benjamín Riveros, Patricio Miranda.
> **Peso: 50**

* Desarrollar el módulo de conexión entre el sistema de red y la base de datos. 
> Sofía Rojas, Ariel Pulgar.
> **Peso: 30**

* Realizar pruebas exhaustivas para verificar funcionalidad de la base de datos.
> Benjamín Gutiérrez.
> **Peso: 15**