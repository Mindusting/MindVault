---
aliases: [MIPS instruction formats R I J]
author: Mindusting
corrected: false
creationDate: 2026-12-01 10:35:01
headerFile: false
modificationDate: 2026-12-01 11:03:50
rating: 
tags: [ComputerArchitecture]
---

# FORMATOS DE INSTRUCCIÓN MIPS

> [!seealso]- MIRA TAMBIÉN
> - [MIPS](mips.md)
> - [Registros](mips_registers.md)
> - [Repertorio de instrucciones](../cpu/instruction_set.md)

> [!important] CONCEPTOS IMPORTANTES
> - Los formatos R, I y J clásicos ocupan 32 bits.
> - El código de operación identifica el tipo de operación; en formato R suele intervenir funct.
> - El orden de operandos del ensamblador no coincide necesariamente con el orden de campos binarios.

## DEFINICIÓN

Una instrucción máquina es una secuencia de bits que el procesador interpreta según su ISA. MIPS32 clásico utiliza tres formatos principales. Los nombres de campos indican su función habitual, aunque algunas instrucciones reutilizan campos de forma específica.

## TIPO R (REGISTRO)

%%

```text
 31   26 25  21 20  16 15  11 10   6 5     0
+-------+------+------+------+------+-------+
| op    | rs   | rt   | rd   |shamt | funct |
| 6     | 5    | 5    | 5    | 5    | 6     |
+-------+------+------+------+------+-------+
```

%%

```mermaid
---
config:
    packet:
        showBits: true
        bitOrder: descending
        bitsPerRow: 32
---
packet
+6: "funct (6)"
+5: "shamt (5)"
+5: "rd (5)"
+5: "rt (5)"
+5: "rs (5)"
+6: "op (6)"
```

- `op`: código de operación (0 para muchas instrucciones SPECIAL).
- `rs`, `rt`: registros fuente en operaciones como `add`.
- `rd`: registro de destino.
- `shamt`: desplazamiento inmediato en instrucciones como `sll`.
- `funct`: selecciona la función dentro del grupo.

> [!example] EJEMPLO
> Codificar `add $t0, $t1, $t2`.
> - op=0, rs=9, rt=10, rd=8, shamt=0, funct=32.
> ```text
> 000000 01001 01010 01000 00000 100000
> 0000 0001 0010 1010 0100 0000 0010 0000
> 0x012A4020
> ```
> Aunque `$t0` aparece primero en ensamblador, rd ocupa el tercer campo de registro del formato binario.

## TIPO I (INMEDIATO)

%%

```text
 31   26 25  21 20  16 15                 0
+-------+------+------+-------------------+
| op    | rs   | rt   | inmediato         |
| 6     | 5    | 5    | 16                |
+-------+------+------+-------------------+
```

%%

```mermaid
---
config:
    packet:
        showBits: true
        bitOrder: descending
        bitsPerRow: 32
---
packet
+16: "inmediato (16)"
+5: "rt (5)"
+5: "rs (5)"
+6: "op (6)"
```

Se emplea en operaciones inmediatas, cargas, almacenamientos y bifurcaciones condicionales. `rt` puede ser destino (addi, lw), fuente (sw) u operando de comparación (beq).

> [!example] EJEMPLO
> `addi $t0, $t1, -3` tiene op=8, rs=9, rt=8, inmediato=`0xFFFD` (complemento a dos de 16 bits).
> ```text
> 001000 01001 01000 1111111111111101
> 0x2128FFFD
> ```

## TIPO J (SALTO)

%%

```text
 31   26 25                              0
+-------+---------------------------------+
| op    | indice de destino               |
| 6     | 26                              |
+-------+---------------------------------+
```

%%

```mermaid
---
config:
    packet:
        showBits: true
        bitOrder: descending
        bitsPerRow: 32
---
packet
+26: "indice de destino (26)"
+6: "op (6)"
```

Se usa en `j` y `jal`. El índice no representa directamente una dirección completa de byte. Se desplaza dos bits y se combina con los bits superiores de PC+4 para formar la dirección efectiva del salto, en el modelo clásico.

> [!example] EJEMPLO
> Si `j` salta a `0x00400020` desde una región compatible, su índice es `0x00100008`; op=2. La palabra resultante es `0x08100008`.

## CODIFICACIÓN Y DECODIFICACIÓN

> [!abstract] COMPOSICIÓN DE FORMATO R
> Para campos sin signo en sus rangos respectivos:
> 
> $$I=(op\ll26)\mathbin{|}(rs\ll21)\mathbin{|}(rt\ll16)\mathbin{|}(rd\ll11)\mathbin{|}(shamt\ll6)\mathbin{|}funct$$
> 
> Aquí `<<` representa desplazamiento a la izquierda y `|` OR bit a bit. Para extraer un campo se desplaza a la derecha y se aplica una máscara de su ancho.

En C, el campo rs de una palabra `uint32_t instruction` se obtiene mediante `(instruction >> 21) & 0x1F`. El campo inmediato se obtiene mediante `instruction & 0xFFFF`; la extensión de signo se realiza cuando corresponda a la instrucción.

## NOTAS

Las pseudoinstrucciones pueden expandirse a más de una instrucción máquina. Por ejemplo, `li` con una constante de 32 bits puede generar `lui` y `ori`. Los formatos anteriores se aplican a las instrucciones reales generadas, no a la pseudoinstrucción como unidad textual.
