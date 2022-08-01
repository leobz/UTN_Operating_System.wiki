## Lineamientos de Implementación

- [Planificación](https://docs.google.com/document/d/1be91Gn93O2Vp8frZoV1i5CmtOG0scE1PS8dMHsCP314/edit#heading=h.2u6wntf)
- [Diagrama de estados de un Entrenador](https://docs.google.com/document/d/1be91Gn93O2Vp8frZoV1i5CmtOG0scE1PS8dMHsCP314/edit#)
- [Competición y Deadlock](https://docs.google.com/document/d/1be91Gn93O2Vp8frZoV1i5CmtOG0scE1PS8dMHsCP314/edit#heading=h.3tbugp1)
- [Tipo de mensajes](https://docs.google.com/document/d/1be91Gn93O2Vp8frZoV1i5CmtOG0scE1PS8dMHsCP314/edit#heading=h.28h4qwu)


## Entendiendo el Planificador

Cada [TCB](https://en.wikipedia.org/wiki/Thread_control_block), o Bloque de Control de Hilo, representa un proceso ligero, que es similar a los procesos que ejecuta nuestro sistema operativo (Por ejemplo, el navegador que estamos usando para ver este documento). Como nuestro sistema operativo deberia ser capaz de trabajar con un solo núcleo (aun existiendo procesadores con múltiples núcleos, el planificador aplica los mismos conceptos en cualquiera de ellos), eso significa solo se puede ejecutar **1 proceso a la vez** (Nosotros creemos que youtube, discord, y slack se estan ejecutando en simultaneo, pero en realidad, lo más probable es que se estén ejecutando 1 por 1, a una vezlocidad tan alta, que nos da la sensación de que ocurren en simultaneo).

Cuando hacemos doble click sobre un programa que queremos ejecutar, este se encola a una lista de procesos que se quedan esperando a que el S.O. les de tiempo de ejecución en el CPU. El sistema operativo tiene diferentes estrategias y algoritmos, que combina para decidir cual será el proximo proceso a ejecutarse. Esto es la **planificación de procesos**.

Para poder realizar dicha gestion, los procesos deberán transitar diferentes estados a lo largo de su ciclo de vida (En nuestro caso serán 5: `NEW`, `READY`, `EXEC`, `BLOCKED` y `EXIT`).

## Diseño del planificador de procesos

En este proyecto, los entrenadores deben realizar acciones (Moverse, Atrapar Pokemons, Intercambiar Pokemons).  
Dichos entrenadores solo se moverán cuando detecten que apareció un nuevo pokemon en el mapa (que a ellos les interese).  
Solo se puede mover un entrenador a la vez.  

Con esto en cuenta, la analogía con el planificador es la siguiente:

- Cada entrenador es un proceso/hilo de nuestro programa.
- Al aparecer pokemons, se activa la planificación de procesos.
- Para decidir cuál será el próximo proceso/entrenador que se ejecutará, se utilizarán 3 algoritmos de planificación (intercambiables por configuración): [First In First Out](https://en.wikipedia.org/wiki/FIFO_(computing_and_electronics)), [Round Robin](https://es.wikipedia.org/wiki/Planificaci%C3%B3n_Round-robin), o [Shortest Job First](https://en.wikipedia.org/wiki/Shortest_job_next).
- Cada **acción** que puede hacer un entrenador, es una **instucción** (MOVERSE EN UNA DIRECCION, ATRAPAR e INTERCAMBIAR)
- Se debe crear un detector de [deadlocks](https://en.wikipedia.org/wiki/Deadlock), de procesos/entrenadores. Dicho detector, debe ejecutar una politica de resolución de deadlock (seteada por configuración).

### Estructuras de Datos

Para poder administrar los entrenadores/procesos ligeros/hilos, el sistema operativo debe apoyarse en una estructura de administración que contenga datos tales como estado del proceso, instrucciones ejecuadas/pendientes, identificadores, etc.   
Esta estructura se llamará `TCB`, haciendo referencia al Thread Control Block de los sistemas operativos.

![image](https://user-images.githubusercontent.com/43507646/182261521-06d898e2-6403-4561-9ba1-0d618ec6516b.png)

### Transicición de Estados

#### Diagrama básico de 3 estados

Cuando ingresa un nuevo pokemon al mapa, se activa el planificador de procesos. Cada TCB, en su planificación mas básica, transita 3 estados: `NEW` (Cuando ingresa al sistema, por default todos los entrenadores ingresan al mismo tiempo), `READY` (Los entrenadores estan a espera de poder ejecutar sus instrucciones), `EXEC` (El entrenador ejecuta instrucciones/acciones)

![image](https://user-images.githubusercontent.com/43507646/182255780-e2731400-5fbf-479b-9003-044032b7378a.png)


#### Diagrama de 5 estados

Una vez entendido el diagrama de 3 estados, se agregan 2 estados más al flujo: `EXIT` (El entrendador completa su objetivo, por lo tanto sale del planificador) y `BLOCKED` (Realizó una captura, pero no existe ningun pokemon en el mapa que le interese, por lo cual se queda bloqueado).

Además, se suma un detector de interbloqueos (Para ahondar en el criterio de deadlock, verificar sección "Lineamientos de Implementación") que puede quitar los TCBs y resolverlos.

![image](https://user-images.githubusercontent.com/43507646/182262383-d5ab242c-c6aa-476b-be62-81e306adce31.png)
