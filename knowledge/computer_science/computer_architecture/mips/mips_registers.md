---
aliases: [MIPS registers]
author: Mindusting
corrected: false
creationDate: 2026-12-01 10:35:01
headerFile: false
modificationDate: 2026-12-01 11:07:37
rating: 
tags: [ComputerArchitecture]
---

# REGISTROS DE MIPS

> [!seealso]- MIRA TAMBIÉN
> - [MIPS](mips.md)
> - [Registros de CPU](../cpu_components.md)
> - [Subprogramas](mips_control_flow.md)

> [!important] CONCEPTOS IMPORTANTES
> - MIPS32 clásico dispone de 32 registros de propósito general de 32 bits.
> - `$zero` siempre contiene cero.
> - Los nombres simbólicos de registros reflejan convenciones de uso, no restricciones aritméticas generales.

## DEFINICIÓN

Un **registro** es una posición de almacenamiento interna al procesador. El repertorio MIPS32 clásico identifica 32 registros enteros mediante un campo de 5 bits ($2^5=32$). Cada registro almacena 32 bits; el significado con o sin signo depende de la operación.

## REGISTROS DE PROPÓSITO GENERAL

| NÚMERO | NOMBRE        | USO CONVENCIONAL                               |
|:------ |:------------- |:---------------------------------------------- |
| 0      | `$zero`       | Constante cero; las escrituras no lo modifican |
| 1      | `$at`         | Temporal reservado al ensamblador              |
| 2-3    | `$v0-$v1`     | Valores devueltos por funciones                |
| 4-7    | `$a0-$a3`     | Argumentos                                     |
| 8-15   | `$t0-$t7`     | Temporales                                     |
| 16-23  | `$s0-$s7`     | Registros preservados por la función llamada   |
| 24-25  | `$t8-$t9`     | Temporales adicionales                         |
| 26-27  | `$k0-$k1`     | Reservados al núcleo del sistema               |
| 28     | `$gp`         | Puntero global                                 |
| 29     | `$sp`         | Puntero de pila                                |
| 30     | `$fp` / `$s8` | Puntero de marco o registro preservado         |
| 31     | `$ra`         | Dirección de retorno                           |

Por ejemplo, `$t0` y `$8` se refieren al mismo registro. La nomenclatura facilita seguir convenciones y evitar que funciones independientes sobrescriban valores necesarios.

## OTROS REGISTROS

- **PC:** contador de programa. En MIPS32 clásico, una instrucción ordinaria ocupa 4 bytes, por lo que la secuencia normal avanza de 4 en 4.
- **HI y LO:** contienen las mitades alta y baja del producto de determinadas instrucciones clásicas; en división almacenan resto y cociente, respectivamente.
- **Registros de coma flotante:** el coprocesador CP1 proporciona 32 registros arquitectónicos de punto flotante; su organización y ancho efectivo dependen del modo y variante. En el modelo didáctico de 32 bits, un valor simple utiliza un registro y un doble puede utilizar un par.

## CONVENCIÓN DE LLAMADA

Los registros temporales `$t0-$t9` pueden ser modificados por la función llamada. Si el llamador necesita su valor después, debe preservarlo. Los registros `$s0-$s7` deben quedar con el valor que tenían al entrar en la función, de modo que quien los modifica tiene que guardarlos y restaurarlos. Los registros de argumentos y retorno también pueden cambiar entre llamadas.

> [!example] EJEMPLO
> 
> ```asm
> addi $t0, $zero, 10
> addi $t1, $zero, 20
> add  $s0, $t0, $t1
> ```
> El resultado 30 se encuentra en `$s0`. Los nombres de los registros no cambian cómo suma la ALU; son las convenciones del programa las que determinan cuándo es seguro modificar cada uno.

> [!note] NOTA
> No se debe utilizar `$at` como registro temporal ordinario cuando se permiten pseudoinstrucciones, porque el ensamblador puede emplearlo para expandirlas.
