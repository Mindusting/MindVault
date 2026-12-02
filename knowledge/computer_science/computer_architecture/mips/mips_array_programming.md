---
aliases: [Arrays en MIPS, MIPS assembly arrays]
author: Mindusting
corrected: false
creationDate: 2026-12-02 04:27:00
headerFile: false
modificationDate: 2026-12-02 01:09:29
rating:
tags: [ComputerArchitecture]
---

# PROGRAMACIÓN DE VECTORES EN MIPS

> [!seealso]- MIRA TAMBIÉN
> - [Carga y almacenamiento](mips_memory.md)
> - [Bifurcaciones y saltos](mips_control_flow.md)
> - [Directivas y llamadas al sistema](mips_programming.md)
> - [Ejercicios](mips_exercises.md)

> [!important] CONCEPTOS IMPORTANTES
> - Las direcciones de MIPS son direcciones de byte.
> - El índice de un vector no es necesariamente su desplazamiento en bytes.
> - `lb`, `lh` y `lw` cargan cantidades distintas de memoria.
> - Copiar un dato entre dos zonas de memoria normalmente requiere cargarlo en un registro y almacenarlo después.

## DEFINICIÓN

Un **vector** o array es una secuencia de elementos del mismo tipo situados consecutivamente en memoria. El ensamblador no comprueba de forma automática que un índice pertenezca al vector. El programa debe conocer el tamaño de cada elemento y controlar sus límites.

> [!abstract] DIRECCIÓN DE UN ELEMENTO
> 
> $$a_i=a_0+i\cdot s$$
> 
> - $a_i$: dirección de byte del elemento i (índices empezando en 0).
> - $a_0$: dirección de inicio del vector.
> - $s$: tamaño en bytes de un elemento.

| DIRECTIVA | BYTES POR ELEMENTO | CARGA CON SIGNO | ALMACENAMIENTO |
|:--------- |:------------------:|:---------------:|:--------------:|
| `.byte`   |         1          |      `lb`       |      `sb`      |
| `.half`   |         2          |      `lh`       |      `sh`      |
| `.word`   |         4          |      `lw`       |      `sw`      |

Las instrucciones `lbu` y `lhu` extienden con ceros en lugar de copiar el signo. Una palabra completa ocupa los 32 bits del registro, por lo que `lw` no requiere esa distinción en MIPS32.

## CARGA DE ELEMENTOS EN REGISTROS

> [!example] EJEMPLO
> 
> ```asm
> .data
> .align 1
> numbers: .half 5, -7, 8, 3
>
> .text
> .globl main
> main:
>     la $t0, numbers
>     lh $s0, 0($t0)
>     lh $s1, 2($t0)
>     lh $s2, 4($t0)
>     lh $s3, 6($t0)
>     li $v0, 10
>     syscall
> ```
> Después de las cargas, los registros contienen 5, -7, 8 y 3. `$t0` contiene una dirección, no el primer elemento. El desplazamiento avanza dos bytes porque se trata de medias palabras. Si se usase `.word`, habría que utilizar `lw` y los desplazamientos 0, 4, 8 y 12.

## RECORRER SOLO LOS ÍNDICES IMPARES

Imprimir los elementos de índice 1 y 3, no los elementos cuyo valor sea impar. Es una diferencia importante: si se usa una numeración de posiciones que comienza en 1, las posiciones impares corresponden a los índices 0 y 2.

> [!example] EJEMPLO
> 
> ```asm
> .data
> .align 2
> numbers: .word 10, 20, -50, 30
> separator: .asciiz ", "
>
> .text
> .globl main
> main:
>     la $t0, numbers
>     lw $a0, 4($t0)       # index 1
>     li $v0, 1
>     syscall
>
>     la $a0, separator
>     li $v0, 4
>     syscall
>
>     lw $a0, 12($t0)      # index 3
>     li $v0, 1
>     syscall
>
>     li $v0, 10
>     syscall
> ```
> Resultado: `20, 30`. Para imprimir los índices 0 y 2 se usarían los desplazamientos 0 y 8.

## COPIAR UN VECTOR MEDIANTE UN BUCLE

El siguiente programa copia cinco bytes, incluyendo un entero negativo. Se mantiene una dirección de origen, una de destino y un contador de elementos restantes.

```asm
.data
source: .byte 2, 25, 14, -7, 4
dest:   .space 5

.text
.globl main
main:
    la    $t0, source   # source pointer
    la    $t1, dest     # destination pointer
    li    $t2, 5       # elements remaining
copy_loop:
    beq   $t2, $zero, done
    nop
    lb    $t3, 0($t0)
    sb    $t3, 0($t1)
    addiu $t0, $t0, 1
    addiu $t1, $t1, 1
    addiu $t2, $t2, -1
    j     copy_loop
    nop
done:
    li    $v0, 10
    syscall
```

| ITERACIÓN | DATO CARGADO | BYTE ESCRITO (HEX) | RESTANTES |
| ---------:| ------------:|:------------------:| ---------:|
|         1 |            2 |        `02`        |         4 |
|         2 |           25 |        `19`        |         3 |
|         3 |           14 |        `0E`        |         2 |
|         4 |           -7 |        `F9`        |         1 |
|         5 |            4 |        `04`        |         0 |

`lb` extiende el signo de -7 hasta `0xFFFFFFF9`; `sb` guarda únicamente el byte bajo `F9`. También se podría usar `lbu` para una copia literal, porque `sb` conservaría el mismo patrón de ocho bits. La diferencia se aprecia si se realizan operaciones con el registro cargado.

## CALCULAR UNA EXPRESIÓN Y ALMACENAR EL RESULTADO

Para calcular $f=(g+h)-(i+j)$ con valores en memoria:

```asm
.data
.align 2
var_g: .word 10
var_h: .word 7
var_i: .word 4
var_j: .word 2
var_f: .space 4

.text
.globl main
main:
    lw   $t0, var_g
    lw   $t1, var_h
    lw   $t2, var_i
    lw   $t3, var_j
    addu $t4, $t0, $t1
    addu $t5, $t2, $t3
    subu $t6, $t4, $t5
    sw   $t6, var_f
    li   $v0, 10
    syscall
```

La primera suma produce 17, la segunda 6 y la resta 11. El resultado queda almacenado en `var_f`. Las formas `lw registro, etiqueta` y `sw registro, etiqueta` son sintaxis extendida del ensamblador MARS, que puede generar más de una instrucción máquina. `addu` y `subu` conservan los 32 bits bajos sin excepción de desbordamiento con signo.

## EJERCICIOS

> [!question] EJERCICIO 1
> Adapta el bucle de copia a cinco elementos `.half`.

> [!success]- SOLUCIÓN
> Reserva 10 bytes de destino; alinea ambos vectores a dos bytes (`.align 1`); utiliza `lh` y `sh`, e incrementa ambos punteros de dos en dos. El contador sigue disminuyendo de uno en uno porque cuenta elementos, no bytes.

> [!question] EJERCICIO 2
> Un vector de palabras empieza en `0x10010000`. ¿Cuál es la dirección del elemento de índice 5?

> [!success]- SOLUCIÓN
> $5\times4=20=\mathrm{0x14}$ bytes. Dirección: `0x10010014`.
