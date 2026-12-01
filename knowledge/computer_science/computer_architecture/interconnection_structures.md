---
aliases: [Interconnection structures]
author: Mindusting
corrected: false
creationDate: 2026-12-01 08:38:10
headerFile: false
modificationDate: 2026-12-01 08:58:56
rating: 
tags: [ComputerArchitecture]
---

# ESTRUCTURAS DE INTERCONEXIÓN

> [!seealso]- MIRA TAMBIÉN
> - [Componentes de la CPU](cpu_components.md)
> - [Buses](buses.md)

> [!important] CONCEPTOS IMPORTANTES
> - Las interconexiones permiten transferir datos, direcciones y señales de control.
> - CPU, memoria y E/S tienen necesidades de comunicación diferentes.
> - Una interconexión compartida necesita coordinación entre emisores.

## DEFINICIÓN

Una **estructura de interconexión** es el conjunto de caminos y mecanismos que permite intercambiar información entre los módulos de un computador. No basta con conectar componentes: debe existir un protocolo que indique quién puede transmitir, cuál es el destino y cuándo es válido el dato.

## TRANSFERENCIAS NECESARIAS

| ORIGEN  | DESTINO               | OPERACIÓN                                       |
|:------- |:--------------------- |:----------------------------------------------- |
| Memoria | CPU                   | Leer instrucciones o datos                      |
| CPU     | Memoria               | Escribir datos                                  |
| E/S     | CPU                   | Lectura de un periférico                        |
| CPU     | E/S                   | Escritura o envío de órdenes                    |
| E/S     | Memoria (o viceversa) | Transferencia directa, si el sistema lo permite |

## ORGANIZACIONES BÁSICAS

### E/S A TRAVÉS DE LA CPU

La CPU lee datos de un módulo y los escribe en el otro. Es una organización sencilla, pero obliga a dedicar tiempo del procesador a cada transferencia. Si el periférico es lento, el procesador puede pasar mucho tiempo gestionando la comunicación.

### E/S A TRAVÉS DE LA MEMORIA

La memoria puede atender solicitudes procedentes de distintos módulos. La CPU puede dejar una petición en memoria para que otro módulo la consulte; se necesita lógica para resolver los conflictos de acceso. El intercambio de bloques puede realizarse sin que cada palabra pase por los registros de la CPU.

### CONMUTADOR CENTRAL

Un elemento central conecta los módulos y selecciona caminos. Si el diseño permite caminos independientes, varias comunicaciones que no compitan por el mismo destino pueden coexistir. El coste y la complejidad crecen con el número de conexiones.

### BUS COMPARTIDO

```text
       CPU          Memoria          Modulo E/S
        |              |                 |
========+==============+=================+=======
                    BUS
```

Los módulos comparten líneas de comunicación. En un bus clásico, solo un emisor puede controlar un conjunto compartido de líneas en cada instante. El bus puede conectar directamente todos los módulos o utilizar controladores y puentes entre varios buses.

## COMPARACIÓN

| ORGANIZACIÓN        | VENTAJA                                   | LIMITACIÓN                       |
|:------------------- |:----------------------------------------- |:-------------------------------- |
| A través de CPU     | Control sencillo                          | Ocupa tiempo de CPU              |
| A través de memoria | Menos intervención por dato               | Conflictos de acceso a memoria   |
| Conmutador          | Posibilidad de transferencias simultáneas | Complejidad del conmutador       |
| Bus compartido      | Menos conexiones directas                 | Capacidad compartida y arbitraje |

> [!note] NOTA
> No son categorías mutuamente excluyentes en un computador real. Un equipo puede utilizar buses, enlaces punto a punto y conmutadores simultáneamente.

## ACCESO DIRECTO A MEMORIA

El DMA (*Direct Memory Access*) permite intercambiar bloques entre un dispositivo de E/S y la memoria sin que la CPU tenga que copiar cada palabra. La CPU configura la operación y el controlador realiza las transferencias, utilizando el mecanismo de interconexión disponible. El dispositivo puede notificar la finalización mediante una interrupción.
