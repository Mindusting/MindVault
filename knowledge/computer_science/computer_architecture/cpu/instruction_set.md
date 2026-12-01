---
aliases: [Instruction set architecture, ISA]
author: Mindusting
corrected: false
creationDate: 2026-12-01 10:35:01
headerFile: false
modificationDate: 2026-12-01 11:58:58
rating: 
tags: [ComputerArchitecture]
---

# REPERTORIO Y FORMATO DE INSTRUCCIONES

> [!seealso]- MIRA TAMBIÉN
> - [Organización de la CPU](cpu.md)
> - [Modos de direccionamiento](addressing_modes.md)
> - [Formatos MIPS](../mips/mips_instruction_formats.md)

> [!important] CONCEPTOS IMPORTANTES
> - La ISA define el comportamiento de las instrucciones visible al programador.
> - El número de campos de operando afecta al tamaño y a la cantidad de instrucciones necesarias.
> - El código de operación y los campos de dirección no tienen por qué ocupar lo mismo en todas las instrucciones.

## DEFINICIÓN

El **repertorio de instrucciones** es el conjunto de operaciones máquina que un procesador puede interpretar. La **ISA** (*Instruction Set Architecture*) abarca además los registros visibles, los tipos de datos, los modos de direccionamiento, el modelo de memoria y los efectos arquitectónicos que debe respetar una implementación.

Una microarquitectura puede realizar las mismas instrucciones con circuitos, etapas o microprogramas distintos sin cambiar su significado para el programa.

## FORMATO DE UNA INSTRUCCIÓN

Una instrucción se representa mediante una palabra o secuencia de palabras con campos binarios. Puede contener:

- Código de operación (opcode): acción que debe realizarse.
- Campos de operandos o direcciones: origen de los datos y destino del resultado.
- Modo de direccionamiento: interpretación de un campo, a veces implícito en el opcode.
- Información adicional: tamaño del dato, condición, función, inmediato, etc.

> [!abstract] ANCHO DE CAMPOS
> Si un campo debe distinguir $N$ opciones, su ancho mínimo es $\lceil\log_2N\rceil$ bits. Si un opcode fijo ocupa $k$ bits, hay como máximo $2^k$ patrones de opcode.
> Este cálculo supone codificación directa de opciones, sin campos de extensión.

> [!example] EJEMPLO
> Se necesitan 1100 operaciones y 32 registros de propósito general. En una instrucción fija de 32 bits con dos campos de registro:
> - Opcode: 11 bits, porque $2^{10}<1100\leq2^{11}$.
> - Registros: 5 bits cada uno.
> - Restan $32-11-5-5=11$ bits para otros campos.
> El significado de los 11 bits restantes depende de la ISA propuesta.

## NÚMERO DE DIRECCIONES EXPLÍCITAS

Las direcciones pueden identificar registros o posiciones de memoria. El número de direcciones se refiere a los operandos especificados explícitamente, no al número de accesos físicos al bus.

| FORMATO | EJEMPLO DIDÁCTICO | ACCIÓN                                               |
|:------- |:----------------- |:---------------------------------------------------- |
| Tres    | `ADD C,A,B`       | C <- A + B                                           |
| Dos     | `ADD C,B`         | C <- C + B                                           |
| Una     | `ADD B`           | ACC <- ACC + B                                       |
| Cero    | `ADD`             | Extrae dos operandos de la pila y apila el resultado |

### COMPARACIÓN MEDIANTE UN EJEMPLO

Para calcular $X=(A+B)\times(C-D)$, se usan sintaxis ficticias, no correspondientes a una ISA real. En tres direcciones se necesitan tres instrucciones aritméticas:

```text
ADD T1,A,B
SUB T2,C,D
MUL X,T1,T2
```

En dos direcciones se debe copiar un operando si se quiere conservarlo:

```text
MOV T1,A
ADD T1,B
MOV T2,C
SUB T2,D
MUL T1,T2
MOV X,T1
```

En una dirección, con acumulador implícito:

```text
LOAD A
ADD B
STORE T
LOAD C
SUB D
MUL T
STORE X
```

En una máquina de pila, las operaciones aritméticas no necesitan direcciones explícitas:

```text
PUSH A
PUSH B
ADD
PUSH C
PUSH D
SUB
MUL
POP X
```

Para `SUB`, el valor extraído primero es el segundo operando: C-D. Las instrucciones de carga y almacenamiento pueden necesitar campos de dirección incluso en una máquina de pila. El tamaño total y el rendimiento dependen de la codificación, las operaciones de memoria y la implementación; menos instrucciones no implica automáticamente menor tiempo de ejecución.

## COMPROMISOS DE DISEÑO

Una ISA puede utilizar instrucciones de tamaño fijo o variable, formatos diferentes y operandos implícitos. Los campos grandes permiten representar más registros, direcciones o constantes, pero ocupan espacio. Los formatos cortos mejoran densidad de código a costa de flexibilidad o instrucciones adicionales.

RISC suele favorecer instrucciones regulares y una organización load/store; CISC admite repertorios con instrucciones y formatos más complejos. Son tendencias de diseño, no leyes sobre velocidad. También pueden existir procesadores especializados sin una ALU general, donde las acciones visibles consisten principalmente en transferencias o funciones específicas.
