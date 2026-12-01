---
aliases: [Addressing modes, effective address]
author: Mindusting
corrected: false
creationDate: 2026-12-01 10:35:01
headerFile: false
modificationDate: 2026-12-01 11:56:49
rating: 
tags: [ComputerArchitecture]
---

# MODOS DE DIRECCIONAMIENTO

> [!seealso]- MIRA TAMBIÉN
> - [Repertorio de instrucciones](instruction_set.md)
> - [Memoria MIPS](../mips/mips_memory.md)

> [!important] CONCEPTOS IMPORTANTES
> - El modo de direccionamiento especifica cómo obtener un operando.
> - Dirección efectiva y valor del operando son cosas diferentes.
> - El direccionamiento relativo e indexado suelen combinar una base y un desplazamiento.

## DEFINICIÓN

El **modo de direccionamiento** es la regla con la que se interpreta el campo de operando de una instrucción. Puede representar una constante, un registro o una dirección que requiere cálculo adicional. La **dirección efectiva (DE)** es la dirección resultante en el modelo arquitectónico del acceso; no tiene por qué coincidir con una dirección física si existe traducción de memoria.

Usaremos `M[a]` para el contenido de memoria en la dirección a y `R[r]` para el contenido del registro r. Los ejemplos emplean una notación ficticia para distinguir modos, ya que cada ISA tiene su propia sintaxis.

## IMPLÍCITO

El opcode determina el operando sin un campo de dirección explícito. Por ejemplo, `CLR` en una arquitectura donde la instrucción siempre actúa sobre el acumulador, o `ADD` en una máquina de pila. La instrucción es corta, pero tiene menos libertad de elección.

## INMEDIATO

El campo contiene el propio operando, no su dirección. `ADD R0,#7` suma 7 al registro. No se debe leer memoria en la dirección 7 para obtener ese valor. Su rango depende del tamaño del campo y de la extensión aplicada.

## DIRECTO (ABSOLUTO)

El campo especifica la ubicación del operando. En registro directo se utiliza `R[r]`; en memoria directa, `DE=A` y se utiliza `M[A]`. Algunos textos agrupan ambas formas bajo direccionamiento directo, aunque sus costes de acceso son diferentes.

## INDIRECTO

El campo señala una posición que contiene la dirección del operando. Puede ser indirecto por registro ($DE=R[r]$) o por memoria ($DE=M[A]$). En este último caso, obtener el dato requiere leer primero el puntero y luego la posición apuntada.

## RELATIVO

La dirección se calcula sumando un desplazamiento a un registro base. Es frecuente utilizar el PC en bifurcaciones o un registro general para acceder a estructuras. Si la base es el PC, debe definirse qué valor del PC utiliza la ISA (por ejemplo PC+4 en el branch clásico MIPS).

## INDEXADO

El campo base y un registro índice permiten localizar elementos sucesivos de una estructura. En una memoria direccionada por bytes:

$$DE=base+indice\times tamano\_elemento$$

No todas las ISA multiplican automáticamente el índice. En MIPS clásico se puede calcular el desplazamiento en otra instrucción y después utilizar base más inmediato.

## COMPARACIÓN

> [!example] EJEMPLO
> Supongamos `R1=100`, `R2=4`, `M[100]=200`, `M[200]=35`, `M[104]=17`. Se quiere obtener un dato según cada modo.
> 
> | MODO                   | EXPRESIÓN  | RESULTADO |
> |:---------------------- |:---------- |:--------- |
> | Inmediato              | `#100`     | 100       |
> | Registro directo       | `R1`       | 100       |
> | Memoria directa        | `[100]`    | 200       |
> | Indirecto por registro | `[R1]`     | 200       |
> | Indirecto por memoria  | `[[100]]`  | 35        |
> | Base + desplazamiento  | `[R1+4]`   | 17        |
> | Indexado (escala 1)    | `[100+R2]` | 17        |

Aunque dos modos produzcan el mismo valor en el ejemplo, la codificación y el origen de la dirección pueden ser distintos. El direccionamiento indirecto permite acceder a estructuras mediante punteros; el relativo permite usar desplazamientos pequeños en lugar de direcciones completas.

## NOTAS

- Un campo de operando no siempre contiene una dirección.
- Los accesos a registros no son accesos a memoria principal.
- El acceso a memoria necesario para buscar la propia instrucción es independiente de los accesos requeridos para obtener sus operandos.
