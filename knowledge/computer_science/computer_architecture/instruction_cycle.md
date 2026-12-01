---
aliases: [Instruction cycle, Fetch decode execute]
author: Mindusting
corrected: false
creationDate: 2026-12-01 08:38:10
headerFile: false
modificationDate: 2026-12-01 08:56:28
rating: 
tags: [ComputerArchitecture]
---

# CICLO DE INSTRUCCIÓN

> [!seealso]- MIRA TAMBIÉN
> - [Componentes y registros de la CPU](cpu_components.md)
> - [Interrupciones](interrupts.md)

> [!important] CONCEPTOS IMPORTANTES
> - La ejecución de un programa consiste en repetir ciclos de instrucción.
> - La búsqueda obtiene una instrucción de memoria y la ejecución realiza la acción que indica.
> - El PC puede avanzar secuencialmente o cambiar por un salto o una interrupción.

## DEFINICIÓN

El **ciclo de instrucción** es la secuencia de operaciones que efectúa una CPU para obtener, interpretar y ejecutar una instrucción. El modelo básico distingue dos fases: **búsqueda** (*fetch*) y **ejecución** (*execute*). Dentro de ellas se pueden distinguir pasos adicionales como la decodificación y el acceso a operandos.

```mermaid
flowchart TD
    A[Busqueda de instruccion] --> B[Decodificacion]
    B --> C[Obtencion de operandos]
    C --> D[Ejecucion]
    D --> E[Guardar resultado si procede]
    E --> F{Interrupcion pendiente y habilitada?}
    F -->|No| A
    F -->|Si| G[Atender interrupcion]
    G --> A
```

## FASE DE BÚSQUEDA

En un modelo sencillo de instrucciones de una palabra:

```text
MAR <- PC
MBR <- Memoria[MAR]
IR  <- MBR
PC  <- PC + 1
```

El incremento de 1 supone memoria direccionada por palabras y una instrucción de una palabra. En sistemas direccionados por bytes o con instrucciones de longitud variable, el avance depende de su tamaño.

## FASE DE EJECUCIÓN

La unidad de control decodifica IR y selecciona las acciones necesarias. No todas las instrucciones requieren acceder a memoria o usar la ALU.

| CLASE                     | EJEMPLO DIDÁCTICO | ACCIÓN                     |
|:------------------------- |:----------------- |:-------------------------- |
| Procesamiento             | `ADD R0, R1`      | Sumar registros            |
| Transferencia CPU-memoria | `LOAD R0, [0x20]` | Leer memoria               |
| Transferencia CPU-E/S     | `OUT PORT, R0`    | Enviar un dato a un puerto |
| Control                   | `JMP 0x40`        | Cambiar PC                 |

## EJEMPLO DE EJECUCIÓN

> [!example] EJEMPLO
> Supongamos un procesador ficticio de instrucciones de una palabra y este programa:
> 
> ```text
> DIRECCION  INSTRUCCION
> 10         LOAD R0, [50]
> 11         ADD R0, R1
> 12         STORE R0, [51]
> ```
> 
> Si `Memoria[50]=7`, `R1=3` y `PC=10`, al terminar la primera instrucción `R0=7`, `PC=11`. Después de la segunda `R0=10`, `PC=12`. La tercera guarda `10` en la dirección 51 y el PC pasa a 13.

## CICLO DE RELOJ FRENTE A CICLO DE INSTRUCCIÓN

Un ciclo de reloj es un período de la señal de reloj. Una instrucción puede ocupar varios ciclos; en procesadores segmentados se pueden solapar distintas instrucciones. No es correcto suponer que la frecuencia de reloj indica directamente el número de instrucciones ejecutadas por segundo.

El ciclo básico se repite hasta que se produce una condición de parada, un fallo irrecuperable o la desconexión del sistema. Las interrupciones introducen cambios controlados en el flujo.
