# **Correcciones hito 1:**

-Los objetivos del proyecto estaban bien planteados, se nos recomendó investigar cada capa implementada, las cuales las interpretamos de las siguientes formas:

 * Capa empresarial: Sector donde interactúa el cliente final y el administrador de red para realizar sus peticiones, en base a sus objetivos procesos y metas, para después planificar a futuro posibles intenciones.
 * Capa de intención: Es una interfaz para los objetos de red y realiza acciones sobre estos para evaluar sus intenciones. Interactúa con el knowledge para basar sus acciones.
 * Capa de red: Contiene todo lo físico relacionado a la red, su trabajo es transformar los datos de esta para que la capa de intención pueda trabajar fácilmente.

-Actores relevantes: Usuario final se refiere a todo que interactué con el sistema, ya sea un gerente de seguridad u otra persona, por lo que se cambia HU para incluir a usuario.

-Product Backlog: 

 * Para HU3 se indica que el administrador de red quiere tener la capacidad de realizar análisis de trafico y uso de recursos en la red, a análisis de trafico nos referimos a la generación mediante software como Wireshark en donde se generen métricas y datos de como interactúa la red.
 * Debido a la complejidad de la HU1, se modifico para que solo  fuera la implementación de un modulo de procesamiento de lenguaje natural usando Python, y estableciéndole parámetros para que se pueda utilizar, a raíz de esto se modifico sprint 1.
 * La HU sobre sugerencia de intenciones pasa a ser un requisito extra-funcional.

-Diagramas de contexto y modelo de dominio: Se corrige cardinalidad.

![imagen](https://github.com/INF225-2023-2-P201/06-mereketengue/assets/83144896/83bf0b79-af1b-48fe-945b-d6eacbe835a4)

# Correcciones hito 2

* Se ordena wiki de forma coherente, dejando pagina principal con hitos en orden secuencial, se crea zona de correcciones y se separan los sprints.

* Se colocan pesos en las tareas que le faltaban y se incluyen imagenes en los resultados del sprint 1.

* Se indican bibliotecas necesarias en Readme y se incorporan capturas de pantalla demostrando funcionamiento.

# Correcciones hito 3:

* Se ordena wiki, creando una pagina home con vinculos a respectivas zonas, se crea una pagina resultados.

* Se modifica readme incluyendo instrucciones de ejecucion para cada archivo.

* Se indica paso a paso para ejecutar programa en readme.

# Correcciones hito 4:
* Se actualiza el archivo ibn.sql, esta vez contiene las tablas firewall, pcserver y router (resultados sprint backlog 3).
* Se actualiza el archivo PLN.py.
* Se agregaron Issues.

# Correcciones hito 4:
* Se agregan 2 API's, una para mostrar la topología de la red y otra para mostrar el historial.