---
aliases: [MIPS branches, jumps, procedure calls]
author: Mindusting
corrected: false
creationDate: 2026-12-01 10:35:01
headerFile: false
modificationDate: 2026-12-01 11:01:22
rating: 
tags: [ComputerArchitecture]
---

# BIFURCACIONES, SALTOS Y SUBPROGRAMAS MIPS

> [!seealso]- MIRA TAMBIÉN
> - [MIPS](mips.md)
> - [Formatos](mips_instruction_formats.md)
> - [Comparaciones](mips_arithmetic_logic.md)

> [!important] CONCEPTOS IMPORTANTES
> - Las bifurcaciones clásicas tienen desplazamiento relativo de 16 bits con signo.
> - j y jal codifican un índice de 26 bits; jr usa una dirección en registro.
> - jal guarda la dirección de retorno; una función que realiza otra llamada debe protegerla si la necesita.

## BIFURCACIONES CONDICIONALES

Una bifurcación cambia el flujo del programa si se cumple una condición. En MIPS clásico `beq` compara igualdad y `bne` desigualdad entre registros. Otras instrucciones comparan un registro con cero.

| INSTRUCCIÓN            | CONDICIÓN                 |
|:---------------------- |:------------------------- |
| `beq rs, rt, etiqueta` | rs igual a rt             |
| `bne rs, rt, etiqueta` | rs distinto de rt         |
| `bgez rs, etiqueta`    | rs mayor o igual que cero |
| `bgtz rs, etiqueta`    | rs mayor que cero         |
| `blez rs, etiqueta`    | rs menor o igual que cero |
| `bltz rs, etiqueta`    | rs menor que cero         |

Las formas como `blt`, `bge`, `bgt` y `ble` entre dos registros son normalmente pseudoinstrucciones en MARS. Por ejemplo, `blt $t0,$t1,menor` puede expandirse a `slt $at,$t0,$t1` seguido de `bne $at,$zero,menor`.

> [!abstract] DESTINO DE BRANCH CLÁSICO
> 
> $$D=PC+4+4\times\operatorname{SignExt}(imm_{16})$$
> 
> $$imm_{16}=\frac{D-(PC+4)}{4}$$
> 
> Rango: desde -32768 hasta +32767 instrucciones respecto a PC+4; en bytes, desde -131072 hasta +131068. La instrucción de destino debe estar alineada.

> [!example] EJEMPLO
> Una bifurcación situada en `0x00400010` apunta a `0x00400000`.
> La base es `0x00400014`; la diferencia es -20 bytes. El inmediato es -5, codificado como `0xFFFB`.

`beqz rs, etiqueta` y `bnez rs, etiqueta` son abreviaturas de comparación con `$zero`. La pseudoinstrucción `b etiqueta` se puede implementar con `beq $zero, $zero, etiqueta`, cuya condición siempre se cumple.

## SALTOS INCONDICIONALES

| INSTRUCCIÓN    | ACCIÓN                                                |
|:-------------- |:----------------------------------------------------- |
| `j etiqueta`   | Salto a dirección pseudo-directa                      |
| `jal etiqueta` | Salto y enlace (guarda dirección de retorno en `$ra`) |
| `jr rs`        | Salto a la dirección del registro rs                  |
| `jalr rd, rs`  | Salto por registro y enlace en rd                     |

En el formato J clásico:

$$D=((PC+4)\mathbin{\&}\mathtt{0xF0000000})\mathbin{|}(indice\ll2)$$

Los 26 bits se desplazan dos posiciones y los 4 bits altos proceden de PC+4. Por eso un `j` no representa cualquier dirección de 32 bits: alcanza destinos alineados dentro de una región de 256 MiB determinada por esos bits altos. `jr` puede usar una dirección completa de un registro.

## RANURA DE RETARDO (DELAY SLOT)

En el MIPS clásico con saltos retardados, la instrucción inmediatamente posterior al salto o bifurcación ordinaria se ejecuta antes de que el flujo alcance el destino. `jal` clásico enlaza con PC+8. En MARS, cuando se desactivan los saltos retardados, no se ejecuta esa ranura como parte de un salto tomado y el enlace simulado corresponde a la siguiente instrucción. Los ejemplos colocan `nop` después de los saltos para funcionar con ambos modos, salvo que se indique lo contrario.

## BUCLES

> [!example] EJEMPLO
> Sumar los enteros del 1 al 5.
> ```asm
> li   $t0, 1
> li   $t1, 6
> li   $s0, 0
> loop:
>     beq  $t0, $t1, end
>     nop
>     addu $s0, $s0, $t0
>     addi $t0, $t0, 1
>     j    loop
>     nop
> end:
> ```
> Al finalizar `$s0=15`. La comparación se realiza antes del cuerpo; el valor 6 actúa como límite excluido.

## SUBPROGRAMAS Y PILA

Una función hoja que suma dos argumentos y devuelve el resultado:

```asm
sum:
    addu $v0, $a0, $a1
    jr   $ra
    nop
```

Una función que necesita conservar `$ra` y `$s0` mientras llama a otra:

```asm
function:
    addiu $sp, $sp, -8
    sw    $ra, 4($sp)
    sw    $s0, 0($sp)
    move  $s0, $a0
    jal   sum
    nop
    addu  $v0, $v0, $s0
    lw    $s0, 0($sp)
    lw    $ra, 4($sp)
    addiu $sp, $sp, 8
    jr    $ra
    nop
```

Este ejemplo muestra el guardado mínimo didáctico, no un marco de pila completo de una ABI concreta. La pila crece hacia direcciones menores; al reservar 8 bytes se decrementa `$sp`. Se restaura en orden antes de retornar. La convención concreta puede exigir espacio adicional para argumentos y alineamiento.
