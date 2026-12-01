---
aliases: [MIPS immediate operands]
author: Mindusting
corrected: false
creationDate: 2026-12-01 10:35:01
headerFile: false
modificationDate: 2026-12-01 11:03:28
rating: 
tags: [ComputerArchitecture]
---

# INMEDIATOS Y TRANSFERENCIAS ENTRE REGISTROS MIPS

> [!seealso]- MIRA TAMBIÉN
> - [Formatos MIPS](mips_instruction_formats.md)
> - [Operaciones](mips_arithmetic_logic.md)

> [!important] CONCEPTOS IMPORTANTES
> - Un inmediato está codificado en la propia instrucción.
> - Los inmediatos aritméticos y lógicos no siempre se extienden de la misma forma.
> - li y la son pseudoinstrucciones que pueden requerir varias instrucciones reales.

## DEFINICIÓN

Un **inmediato** es un valor constante incluido en una instrucción. En el formato I clásico ocupa 16 bits. Para operar sobre registros de 32 bits, la CPU extiende ese campo a 32 bits.

## EXTENSIÓN DE SIGNO Y CON CEROS

```text
Inmediato:           FFFF
Extension de signo:  FFFFFFFF
Extension con ceros: 0000FFFF
```

`addi`, `addiu`, `slti`, los desplazamientos de `lw` y `sw` y otros campos relativos utilizan extensión de signo. `andi`, `ori` y `xori` utilizan extensión con ceros. El rango de un inmediato de 16 bits interpretado con signo es de -32768 a 32767.

> [!example] EJEMPLO
> 
> ```asm
> addi $t0, $zero, -1     # 0xFFFFFFFF
> ori  $t1, $zero, 0xFFFF # 0x0000FFFF
> ```
> Los campos inmediatos contienen los mismos 16 bits; el resultado es distinto debido a la extensión que requiere cada instrucción.

## CARGA DE CONSTANTES

`lui rt, imm` (*load upper immediate*) coloca el inmediato en los 16 bits altos y pone a cero los 16 bajos. Si se combina con `ori`, se puede formar cualquier patrón de 32 bits.

> [!example] EJEMPLO
> 
> ```asm
> lui $t0, 0x1234        # 0x12340000
> ori $t0, $t0, 0xABCD   # 0x1234ABCD
> ```
> `li $t0, 0x1234ABCD` permite expresar la misma intención sin escribir manualmente la expansión.

`li` puede convertirse en una sola instrucción si el valor cabe en un inmediato adecuado, o en varias si no. `la` carga una dirección simbólica, que el ensamblador y el enlazador resuelven según la ubicación de los datos.

## TRANSFERENCIA ENTRE REGISTROS

`move $t1, $v0` copia un valor de retorno a un temporal. No mueve físicamente el dato fuera de `$v0`: ambos registros pasan a contener el mismo patrón de bits. Resulta útil si una siguiente llamada va a sobrescribir `$v0`, aunque una función posterior también puede modificar `$t1` según la convención.

`mfhi`, `mflo`, `mthi` y `mtlo` permiten intercambiar valores con HI y LO en el modelo clásico.

## NOTAS

No confundir cargar una constante (`li`), cargar una dirección (`la`) y leer el contenido de una posición (`lw`). La dirección de una variable no es su valor.
