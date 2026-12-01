---
aliases: [MIPS arithmetic, logic and comparison]
author: Mindusting
corrected: false
creationDate: 2026-12-01 10:35:01
headerFile: false
modificationDate: 2026-12-01 11:00:15
rating: 
tags: [ComputerArchitecture]
---

# OPERACIONES ARITMÉTICO-LÓGICAS MIPS

> [!seealso]- MIRA TAMBIÉN
> - [MIPS](mips.md)
> - [Inmediatos](mips_immediates.md)
> - [ALU](../../binary/arithmetic/alu.md)

> [!important] CONCEPTOS IMPORTANTES
> - En una arquitectura load/store, la ALU opera sobre registros o inmediatos.
> - Las instrucciones con y sin sufijo u pueden diferir en desbordamiento o interpretación del signo.
> - slt escribe un resultado booleano de 0 o 1 en un registro.

## OPERACIONES BÁSICAS

La sintaxis general para dos fuentes y un destino es `operacion rd, rs, rt`. Los nombres indican registros. Para una operación con constante se utiliza su variante inmediata cuando existe.

| INSTRUCCIÓN               | OPERACIÓN                                               |
|:------------------------- |:------------------------------------------------------- |
| `add rd, rs, rt`          | Suma con excepción por desbordamiento con signo         |
| `addu rd, rs, rt`         | Suma módulo $2^{32}$, sin esa excepción                 |
| `sub rd, rs, rt`          | Resta con excepción por desbordamiento con signo        |
| `subu rd, rs, rt`         | Resta módulo $2^{32}$                                   |
| `addi rt, rs, imm`        | Suma inmediato extendido con signo, con excepción       |
| `addiu rt, rs, imm`       | Suma inmediato extendido con signo, sin excepción       |
| `and`, `or`, `xor`, `nor` | Operaciones bit a bit entre registros                   |
| `andi`, `ori`, `xori`     | Operaciones bit a bit con inmediato extendido con ceros |

El sufijo `u` de `addu` no cambia el patrón binario de una suma válida; suprime la excepción por desbordamiento de enteros con signo. `addiu` extiende el signo de su inmediato, a pesar de su nombre.

> [!example] EJEMPLO
> Implementar $a=(b+c)-(d+e)$ con b, c, d, e en `$s1-$s4` y a en `$s0`.
> ```asm
> add $t0, $s1, $s2
> add $t1, $s3, $s4
> sub $s0, $t0, $t1
> ```
> Las operaciones se separan porque cada instrucción básica combina dos operandos. Si b=7, c=3, d=2 y e=4, los temporales contienen 10 y 6; el resultado es 4.

## DESPLAZAMIENTOS

| INSTRUCCIÓN            | DESCRIPCIÓN                                                            |
|:---------------------- |:---------------------------------------------------------------------- |
| `sll rd, rt, shamt`    | Desplazamiento lógico a la izquierda                                   |
| `srl rd, rt, shamt`    | Desplazamiento lógico a la derecha                                     |
| `sra rd, rt, shamt`    | Desplazamiento aritmético a la derecha (replica signo)                 |
| `sllv`, `srlv`, `srav` | Desplazamiento variable, usando los 5 bits bajos de un registro fuente |

> [!example] EJEMPLO
> Si `$t0=0xFFFFFFF8` (-8 con signo): `srl $t1,$t0,1` produce `0x7FFFFFFC`; `sra $t2,$t0,1` produce `0xFFFFFFFC` (-4). Ambos desplazan los mismos bits, pero rellenan de forma diferente.

## MULTIPLICACIÓN Y DIVISIÓN

En el modelo clásico, `mult rs, rt` y `multu rs, rt` generan un producto de 64 bits en HI:LO. `div rs, rt` y `divu rs, rt` generan cociente en LO y resto en HI. Las variantes u interpretan los operandos sin signo. `mflo` y `mfhi` copian el resultado a un registro general. `mthi` y `mtlo` realizan la transferencia inversa.

```asm
addi $t0, $zero, 17
addi $t1, $zero, 5
div  $t0, $t1
mflo $s0              # cociente: 3
mfhi $s1              # resto: 2
```

No se debe depender de un resultado determinado para división por cero ni para casos de división con signo no representable; se deben comprobar antes. En algunas versiones existe `mul rd,rs,rt` que entrega los 32 bits bajos directamente; las formas `rem` y `div` de tres operandos pueden ser pseudoinstrucciones del ensamblador.

## COMPARACIONES

| INSTRUCCIÓN         | RESULTADO                                                        |
|:------------------- |:---------------------------------------------------------------- |
| `slt rd, rs, rt`    | 1 si rs es menor que rt con signo; 0 en otro caso                |
| `sltu rd, rs, rt`   | Igual, interpretando ambos sin signo                             |
| `slti rt, rs, imm`  | Comparación con inmediato extendido con signo                    |
| `sltiu rt, rs, imm` | Comparación sin signo después de extender el signo del inmediato |

> [!example] EJEMPLO
> Para rs=`0xFFFFFFFF` y rt=1, `slt` produce 1 porque -1 es menor que 1. `sltu` produce 0 porque 4294967295 no es menor que 1.

MIPS clásico no necesita un registro general de banderas Z/N/C/V para estas comparaciones: la instrucción escribe un valor booleano o una bifurcación compara directamente. MARS también admite pseudoinstrucciones de comparación que escriben 0 o 1:

| PSEUDOINSTRUCCIÓN | CONDICIÓN PARA ESCRIBIR 1      |
|:----------------- |:------------------------------ |
| `seq`             | Igualdad                       |
| `sne`             | Desigualdad                    |
| `sle` / `sleu`    | Menor o igual, con / sin signo |
| `sge` / `sgeu`    | Mayor o igual, con / sin signo |
| `sgt` / `sgtu`    | Mayor, con / sin signo         |

Se expanden a instrucciones de la ISA; por ejemplo, `sgt rd,rs,rt` puede expresarse como `slt rd,rt,rs`. Para `seq`, puede calcularse XOR de los operandos y comprobar si el resultado sin signo es menor que 1.

## OPERACIONES DERIVADAS

| PSEUDOINSTRUCCIÓN HABITUAL | IDEA DE EXPANSIÓN                                                               |
|:-------------------------- |:------------------------------------------------------------------------------- |
| `move rd, rs`              | `addu rd, rs, $zero`                                                            |
| `not rd, rs`               | `nor rd, rs, $zero`                                                             |
| `negu rd, rs`              | `subu rd, $zero, rs`                                                            |
| `neg rd, rs`               | `sub rd, $zero, rs`                                                             |
| `abs rd, rs`               | Calcular valor absoluto mediante comparación y negación o secuencia equivalente |

La expansión exacta puede variar. El valor absoluto de -2147483648 no se representa como entero positivo de 32 bits con signo.
