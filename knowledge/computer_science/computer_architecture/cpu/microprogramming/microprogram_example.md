---
aliases: [Microcode worked example]
author: Mindusting
corrected: false
creationDate: 2026-12-01 10:35:01
headerFile: false
modificationDate: 2026-12-02 12:02:51
rating: 
tags: [ComputerArchitecture]
---

# EJEMPLO DE DISEÑO DE MICROPROGRAMA

> [!seealso]- MIRA TAMBIÉN
> - [Microinstrucciones](microinstructions.md)
> - [Formatos](microinstruction_formats.md)
> - [Diseño de procesador](../processor_design.md)

> [!important] CONCEPTOS IMPORTANTES
> - El microcódigo debe corresponder a recursos y señales físicamente disponibles.
> - Un despacho por opcode permite compartir la búsqueda de instrucciones.
> - Los estados del microprograma se pueden verificar siguiendo registros y memoria.

## MODELO DEL PROCESADOR

Utilizaremos el procesador de acumulador de [Diseño de un procesador](../processor_design.md): memoria de 16 palabras de 8 bits, PC y MAR de 4 bits, IR, MDR y ACC de 8 bits, y una ALU que suma módulo 256. Una instrucción tiene opcode en los cuatro bits altos y dirección en los cuatro bajos. La memoria completa cada acceso dentro de un ciclo de control.

| OPCODE | ACCIÓN                        |
|:------ |:----------------------------- |
| 1      | LDA: cargar ACC desde memoria |
| 2      | ADD: sumar memoria a ACC      |
| 3      | STA: guardar ACC en memoria   |
| 4      | JZ: saltar si ACC=0           |
| F      | HLT: detener                  |

## SEÑALES DE CONTROL

Para mostrar una codificación horizontal, suponemos que existen caminos dedicados para las siguientes acciones. Cada bit representa la habilitación de una acción completa, incluyendo las selecciones de datos necesarias.

| BIT | SEÑAL    | MICROOPERACIÓN   |
|:--- |:-------- |:---------------- |
| 0   | PCtoMAR  | `MAR <- PC`      |
| 1   | RD       | `MDR <- M[MAR]`  |
| 2   | INCPC    | `PC <- PC+1`     |
| 3   | MDRtoIR  | `IR <- MDR`      |
| 4   | IRtoMAR  | `MAR <- IR[3:0]` |
| 5   | MDRtoACC | `ACC <- MDR`     |
| 6   | ADD      | `ACC <- ACC+MDR` |
| 7   | ACCtoMDR | `MDR <- ACC`     |
| 8   | WR       | `M[MAR] <- MDR`  |
| 9   | IRtoPC   | `PC <- IR[3:0]`  |

Se dispone de un comparador que produce la condición Z=(ACC=0). INCPC es independiente del camino de lectura de memoria. Las microórdenes no necesariamente representan un único cable en una implementación real; aquí se consideran diez señales lógicas ya interpretadas por la ruta de datos.

## FORMATO DE PALABRA DE CONTROL

El diseño admite 32 microdirecciones, aunque se utilizará una parte. Cada palabra contiene 10 bits de control, 2 bits de modo y 5 bits de destino.

```text
| control (10) | modo (2) | destino (5) |
```

| MODO | CÁLCULO DE SIGUIENTE DIRECCIÓN |
|:---- |:------------------------------ |
| `00` | RDC+1                          |
| `01` | destino                        |
| `10` | Despacho según opcode de IR    |
| `11` | destino si Z=1; RDC+1 si Z=0   |

El campo destino se ignora en los modos 00 y 10. Se presupone una tabla o lógica de despacho que asigna 1 a 4, 2 a 7, 3 a 10, 4 a 13 y F a 16. Los opcodes inválidos llevan a 17, un estado de parada por error.

## MEMORIA DE CONTROL

| RDC | CONTROL (HEX) | MODO | DESTINO | MICROOPERACIÓN                |
| ---:| -------------:|:----:| -------:|:----------------------------- |
|   0 |         `001` |  00  |       - | MAR <- PC                     |
|   1 |         `006` |  00  |       - | Leer memoria e incrementar PC |
|   2 |         `008` |  00  |       - | IR <- MDR                     |
|   3 |         `000` |  10  |       - | Despacho por opcode           |
|   4 |         `010` |  00  |       - | MAR <- IR\[3:0\] (LDA)        |
|   5 |         `002` |  00  |       - | Leer operando                 |
|   6 |         `020` |  01  |       0 | ACC <- MDR                    |
|   7 |         `010` |  00  |       - | MAR <- IR\[3:0\] (ADD)        |
|   8 |         `002` |  00  |       - | Leer operando                 |
|   9 |         `040` |  01  |       0 | ACC <- ACC+MDR                |
|  10 |         `010` |  00  |       - | MAR <- IR\[3:0\] (STA)        |
|  11 |         `080` |  00  |       - | MDR <- ACC                    |
|  12 |         `100` |  01  |       0 | Escribir memoria              |
|  13 |         `000` |  11  |      15 | Comprobar Z (JZ)              |
|  14 |         `000` |  01  |       0 | Salto no tomado               |
|  15 |         `200` |  01  |       0 | PC <- IR\[3:0\]               |
|  16 |         `000` |  01  |      16 | Parada HLT                    |
|  17 |         `000` |  01  |      17 | Parada por opcode inválido    |

El resto de direcciones puede reservarse y programarse con una transición segura al estado de error. Los estados de parada se mantienen sin modificar los registros; un sistema real puede añadir una señal de detención o diagnóstico.

## CODIFICACIÓN DE UNA PALABRA

> [!example] EJEMPLO
> En la microdirección 1 se activan los bits 1 y 2: `control=0x006`. Modo=0 y destino=0.
> ```text
> 0000000110 00 00000
> ```
> Para la microdirección 6, `control=0x020`, modo `01`, destino `00000`:
> ```text
> 0000100000 01 00000
> ```
> La señal MDRtoACC se activa y la próxima microdirección es 0.

La memoria de control completa tiene $32\times17=544$ bits. Si se implementa en palabras físicas de 24 bits por conveniencia, se utilizarían 768 bits físicos.

## EJECUCIÓN PASO A PASO

Supongamos PC=0, ACC=0, M\[0\]=`0x18` (LDA 8), M\[1\]=`0x29` (ADD 9), M\[2\]=`0xF0` (HLT), M\[8\]=5, M\[9\]=7.

| MICRODIRECCIÓN | RESULTADO TRAS EL CICLO |
|:--------------:|:----------------------- |
|       0        | MAR=0                   |
|       1        | MDR=0x18, PC=1          |
|       2        | IR=0x18                 |
|       3        | RDC siguiente=4         |
|       4        | MAR=8                   |
|       5        | MDR=5                   |
|       6        | ACC=5, RDC siguiente=0  |

La siguiente instrucción recorre 0,1,2,3,7,8,9 y deja ACC=12. La instrucción HLT recorre 0,1,2,3,16 y permanece en 16. El microprograma no modifica la memoria de usuario salvo durante STA.

## COMPARACIÓN CON LA REALIZACIÓN CABLEADA

La tabla de estados del procesador y esta tabla de microcódigo describen operaciones equivalentes para las instrucciones propuestas, aunque la distribución de ciclos puede variar (por ejemplo, JZ tiene dos pasos de control después del despacho). Una realización cableada calcula las señales y transiciones mediante lógica; aquí se leen desde la memoria de control y se interpretan mediante el secuenciador.
