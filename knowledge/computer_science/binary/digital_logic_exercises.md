---
aliases: [Digital design exercises]
author: Mindusting
corrected: false
creationDate: 2026-12-01 08:38:08
headerFile: false
modificationDate: 2026-12-01 09:05:34
rating: 
tags: [Binary, DigitalLogic]
---

# EJERCICIOS RESUELTOS DE DISEÑO DIGITAL

> [!seealso]- MIRA TAMBIÉN
> - [Binario y sistemas digitales](binary.md)
> - [Formas canónicas](logic/canonical_forms.md)
> - [Mapas de Karnaugh](logic/karnaugh_maps.md)
> - [Biestables](components/flip_flops.md)
> - [Ejercicios de arquitectura](../computer_architecture/computer_architecture_exercises.md)

> [!important] CONCEPTOS IMPORTANTES
> - Fija el ancho y la interpretación de las palabras binarias antes de operar.
> - Comprueba una simplificación lógica usando todas las combinaciones de entrada.
> - Los estados secuenciales se calculan a partir del estado anterior.

## REPRESENTACIÓN DE NÚMEROS

> [!example] EJERCICIO 1
> Convierte $6.375_{10}$ a binario y a hexadecimal.

> [!success]- SOLUCIÓN
> La parte entera es $6=4+2=110_2$. Multiplicando la parte fraccionaria por 2 repetidamente: $0.375\times2=0.75$ (bit 0), $0.75\times2=1.5$ (bit 1), $0.5\times2=1.0$ (bit 1). Por tanto, $6.375_{10}=110.011_2=6.6_{16}$. La fracción hexadecimal `6` representa $6/16=0.375$.

> [!example] EJERCICIO 2
> Representa -12 con ocho bits en signo-magnitud, complemento a uno y complemento a dos.

> [!success]- SOLUCIÓN
> +12 = `00001100`. Signo-magnitud: `10001100`. Complemento a uno: `11110011`. Complemento a dos: `11110100`. En este último, $-128+64+32+16+4=-12$.

> [!example] EJERCICIO 3
> Suma +100 y +50 en complemento a dos de 8 bits. ¿Hay desbordamiento? ¿Y al sumar -1 y +1?

> [!success]- SOLUCIÓN
> `01100100 + 00110010 = 10010110`. El patrón representa -106 con signo. Hay desbordamiento porque 150 supera 127, aunque no hay acarreo final. En la otra suma, `11111111 + 00000001 = 1 00000000`: se descarta el acarreo y el resultado es 0, sin desbordamiento con signo.

> [!example] EJERCICIO 4
> Codifica -6.5 en IEEE 754 de precisión simple.

> [!success]- SOLUCIÓN
> $6.5=110.1_2=1.101_2\cdot2^2$. Signo `1`. Exponente almacenado: $2+127=129=10000001_2$. Fracción: `10100000000000000000000`. Patrón hexadecimal completo: `0xC0D00000`.

## ÁLGEBRA DE BOOLE Y KARNAUGH

> [!example] EJERCICIO 5
> Verifica la ley de De Morgan $\overline{AB}=\overline A+\overline B$ mediante perfecta inducción.

> [!success]- SOLUCIÓN
> 
> | A | B | NOT(AB) | NOT(A) OR NOT(B) |
> |:-: |:-: |:-: |:-: |
> | 0 | 0 | 1 | 1 |
> | 0 | 1 | 1 | 1 |
> | 1 | 0 | 1 | 1 |
> | 1 | 1 | 0 | 0 |
> 
> Las columnas coinciden en las cuatro combinaciones posibles, por lo que las expresiones son equivalentes en el álgebra binaria.

> [!example] EJERCICIO 6
> Obtén SOP y POS canónicas de $F(A,B)=A\oplus B$.

> [!success]- SOLUCIÓN
> La salida vale 1 en `01` y `10`, por lo que $F=\sum m(1,2)=\overline A B+A\overline B$. Vale 0 en `00` y `11`: $F=\prod M(0,3)=(A+B)(\overline A+\overline B)$.

> [!example] EJERCICIO 7
> Simplifica $F(A,B,C,D)=\sum m(0,2,8,10)$ usando Karnaugh.

> [!success]- SOLUCIÓN
> 
> | AB / CD | 00 | 01 | 11 | 10 |
> | --- |:-: |:-: |:-: |:-: |
> | 00 | 1 | 0 | 0 | 1 |
> | 01 | 0 | 0 | 0 | 0 |
> | 11 | 0 | 0 | 0 | 0 |
> | 10 | 1 | 0 | 0 | 1 |
> 
> Las cuatro esquinas forman un grupo. A y C cambian; B y D son siempre 0. Por tanto, $F=\overline B\,\overline D$.

## CIRCUITOS SECUENCIALES

> [!example] EJERCICIO 8
> Un biestable JK parte de Q=0. En cuatro flancos recibe (J,K): (1,0), (0,0), (1,1), (0,1). Calcula Q después de cada flanco.

> [!success]- SOLUCIÓN
> El primero establece 1; el segundo mantiene 1; el tercero invierte a 0; el cuarto establece 0. Secuencia: `1, 1, 0, 0`.

> [!example] EJERCICIO 9
> Diseña un contador síncrono de módulo 3 con dos biestables D. Debe recorrer 00, 01, 10 y volver a 00. El estado no utilizado 11 debe ir a 00.

> [!success]- SOLUCIÓN
> 
> | Q1 Q0 | D1 D0 |
> |:-: |:-: |
> | 00 | 01 |
> | 01 | 10 |
> | 10 | 00 |
> | 11 | 00 |
> 
> $D_1=\overline{Q_1}Q_0$ y $D_0=\overline{Q_1}\overline{Q_0}$. Como el biestable D captura directamente su entrada, basta implementar ambas ecuaciones y aplicar un reloj común.

> [!example] EJERCICIO 10
> Un registro de desplazamiento de cuatro bits contiene `1010`. Se desplaza a la derecha introduciendo sucesivamente 1, 0 y 0. Determina el estado tras cada flanco y los bits expulsados.

> [!success]- SOLUCIÓN
> `1010 -> 1101 -> 0110 -> 0011`. Los bits expulsados, leídos de Q0 justo antes de cada flanco, son `0, 1, 0`.
