---
aliases: [MARS, assembler directives, syscall]
author: Mindusting
corrected: false
creationDate: 2026-12-01 10:35:01
headerFile: false
modificationDate: 2026-12-01 11:05:59
rating: 
tags: [ComputerArchitecture]
---

# PROGRAMACIÓN MIPS CON MARS

> [!seealso]- MIRA TAMBIÉN
> - [MIPS](mips.md)
> - [Registros](mips_registers.md)
> - [Ejercicios](mips_exercises.md)

> [!important] CONCEPTOS IMPORTANTES
> - Una directiva controla el ensamblado y no es una instrucción ejecutada por la CPU.
> - En MARS, syscall invoca servicios del simulador según el código en `$v0`.
> - El ensamblador traduce etiquetas y pseudoinstrucciones a código máquina.

## LENGUAJE MÁQUINA, ENSAMBLADOR Y ALTO NIVEL

El **lenguaje máquina** contiene las codificaciones binarias que interpreta la CPU. El **ensamblador** ofrece mnemotécnicos, nombres simbólicos y etiquetas. Los lenguajes de alto nivel permiten expresar operaciones y estructuras con mayor abstracción; un compilador puede traducirlas a instrucciones máquina (directamente o pasando por ensamblador).

```text
C / otro lenguaje -> compilador -> ensamblador -> codigo maquina
                                   (opcional como texto visible)
```

Programar en ensamblador permite estudiar registros, direcciones y flujo de control. Sin embargo, depende de la ISA y suele requerir más instrucciones textuales para expresar una tarea. No garantiza por sí mismo mayor velocidad que un compilador optimizador.

## DIRECTIVAS

| DIRECTIVA           | FUNCIÓN                                                          |
|:------------------- |:---------------------------------------------------------------- |
| `.data`             | Selecciona segmento de datos                                     |
| `.text`             | Selecciona segmento de código                                    |
| `.globl main`       | Declara un símbolo global                                        |
| `.byte`             | Reserva e inicializa bytes                                       |
| `.half`             | Reserva e inicializa medias palabras                             |
| `.word`             | Reserva e inicializa palabras                                    |
| `.float`, `.double` | Constantes de punto flotante                                     |
| `.ascii`            | Cadena sin terminador nulo añadido                               |
| `.asciiz`           | Cadena con terminador nulo                                       |
| `.space n`          | Reserva n bytes                                                  |
| `.align n`          | Alinea a frontera de $2^n$ bytes en MARS                         |
| `.eqv`              | Define una sustitución simbólica en MARS                         |
| `.extern`           | Declara un dato global externo según la sintaxis del ensamblador |
| `.kdata` / `.ktext` | Selecciona segmento de datos / código del núcleo en MARS         |

Las directivas de otros ensambladores pueden diferir. El carácter `#` introduce un comentario hasta el fin de la línea. Una etiqueta seguida de `:` identifica la dirección de una instrucción o de datos.

## LLAMADAS AL SISTEMA

En MARS, se carga en `$v0` el número de servicio y en los registros de argumentos los datos necesarios. `syscall` solicita el servicio. Estos códigos son una interfaz educativa del simulador, no una ABI universal de todos los sistemas MIPS.

| SERVICIO          | `$v0` | ARGUMENTO / RESULTADO                     |
|:----------------- |:----- |:----------------------------------------- |
| Imprimir entero   | 1     | `$a0`: entero                             |
| Imprimir float    | 2     | `$f12`: float                             |
| Imprimir double   | 3     | `$f12`: double                            |
| Imprimir cadena   | 4     | `$a0`: dirección de cadena terminada en 0 |
| Leer entero       | 5     | Resultado en `$v0`                        |
| Leer float        | 6     | Resultado en `$f0`                        |
| Leer double       | 7     | Resultado en `$f0`                        |
| Leer cadena       | 8     | `$a0`: búfer, `$a1`: longitud máxima      |
| Reservar memoria  | 9     | `$a0`: bytes; dirección en `$v0`          |
| Terminar          | 10    | Sin argumento                             |
| Imprimir carácter | 11    | `$a0`: carácter                           |
| Leer carácter     | 12    | Resultado en `$v0`                        |

## PROGRAMA COMPLETO

> [!example] EJEMPLO
> Leer dos enteros e imprimir la suma.
> ```asm
> .data
> prompt: .asciiz "Introduce un entero: "
> result: .asciiz "Resultado: "
> newline: .asciiz "\n"
>
> .text
> .globl main
> main:
>     la   $a0, prompt
>     li   $v0, 4
>     syscall
>     li   $v0, 5
>     syscall
>     move $s0, $v0
>
>     la   $a0, prompt
>     li   $v0, 4
>     syscall
>     li   $v0, 5
>     syscall
>     addu $s1, $s0, $v0
>
>     la   $a0, result
>     li   $v0, 4
>     syscall
>     move $a0, $s1
>     li   $v0, 1
>     syscall
>     la   $a0, newline
>     li   $v0, 4
>     syscall
>     li   $v0, 10
>     syscall
> ```
> `addu` conserva los 32 bits bajos de la suma; si se necesita comprobar desbordamiento con signo, hay que usar una operación o comprobación apropiada.

## TRABAJO CON EL SIMULADOR

1. Crear un archivo `.asm` con el código.
2. Ensamblarlo y examinar las instrucciones reales generadas.
3. Ejecutar paso a paso y observar PC, registros y memoria.
4. Comparar los cambios con el resultado esperado; usar puntos de parada para bucles y funciones.

MARS permite habilitar pseudoinstrucciones y saltos retardados. Para seguir los ejemplos, permite pseudoinstrucciones y ten presente el modo de saltos. Los programas con `nop` explícito después de una transferencia de control están escritos para evitar efectos accidentales de la ranura de retardo.
