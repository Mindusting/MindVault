---
aliases: [Character encoding, ASCII, EBCDIC, Unicode]
author: Mindusting
corrected: false
creationDate: 2026-12-01 08:38:09
headerFile: false
modificationDate: 2026-12-02 04:27:00
rating: 
tags: [Binary, DigitalLogic]
---

# REPRESENTACIÓN NUMÉRICA Y ALFANUMÉRICA

> [!seealso]- MIRA TAMBIÉN
> - [Sistemas posicionales](../fundamentals/positional_systems.md)
> - [Códigos BCD y Gray](binary_codes.md)
> - [ASCII](../../programming/data_format/ascii.md)
> - [Unicode](../../programming/data_format/unicode.md)

> [!important] CONCEPTOS IMPORTANTES
> - Los bits no tienen un significado intrínseco.
> - Un código de caracteres relaciona símbolos y valores numéricos.
> - Unicode asigna puntos de código; UTF-8 define una codificación en bytes.

## DEFINICIÓN

La **codificación** establece una correspondencia entre información y patrones de bits. Los circuitos electrónicos representan estados lógicos mediante niveles eléctricos; las magnitudes del entorno pueden ser continuas, mientras que los símbolos binarios son discretos. Para representar una magnitud analógica se puede muestrear y cuantizar.

## SISTEMA DE NUMERACIÓN FRENTE A CÓDIGO

Un sistema de numeración posicional representa cantidades mediante dígitos con pesos dependientes de su posición. Un código de caracteres asigna números a símbolos y controles, pero esos números no son necesariamente cantidades que deban sumarse.

> [!example] EJEMPLO
> El byte `00110001` tiene valor 49 como entero sin signo y representa el carácter `1` en ASCII. El entero 1 tiene patrón `00000001`, que corresponde a un carácter de control en ASCII, no al dígito imprimible `1`.

## REPRESENTACIONES HABITUALES

| REPRESENTACIÓN      | USO                                                           |
|:------------------- |:------------------------------------------------------------- |
| Binario natural     | Cantidades enteras sin signo                                  |
| Octal y hexadecimal | Notaciones compactas de grupos de 3 y 4 bits                  |
| ASCII               | Código de 7 bits con 128 valores                              |
| EBCDIC              | Familia de codificaciones de 8 bits utilizada en sistemas IBM |
| Unicode             | Repertorio universal de caracteres y puntos de código         |

ASCII y EBCDIC no asignan necesariamente el mismo valor al mismo carácter. Unicode es compatible con los puntos de código de ASCII para los primeros 128 valores; UTF-8 también conserva esos valores como bytes individuales.

## EJEMPLO DE TEXTO FRENTE A NÚMERO

| INFORMACIÓN                     | BYTES EN HEXADECIMAL |
|:------------------------------- |:-------------------- |
| Entero sin signo 42 en 8 bits   | `2A`                 |
| Texto ASCII/UTF-8 `42`          | `34 32`              |
| Texto ASCII/UTF-8 `A`           | `41`                 |
| Punto de código U+00F1 en UTF-8 | `C3 B1`              |

Un punto de código de Unicode no equivale necesariamente a un byte, ni un carácter visible equivale siempre a un único punto de código. Por eso se debe distinguir entre longitud en bytes y longitud del texto.

## EJERCICIOS

1. ¿Por qué el texto `15` no se almacena igual que el entero 15?
2. ¿Cuántos patrones permite un código de 7 bits?
3. ¿Por qué es importante acordar una codificación cuando se intercambia texto entre dos computadores?
