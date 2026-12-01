---
aliases: [Processor design, ASM chart]
author: Mindusting
corrected: false
creationDate: 2026-12-01 10:35:01
headerFile: false
modificationDate: 2026-12-02 12:00:01
rating: 
tags: [ComputerArchitecture]
---

# FASES DEL DISEÑO DE UN PROCESADOR

> [!seealso]- MIRA TAMBIÉN
> - [Unidad de control cableada](hardwired_control.md)
> - [Ruta de datos](datapath.md)
> - [Repertorio de instrucciones](instruction_set.md)
> - [Ciclo de instrucción](../instruction_cycle.md)

> [!important] CONCEPTOS IMPORTANTES
> - El diseño parte del repertorio y de las operaciones que debe realizar.
> - El diagrama ASM distribuye las microoperaciones en estados y decisiones.
> - El diseño es iterativo: los recursos elegidos condicionan el control.

## FASES DE DISEÑO

1. Definir el repertorio, formatos, registros y semántica de cada instrucción.
2. Describir las operaciones y el flujo de búsqueda, decodificación y ejecución.
3. Asignar recursos de ruta de datos: ALU, registros, memoria, buses, multiplexores.
4. Dividir la ejecución en ciclos mediante un diagrama ASM (*Algorithmic State Machine*).
5. Diseñar la unidad de control y las conexiones físicas de la ruta de datos.
6. Verificar el funcionamiento, temporización y costes; iterar las fases necesarias.

## DIAGRAMA ASM

Un diagrama ASM combina estados, decisiones y salidas condicionales. Una caja de estado representa acciones asociadas a un período de reloj; las decisiones determinan el camino de transición según señales de entrada. Las acciones de una caja condicional pueden depender del resultado de esa decisión sin requerir otro estado por sí mismas.

## EJEMPLO DE DISEÑO

> [!example] PROCESADOR DE ACUMULADOR
> Diseñamos un procesador ficticio de 8 bits con memoria de 16 posiciones de 8 bits, un acumulador ACC de 8 bits, PC de 4 bits, IR de 8 bits, MAR de 4 bits y MDR de 8 bits. Cada instrucción contiene opcode de 4 bits y dirección de 4 bits. Se utiliza aritmética módulo 256.
> 
> | OPCODE | INSTRUCCIÓN | SEMÁNTICA           |
> |:------ |:----------- |:------------------- |
> | `0x1`  | LDA a       | `ACC <- M[a]`       |
> | `0x2`  | ADD a       | `ACC <- ACC + M[a]` |
> | `0x3`  | STA a       | `M[a] <- ACC`       |
> | `0x4`  | JZ a        | `PC <- a` si ACC=0  |
> | `0xF`  | HLT         | Detener ejecución   |
> 
> Los demás opcodes se consideran inválidos. El PC avanza módulo 16 durante la búsqueda; un salto tomado sobrescribe ese avance.

### ESTADOS Y MICROOPERACIONES

Se supone una interfaz de memoria que completa la lectura o escritura durante un estado; un incremento independiente de PC permite combinarlo con lectura.

| ESTADO | ACCIÓN                        | TRANSICIÓN                   |
|:------ |:----------------------------- |:---------------------------- |
| F0     | `MAR <- PC`                   | F1                           |
| F1     | `MDR <- M[MAR]`, `PC <- PC+1` | F2                           |
| F2     | `IR <- MDR`                   | D                            |
| D      | Decodificar IR                | M0, J, H o error             |
| M0     | `MAR <- IR[3:0]`              | M1 para LDA/ADD, S0 para STA |
| M1     | `MDR <- M[MAR]`               | L para LDA, A para ADD       |
| L      | `ACC <- MDR`                  | F0                           |
| A      | `ACC <- ACC + MDR`            | F0                           |
| S0     | `MDR <- ACC`                  | S1                           |
| S1     | `M[MAR] <- MDR`               | F0                           |
| J      | Si ACC=0, `PC <- IR[3:0]`     | F0                           |
| H      | Parada                        | H                            |

```mermaid
flowchart TD
    F0[MAR recibe PC] --> F1[Leer memoria e incrementar PC]
    F1 --> F2[IR recibe MDR]
    F2 --> D{Opcode}
    D -->|LDA ADD STA| M0[MAR recibe direccion]
    M0 --> E{STA?}
    E -->|Si| S0[MDR recibe ACC]
    S0 --> S1[Escribir memoria]
    S1 --> F0
    E -->|No| M1[Leer operando]
    M1 --> L{LDA?}
    L -->|Si| L0[ACC recibe MDR]
    L -->|No| A0[ACC recibe suma]
    L0 --> F0
    A0 --> F0
    D -->|JZ| J{ACC es cero?}
    J -->|Si| JP[PC recibe direccion]
    JP --> F0
    J -->|No| F0
    D -->|HLT| H[Parada]
    D -->|Otro| X[Error]
```

El diagrama expresa la misma secuencia a nivel conceptual; los nodos de decisión no representan necesariamente ciclos extra. Para JZ, la carga condicional de PC forma parte del estado J de la tabla.

### PROGRAMA DE PRUEBA

| DIRECCIÓN | CONTENIDO HEX | SIGNIFICADO     |
|:--------- |:------------- |:--------------- |
| 0         | `18`          | LDA 8           |
| 1         | `29`          | ADD 9           |
| 2         | `3A`          | STA 10          |
| 3         | `F0`          | HLT             |
| 8         | `05`          | Dato 5          |
| 9         | `07`          | Dato 7          |
| 10        | `00`          | Destino inicial |

Al iniciar PC=0. LDA deja ACC=5, ADD deja ACC=12, STA escribe `0C` en la posición 10 y HLT detiene el ciclo. Tras la búsqueda de HLT, PC vale 4. Este recorrido verifica instrucciones, selección de memoria y actualización del contador.

## VALIDACIÓN

Además de un programa normal, conviene probar saltos tomados/no tomados, valores 0 y 255, opcodes inválidos, estados iniciales, direcciones límite y dependencias de señales. Una simulación funcional correcta no garantiza temporización eléctrica: se deben comprobar también retardos, requisitos de reloj y ausencia de contención.
