---
aliases: [Tri-state buffer, High impedance, Fan-out]
author: Mindusting
corrected: false
creationDate: 2026-12-01 08:38:10
headerFile: false
modificationDate: 2026-12-01 09:00:30
rating: 
tags: [ComputerArchitecture]
---

# CIRCUITOS TRIESTADO Y FAN-OUT

> [!seealso]- MIRA TAMBIÉN
> - [Buses](buses.md)
> - [Puertas lógicas](../binary/logic/logic_gates.md)

> [!important] CONCEPTOS IMPORTANTES
> - La alta impedancia permite desconectar eléctricamente una salida.
> - Z no es un tercer valor booleano.
> - Dos salidas activas que intentan imponer niveles contrarios pueden provocar contención.

## FAN-OUT

El **fan-out** es el número de entradas que una salida lógica puede controlar manteniendo niveles eléctricos y temporización adecuados. En un bus, muchas entradas conectadas a una misma línea aumentan su carga; en CMOS la capacitancia puede hacer que las transiciones sean más lentas. Los buffers y repetidores ayudan a aislar o distribuir esa carga.

> [!note] NOTA
> Un buffer no inversor ordinario reproduce el estado lógico de su entrada, pero puede mejorar la capacidad de excitación de la señal. El fan-out admisible depende de la familia lógica, las corrientes, la capacitancia y los tiempos requeridos.

## BUFFER TRIESTADO

Un **buffer triestado** dispone de una entrada de datos `A`, una entrada de habilitación `EN` y una salida `Y`. Cuando está habilitado, reproduce la entrada. Cuando está deshabilitado, deja su salida en **alta impedancia** (`Z`), como si se desconectase del bus a efectos prácticos.

| EN  |  A  |  Y  |
|:---:|:---:|:---:|
|  0  |  0  |  Z  |
|  0  |  1  |  Z  |
|  1  |  0  |  0  |
|  1  |  1  |  1  |

Aquí `EN` es activa en alto. Existen variantes activas en bajo. El estado `Z` no significa que la tensión sea cero: el nivel de la línea queda determinado por otros emisores o por circuitos que fijan el estado cuando no hay emisor.

## COMPARTIR UNA LÍNEA

```text
A ----[BUF EN_A]----+
                    +---- BUS ----> receptores
B ----[BUF EN_B]----+
```

> [!example] EJEMPLO
> Si `A=0`, `B=1`, `EN_A=0` y `EN_B=1`, la salida de A está en alta impedancia y B coloca un 1 en el bus. Si ambos están deshabilitados, el bus no tiene un emisor activo. Si ambos están habilitados, se produce contención porque intentan imponer estados distintos.

## BUSES UNIDIRECCIONALES Y BIDIRECCIONALES

- **Unidireccional:** un buffer permite seleccionar cuándo se transmite o aislar segmentos.
- **Bidireccional:** un transceptor puede controlar la dirección y habilitar únicamente el camino correspondiente, evitando que ambos lados se exciten de forma incompatible.

> [!important] CONEXIONES COMPARTIDAS
> No se deben unir directamente salidas ordinarias que puedan tener niveles diferentes. En un bus triestado la lógica de control debe garantizar la exclusión de emisores. También se deben respetar los tiempos de deshabilitación y habilitación al cambiar de emisor.
