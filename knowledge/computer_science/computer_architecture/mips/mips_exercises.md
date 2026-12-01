---
aliases: [MIPS exercises]
author: Mindusting
corrected: false
creationDate: 2026-12-01 10:35:01
headerFile: false
modificationDate: 2026-12-01 11:02:48
rating: 
tags: [ComputerArchitecture]
---

# EJERCICIOS DE ENSAMBLADOR MIPS

> [!seealso]- MIRA TAMBIÉN
> - [MIPS](mips.md)
> - [Formatos](mips_instruction_formats.md)
> - [Programación](mips_programming.md)

## REGISTROS Y CODIFICACIÓN

> [!question] EJERCICIO 1
> Codifica `sub $s0,$s1,$s2` en hexadecimal. Usa op=0 y funct=34.

> [!success]- SOLUCIÓN
> rs=17, rt=18, rd=16, shamt=0. Binario: `000000 10001 10010 10000 00000 100010`. Hexadecimal: `0x02328022`.

> [!question] EJERCICIO 2
> ¿Qué contienen `$t0` y `$t1` después de `addi $t0,$zero,-2` y `andi $t1,$t0,0xFF`?

> [!success]- SOLUCIÓN
> `$t0=0xFFFFFFFE`, `$t1=0x000000FE` (254). AND con la máscara conserva los 8 bits inferiores.

> [!question] EJERCICIO 3
> Carga la constante `0x89ABCDEF` sin usar `li`.

> [!success]- SOLUCIÓN
> 
> ```asm
> lui $t0, 0x89AB
> ori $t0, $t0, 0xCDEF
> ```

## OPERACIONES

> [!question] EJERCICIO 4
> Traduce `a = (b - c) * d` con b, c y d en `$s1-$s3` y a en `$s0`. Conserva los 32 bits bajos.

> [!success]- SOLUCIÓN
> 
> ```asm
> subu $t0, $s1, $s2
> mult $t0, $s3
> mflo $s0
> ```
> Para b=12, c=5 y d=3, el resultado es 21.

> [!question] EJERCICIO 5
> Implementa una comparación que deje 1 en `$s0` si `$t0 >= $t1` con signo, o 0 en otro caso, usando instrucciones reales.

> [!success]- SOLUCIÓN
> 
> ```asm
> slt  $s0, $t0, $t1
> xori $s0, $s0, 1
> ```
> Primero calcula la condición contraria (menor); después invierte el único bit significativo.

## MEMORIA Y CONTROL

> [!question] EJERCICIO 6
> `$s0=0x10010000`. Calcula la dirección efectiva de `lw $t0,20($s0)` y el índice si es un array de palabras.

> [!success]- SOLUCIÓN
> 20 decimal = `0x14`, dirección `0x10010014`, índice $20/4=5$. Está alineada a 4 bytes.

> [!question] EJERCICIO 7
> Una bifurcación en `0x00400020` salta a `0x00400010`. Calcula su inmediato.

> [!success]- SOLUCIÓN
> PC+4=`0x00400024`, diferencia -20 bytes, inmediato -5 = `0xFFFB`.

> [!question] EJERCICIO 8
> Suma un array de cinco enteros e imprime su resultado en MARS.

> [!success]- SOLUCIÓN
> 
> ```asm
> .data
> values: .word 2, 4, -1, 7, 3
> .text
> .globl main
> main:
>     la   $t0, values
>     li   $t1, 5
>     li   $t2, 0
> loop:
>     beq  $t1, $zero, end
>     nop
>     lw   $t3, 0($t0)
>     addu $t2, $t2, $t3
>     addiu $t0, $t0, 4
>     addiu $t1, $t1, -1
>     j    loop
>     nop
> end:
>     move $a0, $t2
>     li   $v0, 1
>     syscall
>     li   $v0, 10
>     syscall
> ```
> Resultado esperado: 15. `$t0` avanza por las direcciones y `$t1` disminuye hasta cero. El código supone que el tamaño indicado coincide con el array.

> [!question] EJERCICIO 9
> Escribe una función que devuelva el mayor de dos enteros con signo en `$v0`, recibidos en `$a0` y `$a1`.

> [!success]- SOLUCIÓN
> 
> ```asm
> max:
>     slt $t0, $a0, $a1
>     bne $t0, $zero, second
>     nop
>     move $v0, $a0
>     jr $ra
>     nop
> second:
>     move $v0, $a1
>     jr $ra
>     nop
> ```
> No llama a otras funciones ni modifica registros preservados, por lo que en este modelo no necesita un marco de pila propio.

## PRÁCTICA CON TIPOS DE DATOS

> [!question] EJERCICIO 10
> Declara cuatro medias palabras de valores 5, 7, 8 y 3. Carga los elementos en `$s0-$s3`. Repite la operación conceptualmente para palabras de 32 bits.

> [!success]- SOLUCIÓN
> 
> ```asm
> .data
> values: .half 5, 7, 8, 3
> .text
> la $t0, values
> lh $s0, 0($t0)
> lh $s1, 2($t0)
> lh $s2, 4($t0)
> lh $s3, 6($t0)
> li $v0, 10
> syscall
> ```
> Si se utiliza `.word -3, 5, -1, -4`, se debe emplear `lw` con desplazamientos 0, 4, 8 y 12. Los negativos se cargan con su patrón de complemento a dos.

> [!question] EJERCICIO 11
> Copia un vector de cinco bytes a otro búfer de cinco bytes reservado con `.space`.

> [!success]- SOLUCIÓN
> 
> ```asm
> .data
> source: .byte 2, 25, 14, -7, 4
> target: .space 5
> .text
> la $t0, source
> la $t1, target
> li $t2, 5
> copy:
>     beq $t2, $zero, done
>     nop
>     lbu $t3, 0($t0)
>     sb $t3, 0($t1)
>     addiu $t0, $t0, 1
>     addiu $t1, $t1, 1
>     addiu $t2, $t2, -1
>     j copy
>     nop
> done:
>     li $v0, 10
>     syscall
> ```
> La copia conserva todos los patrones de bits, incluido `0xF9` (-7 como entero con signo de 8 bits). `lbu` evita extensión de signo; `sb` conserva solo los ocho bits bajos.

> [!question] EJERCICIO 12
> Imprime los elementos de índice impar (1 y 3, empezando en 0) de un vector de medias palabras `10, 20, 50, 30`, separados por una coma. ¿Cómo cambiarías el código para índices pares de un vector de palabras?

> [!success]- SOLUCIÓN
> 
> ```asm
> .data
> values: .half 10, 20, 50, 30
> .text
> la $t0, values
> lh $a0, 2($t0)
> li $v0, 1
> syscall
> li $a0, 44
> li $v0, 11
> syscall
> lh $a0, 6($t0)
> li $v0, 1
> syscall
> li $v0, 10
> syscall
> ```
> Salida: `20,30`. Para `.word -1, -1, -3, -4`, índices 0 y 2, se utiliza `lw` con desplazamientos 0 y 8; la salida sería `-1,-3`. Los índices empiezan en cero; si se cuenta la primera posición como 1, cambia qué posiciones se denominan pares e impares.

> [!question] EJERCICIO 13
> Guarda en memoria el resultado de sumar 53 y -14. Reserva una palabra con `.space`.

> [!success]- SOLUCIÓN
> 
> ```asm
> .data
> .align 2
> result: .space 4
> .text
> li $t0, 53
> li $t1, -14
> add $t2, $t0, $t1
> la $t3, result
> sw $t2, 0($t3)
> li $v0, 10
> syscall
> ```
> El resultado es 39 (`0x00000027`). `.space` reserva bytes, no registros. `.align 2` alinea el espacio a cuatro bytes.

> [!question] EJERCICIO 14
> Calcula $f=(g+h)-(i+j)$ usando variables en memoria y actualiza f. Supón g=12, h=5, i=4 y j=3.

> [!success]- SOLUCIÓN
> 
> ```asm
> .data
> g: .word 12
> h: .word 5
> i: .word 4
> j_value: .word 3
> f: .word 0
> .text
> lw $t0, g
> lw $t1, h
> lw $t2, i
> lw $t3, j_value
> add $t0, $t0, $t1
> add $t2, $t2, $t3
> sub $t4, $t0, $t2
> sw $t4, f
> li $v0, 10
> syscall
> ```
> Resultado esperado: 10. Las formas `lw` y `sw` con etiqueta son formas extendidas del ensamblador MARS, que resuelve las direcciones. Las operaciones aritméticas se realizan sobre registros, no sobre las variables directamente.
