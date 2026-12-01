---
aliases: [Microprogramming, microcode]
author: Mindusting
corrected: false
creationDate: 2026-12-01 10:35:01
headerFile: true
modificationDate: 2026-12-02 12:03:55
rating: 
tags: [ComputerArchitecture]
---

# MICROPROGRAMACIÓN

> [!seealso]- MIRA TAMBIÉN
> - [Organización de CPU](../cpu.md)
> - [Ruta de datos](../datapath.md)
> - [Control cableado](../hardwired_control.md)

## DEFINICIÓN

La **microprogramación** es una técnica de implementación de la unidad de control que representa secuencias de acciones elementales mediante palabras almacenadas en una memoria de control. Una instrucción máquina puede requerir varias microinstrucciones para dirigir los componentes de la ruta de datos.

La microprogramación no es programación ordinaria en ensamblador: se encuentra en un nivel de implementación interno al procesador. El programa de usuario utiliza la ISA, mientras que el microprograma genera señales que realizan sus operaciones.

## FUNDAMENTOS

- [Microinstrucciones y arquitectura de control](microinstructions.md).
- [Modelo de Wilkes](wilkes_model.md).
- [Secuenciamiento explícito e implícito](microsequencing.md).
- [Formatos horizontal, vertical y mixto](microinstruction_formats.md).
- [Ejemplo completo de microprograma](microprogram_example.md).

## REPASO

- [Ejercicios resueltos](microprogramming_exercises.md).
