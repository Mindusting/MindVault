---
aliases: [Sign magnitude, Ones complement, Twos complement]
author: Mindusting
corrected: false
creationDate: 2026-12-01 08:38:10
headerFile: false
modificationDate: 2026-12-01 09:06:29
rating: 
tags: [Binary, DigitalLogic]
---

# REPRESENTACIONES DE ENTEROS CON SIGNO

> [!seealso]- MIRA TAMBIÉN
> - [Enteros sin signo](unsigned_integers.md)
> - [Complemento a dos](twos_complement.md)
> - [Cambio de signo](twos_complement_negation.md)

> [!important] CONCEPTOS IMPORTANTES
> - Signo-magnitud, complemento a uno y complemento a dos interpretan de manera distinta los mismos bits.
> - Los dos primeros formatos admiten dos representaciones del cero.
> - El complemento a dos permite reutilizar un sumador binario ordinario.

## DEFINICIÓN

Un patrón binario de $n$ bits contiene $2^n$ combinaciones. Para representar enteros negativos se debe elegir una regla que asigne valores a esos patrones. En los tres formatos siguientes, el bit más significativo permite reconocer el signo, aunque su peso y el significado de los otros bits no son iguales.

## SIGNO-MAGNITUD

El bit más significativo $s$ indica el signo y los $n-1$ bits restantes codifican la magnitud $M$ sin signo.

> [!abstract] FÓRMULA
> 
> $$x=(-1)^s M$$
> 
> $$-(2^{n-1}-1)\le x\le 2^{n-1}-1$$

Para 8 bits, `00000101` es +5 y `10000101` es -5. Para negar se invierte solo el bit del signo. Los patrones `00000000` y `10000000` representan cero. La suma requiere decidir si se suman o restan las magnitudes dependiendo de los signos.

## COMPLEMENTO A UNO

Los positivos conservan la representación binaria usual. Para obtener un negativo se invierten todos los bits de su magnitud positiva con el ancho elegido. Por ejemplo, +5 es `00000101` y -5 es `11111010` en 8 bits.

> [!abstract] RANGO
> 
> $$-(2^{n-1}-1)\le x\le 2^{n-1}-1$$

Hay dos ceros: todos los bits a 0 y todos los bits a 1. Para sumar mediante un sumador binario, si se produce un acarreo final hay que volver a añadirlo al bit menos significativo (*end-around carry*).

> [!example] EJEMPLO
> En 4 bits, $5+(-3)$:
> 
> ```text
>   0101  (+5)
> + 1100  (-3)
> ------
> 1 0001
> +    1
> ------
>   0010  (+2)
> ```

## COMPLEMENTO A DOS

Para obtener un negativo se invierten todos los bits de la magnitud y se añade 1, conservando el ancho. En 8 bits, -5 es `11111011`. Los bits tienen pesos positivos salvo el más significativo, que pesa $-2^{n-1}$.

> [!abstract] RANGO
> 
> $$-2^{n-1}\le x\le 2^{n-1}-1$$

Solo hay un cero. El acarreo final se descarta para mantener el ancho de palabra. El desbordamiento con signo se comprueba independientemente del acarreo.

## COMPARACIÓN EN 4 BITS

| VALOR |  SIGNO-MAGNITUD  | COMPLEMENTO A UNO | COMPLEMENTO A DOS |
| -----:|:----------------:|:-----------------:|:-----------------:|
|     5 |       0101       |       0101        |       0101        |
|     0 |   0000 / 1000    |    0000 / 1111    |       0000        |
|    -1 |       1001       |       1110        |       1111        |
|    -5 |       1101       |       1010        |       1011        |
|    -7 |       1111       |       1000        |       1001        |
|    -8 | No representable | No representable  |       1000        |

> [!note] NOTA
> `1000` representa -0 en signo-magnitud, -7 en complemento a uno y -8 en complemento a dos. Interpretar correctamente un dato requiere conocer su formato y ancho.

## EJERCICIOS

1. Representa -12 con 8 bits en los tres formatos.
2. Interpreta `11111011` en los tres formatos.
3. ¿Por qué no se puede negar el menor número representable en complemento a dos conservando el ancho y obteniendo el valor matemático exacto?
