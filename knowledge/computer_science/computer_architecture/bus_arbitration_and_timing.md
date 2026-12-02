---
aliases: [Bus arbitration, Bus timing]
author: Mindusting
corrected: false
creationDate: 2026-12-01 08:38:10
headerFile: false
modificationDate: 2026-12-02 04:27:00
rating: 
tags: [ComputerArchitecture]
---

# ARBITRAJE Y TEMPORIZACIÓN DE BUSES

> [!seealso]- MIRA TAMBIÉN
> - [Buses](buses.md)
> - [Circuitos triestado](tri_state_buffers.md)
> - [Rendimiento de buses](bus_performance.md)

> [!important] CONCEPTOS IMPORTANTES
> - El arbitraje decide qué dispositivo puede iniciar una transferencia en un recurso compartido.
> - La temporización define cuándo se consideran válidas las señales.
> - Los buses síncronos y asíncronos coordinan las operaciones de manera diferente.

## ARBITRAJE

Cuando varios módulos desean controlar un bus compartido, se necesita un **árbitro** o un mecanismo distribuido que conceda el derecho de uso. El dispositivo que inicia la operación recibe el nombre de **maestro** (*master* o iniciador); el módulo que responde es el destino (*slave* o receptor). Estos papeles corresponden a una transacción, no necesariamente a todo el funcionamiento del dispositivo.

### ARBITRAJE CENTRALIZADO

Un controlador recibe peticiones y concede acceso. Puede usar líneas independientes o un encadenamiento de autorización (*daisy chain*).

```text
Peticion compartida <--- D0, D1, D2
Arbitro --grant--> D0 --grant--> D1 --grant--> D2
```

El primer módulo solicitante que recibe la autorización puede detener su propagación y utilizar el bus. Los más cercanos al árbitro tienen prioridad en este esquema. Si el primero solicita continuamente, los últimos pueden sufrir inanición (*starvation*). Se pueden usar varios niveles de prioridad o un orden rotatorio para repartir el acceso.

### ARBITRAJE DISTRIBUIDO

No existe un árbitro central único. Los módulos cooperan mediante lógica y un protocolo para decidir quién transmite. La coordinación debe evitar que dos dispositivos se consideren propietarios del recurso a la vez.

## TEMPORIZACIÓN SÍNCRONA

Los sucesos se coordinan usando una señal de reloj. Los cambios y muestreos tienen lugar en fases o flancos definidos. Su diseño es relativamente sencillo, pero las velocidades de los dispositivos pueden ser distintas. Para acomodar receptores lentos se pueden insertar ciclos de espera.

> [!abstract] PERÍODO DEL RELOJ
> 
> $$T=\frac{1}{f}$$
> 
> Un reloj de 20 MHz tiene un período de 50 ns. Si una transacción requiere tres ciclos, tarda 150 ns sin contar esperas adicionales.

## TEMPORIZACIÓN ASÍNCRONA

La coordinación se realiza mediante señales de petición y confirmación (*handshake*) sin exigir un reloj común para determinar el instante de cada transferencia.

```text
Iniciador: dato valido + REQ -> Receptor
Iniciador:                 <- ACK
Iniciador: desactiva REQ   -> Receptor
Iniciador:                 <- desactiva ACK
```

Este ejemplo de protocolo de cuatro fases permite que el receptor confirme cuando está preparado. Su ventaja es la adaptación a distintos tiempos de respuesta; a cambio, requiere lógica de coordinación y las confirmaciones introducen tiempo adicional.

## DECISIONES DE DISEÑO

| ASPECTO       | ALTERNATIVAS                                        |
|:------------- |:--------------------------------------------------- |
| Líneas        | Dedicadas o multiplexadas                           |
| Control       | Arbitraje centralizado o distribuido                |
| Temporización | Síncrona o asíncrona                                |
| Anchura       | Más líneas y capacidad frente a coste y complejidad |

> [!note] NOTA
> El arbitraje y la temporización son conceptos independientes: el primero decide quién usa el recurso; la segunda determina cómo se desarrolla la transferencia.
