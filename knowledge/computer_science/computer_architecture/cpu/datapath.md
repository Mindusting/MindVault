---
aliases: [Datapath, register transfer language]
author: Mindusting
corrected: false
creationDate: 2026-12-01 10:35:01
headerFile: false
modificationDate: 2026-12-01 11:58:19
rating: 
tags: [ComputerArchitecture]
---

# RUTA DE DATOS Y MICROOPERACIONES

> [!seealso]- MIRA TAMBIÉN
> - [Organización de CPU](cpu.md)
> - [Registros de CPU](../cpu_components.md)
> - [ALU](../../binary/arithmetic/alu.md)
> - [Unidad de control](hardwired_control.md)

> [!important] CONCEPTOS IMPORTANTES
> - La ruta de datos contiene los recursos que realizan las transformaciones y transferencias.
> - Una microoperación es una acción elemental sobre datos.
> - Una microorden es una señal de control que habilita o selecciona esa acción.

## DEFINICIÓN

La **ruta de datos** (*datapath*) o unidad de procesamiento es el conjunto de registros, operadores, multiplexores, buses y caminos por los que circula la información de la CPU. La unidad de control decide qué camino se utiliza, cuándo se escribe un registro y qué función realiza la ALU.

```mermaid
flowchart LR
    R[Banco de registros] --> M[MUX de operandos]
    I[Inmediato] --> M
    M --> A[ALU]
    A --> W[MUX de resultado]
    A --> MEM[Memoria de datos]
    R --> MEM
    MEM --> W
    W --> R
    A --> C[Unidad de control]
    C --> M
    C --> A
    C --> W
    C --> R
```

El diagrama es una simplificación: no muestra PC, memoria de instrucciones, todos los buses ni los registros intermedios. El MUX de resultado selecciona, por ejemplo, el resultado de ALU o el dato leído de memoria.

## MICROOPERACIONES

Una **microoperación** es una acción elemental que realiza la ruta de datos sobre la información. No es una instrucción máquina completa necesariamente. Se puede describir utilizando notación de transferencia entre registros (RTL).

| CLASE              | EJEMPLO           | ACCIÓN                             |
|:------------------ |:----------------- |:---------------------------------- |
| Transferencia      | `R1 <- R0`        | Copiar el contenido de un registro |
| Transferencia      | `MAR <- PC`       | Cargar dirección de memoria        |
| Transferencia      | `MDR <- M[MAR]`   | Leer memoria                       |
| Proceso aritmético | `R2 <- R0 + R1`   | Sumar operandos mediante ALU       |
| Proceso lógico     | `R2 <- R0 AND R1` | AND bit a bit                      |
| Desplazamiento     | `R0 <- R0 << 1`   | Desplazar bits                     |

La flecha `<-` indica escritura del destino al capturar un resultado válido. Las microoperaciones simultáneas deben leer los valores previstos antes de la actualización, salvo que el diseño especifique otra temporización.

## MICROÓRDENES Y SEÑALES DE CONTROL

Las señales de control habilitan los elementos que hacen posible las microoperaciones. Por ejemplo, para `R2 <- R0 + R1`, un banco de registros puede recibir selección de lectura A=0 y B=1, función de ALU=ADD, selección de escritura=2 y señal de escritura habilitada.

> [!example] EJEMPLO DE CONTROL
> Supongamos `R0=5`, `R1=7`. Las dos salidas del banco se conectan a la ALU; la unidad de control selecciona ADD. La salida se estabiliza en 12. Al flanco de reloj, si está activa la escritura, R2 pasa a contener 12. Si la escritura no está habilitada, R2 conserva su valor anterior.

## CONCURRENCIA DE MICROOPERACIONES

Dos acciones pueden ejecutarse en paralelo si disponen de recursos suficientes y no existe dependencia temporal incompatible. En un bus único no se deben habilitar dos fuentes distintas simultáneamente. Una ALU única tampoco puede sumar y restar dos pares independientes en el mismo ciclo sin recursos adicionales.

> [!example] EJEMPLO
> Se quiere `R1 <- R0` y `R3 <- R2` en un ciclo. Con un único bus y una sola fuente habilitada, hay conflicto; hay que separar ambas transferencias. Con dos caminos independientes y dos destinos habilitables, pueden hacerse juntas.

## RUTA DE DATOS DE VARIOS CICLOS

Un diseño puede reutilizar la ALU para calcular PC+4, direcciones efectivas y operaciones aritméticas en ciclos distintos. Registros intermedios conservan operandos y resultados entre ciclos. Esto reduce duplicación de hardware, pero exige más estados de control.

El diseño de la ruta de datos determina qué microoperaciones existen y cuáles pueden combinarse. No basta con describir una instrucción matemáticamente: hay que asignar recursos, caminos y tiempos para hacerla posible.
