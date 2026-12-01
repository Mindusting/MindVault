---
aliases: [Microprogram sequencing]
author: Mindusting
corrected: false
creationDate: 2026-12-01 10:35:01
headerFile: false
modificationDate: 2026-12-02 12:04:43
rating: 
tags: [ComputerArchitecture]
---

# SECUENCIAMIENTO DE MICROPROGRAMAS

> [!seealso]- MIRA TAMBIÉN
> - [Microinstrucciones](microinstructions.md)
> - [Formatos de microinstrucción](microinstruction_formats.md)

> [!important] CONCEPTOS IMPORTANTES
> - El secuenciador calcula la dirección de la siguiente microinstrucción.
> - El secuenciamiento explícito almacena direcciones; el implícito aprovecha el orden en memoria.
> - La selección puede depender de condiciones, del opcode o de la terminación de una rutina.

## DEFINICIÓN

El **secuenciamiento** establece en qué orden se leen las microinstrucciones. La unidad de control debe poder comenzar una rutina a partir del opcode, continuar por sus pasos, bifurcar según condiciones y volver a una rutina de búsqueda cuando termine.

## SECUENCIAMIENTO EXPLÍCITO

La microinstrucción contiene información que determina la dirección de la siguiente. En una forma sencilla, cada palabra tiene un campo de microórdenes y una dirección siguiente. Si existen dos alternativas condicionales, se pueden almacenar ambas direcciones o combinar una dirección explícita con una alternativa implícita.

| DIRECCIÓN | MICROOPERACIÓN   | SIGUIENTE    |
| ---------:|:---------------- |:------------ |
|         0 | `MAR <- PC`      | 4            |
|         4 | `MDR <- M[MAR]`  | 7            |
|         7 | `IR <- MDR`      | 9            |
|         9 | Despachar opcode | Según opcode |

Las filas no necesitan estar contiguas. Cambiar la dirección siguiente permite reorganizar una rutina sin mover todo su contenido. Aumenta el ancho de las palabras de control.

## SECUENCIAMIENTO IMPLÍCITO

El caso ordinario utiliza un incremento del registro de dirección de control: `RDC <- RDC + 1`. Las microinstrucciones se almacenan consecutivamente. No hace falta un campo de siguiente dirección en cada palabra de operación, pero se necesitan microinstrucciones o mecanismos de salto cuando se rompe la secuencia.

| DIRECCIÓN | MICROOPERACIÓN                        |
| ---------:|:------------------------------------- |
|         0 | `MAR <- PC`                           |
|         1 | `MDR <- M[MAR]`                       |
|         2 | `IR <- MDR`                           |
|         3 | Microinstrucción especial de despacho |

Un contador por sí solo no puede gestionar instrucciones de distinta duración o bifurcaciones condicionales. Se añade un selector de microdirecciones.

## SECUENCIADOR MIXTO

```mermaid
flowchart TD
    A[RDC + 1] --> M[MUX de microdireccion]
    B[Destino de salto] --> M
    C[Direccion inicial por opcode] --> M
    E[Direccion de fetch o excepcion] --> M
    F[Condiciones y tipo de secuencia] --> M
    M --> R[RDC]
```

El opcode puede indexar una tabla de entradas de microprograma o ser transformado por lógica de despacho. La señal de condición selecciona una rama. No es necesario que el opcode coincida numéricamente con la microdirección.

## CÁLCULO DE ANCHO

> [!abstract] MICRODIRECCIÓN
> Para una memoria de control de $N$ palabras se requieren $a=\lceil\log_2N\rceil$ bits para una microdirección completa.
> Si se almacenan dos direcciones completas en una palabra, se emplean $2a$ bits solo para ellas. Los bits de selección de condición y tipo de secuencia se añaden aparte.

> [!example] EJEMPLO
> Una memoria de control de 256 palabras necesita 8 bits por dirección. Con 24 bits de microórdenes y una dirección explícita, la palabra tendría al menos 32 bits. Con dos direcciones y 2 bits de condición, tendría 42 bits. El secuenciamiento implícito puede evitar esos campos en palabras ordinarias, aunque requiera palabras de salto adicionales.

## NOTAS

No confundir secuenciamiento de instrucciones máquina (PC) y microinstrucciones (RDC). Un salto de microprograma puede ocurrir dentro de una instrucción máquina sin que el PC cambie. La secuencia de microcódigo no suele ser visible al programa.
