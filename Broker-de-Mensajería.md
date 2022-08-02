Será el encargado de administrar las colas de mensajes de nuestro sistema. Como tal tendrá la responsabilidad de:
- Administrar los suscriptores (Teams, Game Cards) asociados a las distintas colas.
- Administrar la recepción, envío y confirmación de todos los mensajes a los múltiples suscriptores.
- Mantener un registro de los últimos mensajes recibidos de las colas indicadas para futuros suscriptores.
- Mantener e informar en todo momento los estados de las colas, con sus mensajes y suscriptores.

Para explicar esto, primero nos enfocaremos en el conceptos técnicos de qué es una Cola de mensajes (o Message Queue) para luego abordar los aspectos y lineamientos técnicos que tendrá nuestra implementación. 

## Abstract - Message Queue (MQ)

Las colas de mensajes son software que permiten la comunicación entre procesos (IPC) de manera asíncrona, lo que significa que el emisor y el receptor del mensaje no necesitan interactuar con la cola de mensajes al mismo tiempo. 

Cada mensaje colocado en una cola se almacena hasta que el/los destinatarios los recuperen y/o lean. Las colas de mensajes tienen límites implícitos o explícitos sobre el tamaño de los datos que pueden ser transmitidos en un solo mensaje y el número de mensajes que pueden quedar pendientes en la cola.  

De esta manera, vamos a tener varios procesos que van a funcionar como publicadores (o Publishers) que van a ser los encargados de dejar mensajes en una Cola de mensajes en particular mientras que otros procesos van a funcionar como suscriptores (o Suscribers) que van a recibir aquellos mensajes que lleguen a las colas de mensajes donde estén suscriptos.

![image](https://user-images.githubusercontent.com/43507646/182266685-90d74658-4f32-4828-98ad-a861ee5b47dd.png)


En el ámbito de nuestro trabajo practico implementaremos una serie de colas de mensajes que utilizaremos para distintos propósitos que explicaremos más adelante. Dichas colas de mensajes deben cumplir con los siguientes aspectos técnicos:
- Durabilidad: Todo mensaje debe permanecer en la cola de mensajes hasta que todos los Suscribers lo reciban.
- Notificación de recepción: Todo mensaje entregado debe ser confirmado por cada Suscriptor para marcarlo y no enviarse nuevamente al mismo.
- Mantenibilidad: Cada cola de mensaje debe mantener su estado y borrar los mensajes que fueron eliminados de la caché por el algoritmo de reemplazo
- Asincronismo: La recepción y notificación de mensajes pueden diferir en el tiempo. No deben notificarse inmediatamente a los componentes suscritos a dicha cola.


## Lineamiento e Implementación

- [Administración de mensajes](https://docs.google.com/document/d/1be91Gn93O2Vp8frZoV1i5CmtOG0scE1PS8dMHsCP314/edit#heading=h.35nkun2)
- [Particiones dinámicas con compactación](https://docs.google.com/document/d/1be91Gn93O2Vp8frZoV1i5CmtOG0scE1PS8dMHsCP314/edit#)
  - [Procedimiento para almacenamiento de datos](https://docs.google.com/document/d/1be91Gn93O2Vp8frZoV1i5CmtOG0scE1PS8dMHsCP314/edit#heading=h.44sinio)
- [Algoritmos para elección de partición libre y elección de víctima
](https://docs.google.com/document/d/1be91Gn93O2Vp8frZoV1i5CmtOG0scE1PS8dMHsCP314/edit#)
- [Buddy System](https://docs.google.com/document/d/1be91Gn93O2Vp8frZoV1i5CmtOG0scE1PS8dMHsCP314/edit#)
- [Dump de la Caché](https://docs.google.com/document/d/1be91Gn93O2Vp8frZoV1i5CmtOG0scE1PS8dMHsCP314/edit#)
- [Tipos de Suscribers](https://docs.google.com/document/d/1be91Gn93O2Vp8frZoV1i5CmtOG0scE1PS8dMHsCP314/edit#heading=h.1y810tw)
  - [Suscriptor global](https://docs.google.com/document/d/1be91Gn93O2Vp8frZoV1i5CmtOG0scE1PS8dMHsCP314/edit#heading=h.4i7ojhp)
  - [Suscriptor globales por mensajes correlativos](https://docs.google.com/document/d/1be91Gn93O2Vp8frZoV1i5CmtOG0scE1PS8dMHsCP314/edit#heading=h.2xcytpi)
- [Listado de Message Queues](https://docs.google.com/document/d/1be91Gn93O2Vp8frZoV1i5CmtOG0scE1PS8dMHsCP314/edit#heading=h.1ci93xb)
- [Tipos de datos](https://docs.google.com/document/d/1be91Gn93O2Vp8frZoV1i5CmtOG0scE1PS8dMHsCP314/edit#heading=h.3whwml4)

## Diseño implementado: Arquitectura de la Administración de Mensajes 

![image](https://user-images.githubusercontent.com/43507646/182267963-6d1a0c57-fbb6-4268-b3a0-3d5299cd6196.png)

### Estructuras de datos utilizadas

![image](https://user-images.githubusercontent.com/43507646/182267880-d6d29f17-1e73-4f9b-8ff2-4f17de5932e6.png)

### Diseño

![image](https://user-images.githubusercontent.com/43507646/182267763-855620aa-4d17-45fa-920a-d467d406e641.png)

## Diseño implementado: Administración de Memoria Caché

![image](https://user-images.githubusercontent.com/43507646/182268325-9b4204d3-4357-4c4c-87fa-f5672a0f9abb.png)
 
![image](https://user-images.githubusercontent.com/43507646/182268504-9961ef38-d5c4-4069-a224-249f460565d2.png)


### Estructuras de Datos: Buddy System

![image](https://user-images.githubusercontent.com/43507646/182268597-eab1ec4e-8af0-452e-93b4-0237fea6d48c.png)

### Ejemplo de flujo de procesamiento: Buddy System

![image](https://user-images.githubusercontent.com/43507646/182268714-1c6576b0-c0ee-4c63-88ef-b50f9bfd3c86.png)

### Estructuras de Datos + Flujo de procesamiento: Particiones dinámicas

![image](https://user-images.githubusercontent.com/43507646/182268813-2d53d734-22dc-4873-a167-827a41260f74.png)
