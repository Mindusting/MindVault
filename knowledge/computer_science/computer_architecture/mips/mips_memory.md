---
aliases: [MIPS load store, endianness]
author: Mindusting
corrected: false
creationDate: 2026-12-01 10:35:01
headerFile: false
modificationDate: 2026-12-01 11:04:27
rating: 
tags: [ComputerArchitecture]
---

# CARGA Y ALMACENAMIENTO MIPS

> [!seealso]- MIRA TAMBIÉN
> - [MIPS](mips.md)
> - [Inmediatos](mips_immediates.md)
> - [Organización de memoria](../memory/memory_organization.md)

> [!important] CONCEPTOS IMPORTANTES
> - La memoria MIPS32 se direcciona por bytes.
> - Las instrucciones de palabra requieren direcciones alineadas a 4 bytes en el modelo clásico.
> - Big-endian y little-endian ordenan bytes de una palabra; no cambian el valor del registro.

## MODELO DE MEMORIA

En MIPS32, una dirección arquitectónica de 32 bits puede identificar $2^{32}$ bytes (4 GiB de espacio de direcciones). Eso no significa que exista esa cantidad de RAM física instalada ni que todas las direcciones sean accesibles a cada programa.

La palabra MIPS32 tiene 32 bits, es decir, 4 bytes. La media palabra (*halfword*) tiene 16 bits. Las operaciones de acceso a memoria transfieren datos entre registros y memoria; no realizan una suma de dos operandos directamente almacenados en memoria.

## SINTAXIS

> [!abstract] DIRECCIÓN EFECTIVA
> 
> ```asm
> lw rt, desplazamiento(rs)
> sw rt, desplazamiento(rs)
> ```
> 
> $$DE=R[rs]+\operatorname{SignExt}(imm_{16})$$
> 
> El desplazamiento está expresado en bytes. El registro base no se modifica por el acceso.

| INSTRUCCIÓN  | EFECTO                                   |
|:------------ |:---------------------------------------- |
| `lw`         | Lee 32 bits                              |
| `lh` / `lhu` | Lee 16 bits y extiende con signo / ceros |
| `lb` / `lbu` | Lee 8 bits y extiende con signo / ceros  |
| `sw`         | Escribe los 32 bits del registro         |
| `sh`         | Escribe sus 16 bits bajos                |
| `sb`         | Escribe sus 8 bits bajos                 |

Las instrucciones `lw` y `sw` con base y desplazamiento son instrucciones reales, no pseudoinstrucciones. Las formas con etiquetas o direcciones completas pueden requerir expansión. MIPS clásico también dispone de instrucciones parciales como `lwl`, `lwr`, `swl` y `swr` para combinar partes de palabras; su uso y disponibilidad dependen de la variante y del orden de bytes.

## ALINEAMIENTO

Para una palabra, la dirección debe ser múltiplo de 4; para una media palabra, múltiplo de 2. Un byte puede comenzar en cualquier dirección. `lw $t0, 2($s0)` con `$s0=1000` intenta leer en 1002, que no está alineada a palabra; puede generar una excepción en el modelo clásico.

## ORDEN DE BYTES (ENDIANNESS)

MIPS admite implementaciones big-endian y little-endian. El primer byte de una palabra no siempre es el más significativo: depende del modo.

> [!example] EJEMPLO
> Guardar la palabra `0x12345678` en la dirección 100:
> 
> | DIRECCIÓN | BIG-ENDIAN | LITTLE-ENDIAN |
> |:--------- |:---------- |:------------- |
> | 100       | `12`       | `78`          |
> | 101       | `34`       | `56`          |
> | 102       | `56`       | `34`          |
> | 103       | `78`       | `12`          |
> 
> Una lectura `lw` posterior en el mismo modo reconstruye `0x12345678`. Una lectura `lbu` en 100 devuelve `0x12` o `0x78`, respectivamente.

## CARGA CON SIGNO Y SIN SIGNO

Si un byte almacena `0xFE`, `lb` produce `0xFFFFFFFE` (-2 con signo), y `lbu` produce `0x000000FE` (254). `sb` guarda únicamente los 8 bits bajos, sin distinguir entre valores con y sin signo.

## EJEMPLO CON ARRAYS

Para un vector de enteros de 32 bits cuya base está en `$s0`, el elemento de índice 3 está en el desplazamiento $3\times4=12$.

```asm
lw   $t0, 12($s0)     # leer values[3]
addi $t0, $t0, 1
sw   $t0, 12($s0)     # values[3]++
```

Si el índice está en `$s1` en tiempo de ejecución:

```asm
sll  $t1, $s1, 2      # indice * 4
addu $t1, $s0, $t1    # direccion efectiva
lw   $t0, 0($t1)
```

El acceso debe estar dentro de los límites del vector. La instrucción no comprueba por sí misma el tamaño de un array de C.
