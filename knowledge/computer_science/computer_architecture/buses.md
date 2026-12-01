---
aliases: [Computer bus, Data bus, Address bus]
author: Mindusting
corrected: false
creationDate: 2026-12-01 08:38:10
headerFile: false
modificationDate: 2026-12-01 08:41:05
rating: 
tags: [ComputerArchitecture]
---

# BUSES DE INTERCONEXIÓN

> [!seealso]- MIRA TAMBIÉN
> - [Estructuras de interconexión](interconnection_structures.md)
> - [Arbitraje y temporización](bus_arbitration_and_timing.md)
> - [Circuitos triestado](tri_state_buffers.md)

> [!important] CONCEPTOS IMPORTANTES
> - El bus es un medio de comunicación entre módulos.
> - Las líneas de datos, direcciones y control cumplen funciones distintas.
> - La anchura del bus de direcciones determina cuántas posiciones pueden identificarse.

## DEFINICIÓN

Un **bus** es un camino de comunicación que permite transferir información entre dos o más dispositivos. En el modelo de bus paralelo compartido, varias líneas transportan bits al mismo tiempo y varios receptores pueden observarlos, pero solo un emisor debe controlar las líneas compartidas simultáneamente.

## ESTRUCTURA DEL BUS

- **Bus de datos:** transmite las palabras que se leen o escriben.
- **Bus de direcciones:** identifica la posición de memoria, puerto o destino de la operación.
- **Bus de control:** transporta señales de lectura, escritura, reloj, confirmación, interrupción, solicitud y autorización, según el diseño.

> [!example] EJEMPLO
> Para escribir `0x37` en `0x1020`, el iniciador coloca la dirección `0x1020` en el bus de direcciones, el dato `0x37` en el de datos y activa la señal de escritura. El receptor seleccionado captura el dato cuando el protocolo indica que es válido.

## ANCHURA DEL BUS

> [!abstract] FÓRMULAS
> 
> $$N=2^a$$
> 
> $$C=2^a\cdot u$$
> 
> - $a$: número de bits de dirección.
> - $N$: número de direcciones posibles.
> - $u$: cantidad de bytes por posición direccionable.
> - $C$: capacidad direccionable en bytes, si todo el espacio se utiliza.

Con 16 bits de dirección y direccionamiento por byte se pueden identificar $2^{16}=65536$ bytes (64 KiB). Con direccionamiento por palabras de 4 bytes, las mismas 16 líneas identificarían 256 KiB. La memoria instalada puede ser menor que la capacidad direccionable.

El bus de datos de $d$ bits puede transportar hasta $d$ bits por transferencia paralela. Su anchura no tiene por qué coincidir con la del bus de direcciones ni con el tamaño de los registros de CPU.

> [!abstract] CAUDAL TEÓRICO
> 
> $$R=\frac{d}{8}\cdot f\cdot k$$
> 
> - $R$: bytes por segundo.
> - $d$: anchura en bits (suponiendo múltiplo de 8).
> - $f$: frecuencia de reloj en Hz.
> - $k$: transferencias de datos por ciclo.

> [!example] EJEMPLO
> Un bus de 32 bits a 50 MHz con una transferencia por ciclo tiene un máximo ideal de $4\times 50\times10^6=200\times10^6$ bytes/s (200 MB/s). La capacidad útil puede ser menor por arbitraje, direcciones, esperas y control.

## LÍNEAS DEDICADAS Y MULTIPLEXADAS

Las líneas dedicadas conservan su función; las multiplexadas en el tiempo realizan distintas funciones en distintas fases. Por ejemplo, las mismas líneas pueden transmitir primero una dirección y luego los datos. Esto reduce conexiones, pero requiere lógica y fases adicionales. También pueden existir buses físicamente separados para memoria y E/S, conectados mediante puentes.

## TIPOS DE TRANSFERENCIA

- **Lectura:** el iniciador solicita un dato y el receptor seleccionado lo devuelve.
- **Escritura:** el iniciador entrega el dato al receptor.
- **Lectura-modificación-escritura:** combinación en la que se lee un valor, se modifica y se escribe. Para que sea atómica se requiere soporte del protocolo.
- **Lectura después de escritura:** puede utilizarse para recuperar o verificar un valor, según las propiedades del dispositivo.

## BUSES Y ENLACES MODERNOS

El bus paralelo compartido es un modelo útil para aprender. PCI tradicional es un ejemplo de bus compartido; PCI Express utiliza enlaces serie punto a punto y conmutación. Por ello, no se debe aplicar directamente a PCIe el cálculo de un bus paralelo de líneas de datos sin considerar su codificación, carriles y protocolo.

## JERARQUÍA DE BUSES

Un único bus con muchos módulos puede sufrir más carga eléctrica, retardo de propagación y solicitudes simultáneas. Una jerarquía separa grupos de dispositivos según sus necesidades de velocidad, mediante puentes o adaptadores. Así, los periféricos lentos no tienen que ocupar continuamente las líneas usadas por la CPU y la memoria.

```text
CPU --- Bus de alta velocidad --- Memoria
                  |
                Puente
                  |
           Bus de perifericos
```

Las conexiones físicas pueden incluir líneas de alimentación y referencia de tensión (masa), además de las líneas de datos, direcciones y control. Los bits más significativos de una dirección pueden seleccionar un módulo, y los menos significativos una posición o registro dentro del mismo.
