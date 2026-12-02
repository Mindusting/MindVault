---
aliases: [Computer architecture, Computer organization]
author: Mindusting
corrected: false
creationDate: 2026-12-01 08:38:10
headerFile: true
modificationDate: 2026-12-02 04:27:00
rating: 
tags: [ComputerArchitecture]
---

# ARQUITECTURA Y ORGANIZACIÓN DE COMPUTADORES

> [!seealso]- MIRA TAMBIÉN
> - [Binario y sistemas digitales](../binary/binary.md)

> [!important] CONCEPTOS IMPORTANTES
> - La arquitectura describe el comportamiento visible para el programador; la organización explica cómo se implementa.
> - Un computador combina procesamiento, almacenamiento, transferencia y control.
> - Las puertas lógicas, los registros y las unidades funcionales pertenecen a distintos niveles de abstracción.

## DEFINICIÓN

La **arquitectura de computadores** estudia los atributos de un sistema de computación que determinan cómo puede programarse y utilizarse. La **organización de computadores** estudia las unidades funcionales, su funcionamiento y sus interconexiones físicas. Ambas perspectivas permiten entender cómo un programa escrito en un lenguaje de alto nivel llega a convertirse en operaciones de circuitos digitales.

## FUNDAMENTOS

- [Computadores y sistemas de información](computer_systems.md).
- [Historia de los computadores](computer_history.md).
- [Arquitectura de Von Neumann](von_neumann_architecture.md).
- [Componentes y registros de la CPU](cpu_components.md).

## REPRESENTACIÓN DE INFORMACIÓN Y LÓGICA DIGITAL

Estos conceptos se desarrollan en [Binario y sistemas digitales](../binary/binary.md), desde los sistemas de numeración hasta los circuitos combinacionales y secuenciales. Antes de estudiar el ciclo de instrucción conviene conocer la [ALU](../binary/arithmetic/alu.md), los [biestables](../binary/components/flip_flops.md) y los [registros de desplazamiento](../binary/components/shift_registers.md).

## FUNCIONAMIENTO E INTERCONEXIÓN

- [Ciclo de instrucción](instruction_cycle.md).
- [Interrupciones](interrupts.md).
- [Estructuras de interconexión](interconnection_structures.md).
- [Buses](buses.md).
- [Arbitraje y temporización](bus_arbitration_and_timing.md).
- [Rendimiento de buses](bus_performance.md): ancho de banda, ocupación y solapamiento.
- [Circuitos triestado y fan-out](tri_state_buffers.md).

## UNIDAD DE MEMORIA

- [Unidad de memoria](memory/memory.md): organización, jerarquía, circuitos integrados, caché y almacenamiento secundario.

## ENTRADA Y SALIDA

- [Entrada y salida](input_output/input_output.md): controladores, polling, interrupciones, DMA y procesadores de E/S.

## REPERTORIO DE INSTRUCCIONES MIPS

- [Arquitectura y ensamblador MIPS](mips/mips.md): registros, formatos, operaciones y programación con MARS.

## DISEÑO DE LA CPU

- [Organización interna de CPU](cpu/cpu.md): repertorio, direccionamiento, ruta de datos y unidad de control.
- [Microprogramación](cpu/microprogramming/microprogramming.md): memoria de control, modelo de Wilkes, secuenciamiento y formatos.

## REPASO

- [Ejercicios y soluciones](computer_architecture_exercises.md).
- [Chuleta de arquitectura de computadores](computer_architecture_cheatsheet.md).
