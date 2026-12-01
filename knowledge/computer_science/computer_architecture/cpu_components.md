---
aliases: [Central processing unit, CPU]
author: Mindusting
corrected: false
creationDate: 2026-12-01 08:38:10
headerFile: false
modificationDate: 2026-12-01 08:55:39
rating: 
tags: [ComputerArchitecture]
---

# COMPONENTES Y REGISTROS DE LA CPU

> [!seealso]- MIRA TAMBIÉN
> - [Arquitectura de Von Neumann](von_neumann_architecture.md)
> - [ALU](../binary/arithmetic/alu.md)
> - [Circuitos secuenciales](../binary/components/sequential_logic.md)
> - [Ciclo de instrucción](instruction_cycle.md)

> [!important] CONCEPTOS IMPORTANTES
> - La CPU interpreta y ejecuta instrucciones.
> - La ALU transforma datos; los registros almacenan valores temporalmente.
> - PC, IR, MAR y MBR cumplen funciones diferentes.

## DEFINICIÓN

La **unidad central de procesamiento** (CPU, *Central Processing Unit*) coordina y realiza las operaciones necesarias para ejecutar un programa. Se comunica con la memoria principal y los módulos de entrada/salida.

## UNIDADES FUNCIONALES

### UNIDAD DE CONTROL

Interpreta las instrucciones y genera señales que determinan qué registros se leen, qué operación realiza la ALU y dónde se guarda el resultado. Una operación compleja puede requerir varias transferencias internas.

### UNIDAD ARITMÉTICO-LÓGICA

La [ALU](../binary/arithmetic/alu.md) ejecuta operaciones aritméticas y lógicas. Recibe operandos y señales de selección; produce resultados y, según el diseño, indicadores de estado (cero, acarreo, signo y desbordamiento).

### REGISTROS E INTERCONEXIONES

Los registros son elementos de almacenamiento de pequeña capacidad situados en el procesador. Se comunican mediante caminos de datos, multiplexores y señales de habilitación. Los registros pueden contener operandos, resultados, direcciones o información de control.

| REGISTRO                                | FUNCIÓN                                                     |
|:--------------------------------------- |:----------------------------------------------------------- |
| PC (*Program Counter*)                  | Dirección de la próxima instrucción en el modelo secuencial |
| IR (*Instruction Register*)             | Instrucción que se está interpretando                       |
| MAR (*Memory Address Register*)         | Dirección de memoria que se desea leer o escribir           |
| MBR/MDR (*Memory Buffer/Data Register*) | Dato leído o pendiente de escritura                         |
| Registros de propósito general          | Operandos, resultados y otros valores temporales            |
| Registro de estado                      | Indicadores de operaciones y, según la CPU, bits de control |

> [!note] NOTA
> MAR, MBR e IR son registros del modelo didáctico de CPU. No necesariamente existen como registros independientes o accesibles al programador en todas las implementaciones modernas.

## INTERCAMBIO CON MEMORIA

> [!example] EJEMPLO
> Para leer la palabra ubicada en la dirección `0x20`:
> 
> ```text
> MAR <- 0x20
> Solicitar lectura
> MBR <- Memoria[MAR]
> R0  <- MBR
> ```
> 
> Primero se especifica la dirección, después se lee el contenido y finalmente se guarda el dato en el registro `R0`. La flecha `<-` indica una transferencia, no una comparación.

Para escribir se carga MAR con la dirección, MBR con el dato y se activa la orden de escritura. El sistema espera a que la operación se complete según el protocolo de memoria.

## ENTRADA Y SALIDA

Un módulo de E/S puede disponer de registros de dirección y datos análogos a MAR y MBR, además de registros de control y estado. Estos registros permiten seleccionar un dispositivo o una función y transferir información entre el exterior y el sistema.

> [!example] EJEMPLO
> Al sumar dos valores de registros, la unidad de control selecciona ambos operandos, activa la suma en la ALU y habilita la escritura del resultado en el registro de destino. Las señales deben coordinarse para que se capture un resultado válido.
