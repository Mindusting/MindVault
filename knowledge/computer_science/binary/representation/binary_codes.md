---
aliases: [Códigos binarios, BCD, Gray]
author: Mindusting
corrected: false
creationDate: 2026-12-02 04:27:00
headerFile: false
modificationDate: 2026-12-02 01:11:30
rating:
tags: [Binary, DigitalLogic]
---

# CÓDIGOS BINARIOS Y CONVERSIÓN DE CÓDIGOS

> [!seealso]- MIRA TAMBIÉN
> - [Representación numérica y alfanumérica](character_encoding.md)
> - [Sistemas posicionales](../fundamentals/positional_systems.md)
> - [Circuitos combinacionales](../components/combinational_logic.md)
> - [Decodificadores](../components/encoders_decoders.md)

> [!important] CONCEPTOS IMPORTANTES
> - Un código binario asigna patrones de bits a los elementos de un conjunto.
> - BCD representa cada dígito decimal por separado; no es binario natural.
> - En el código Gray reflejado, dos posiciones consecutivas difieren en un solo bit.
> - Un convertidor de código puede implementarse como circuito combinacional.

## DEFINICIÓN

Un **código binario** es una correspondencia entre un conjunto de símbolos o valores y palabras formadas por bits. Si necesitamos representar $N$ elementos diferentes, hacen falta al menos $\lceil\log_2N\rceil$ bits para una codificación de longitud fija sin ambigüedad. No todos los patrones tienen por qué representar un símbolo válido.

En binario natural, cada posición tiene un peso que es una potencia de dos. En otras codificaciones, el significado de una palabra depende de reglas distintas. Por ejemplo, `1001` puede representar 9 en binario natural o BCD, -7 en complemento a dos de cuatro bits o 14 en Gray reflejado.

## BCD (BINARY-CODED DECIMAL)

BCD 8421 codifica cada dígito decimal mediante cuatro bits con pesos 8, 4, 2 y 1.

| DECIMAL | BCD  |
| -------:|:----:|
|       0 | 0000 |
|       1 | 0001 |
|       2 | 0010 |
|       3 | 0011 |
|       4 | 0100 |
|       5 | 0101 |
|       6 | 0110 |
|       7 | 0111 |
|       8 | 1000 |
|       9 | 1001 |

Los seis patrones de `1010` a `1111` no representan un dígito decimal válido en BCD 8421.

> [!example] EJEMPLO
> El número decimal 59 se representa en BCD como `0101 1001` (5 y 9). En binario natural es `0011 1011` (32+16+8+2+1). La misma secuencia de bits puede tener un valor distinto según el código.

### CONVERSIÓN A SIETE SEGMENTOS

Un display de siete segmentos utiliza siete barras luminosas denominadas a, b, c, d, e, f y g. Encendiendo distintas combinaciones se forman los dígitos.

```text
  --a--
 |     |
 f     b
 |--g--|
 e     c
 |     |
  --d--
```

Un convertidor BCD a siete segmentos tiene cuatro entradas para el dígito y siete salidas para controlar los segmentos. En el siguiente modelo, 1 significa encendido:

| DÍGITO |  a  |  b  |  c  |  d  |  e  |  f  |  g  |
| ------:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|      0 |  1  |  1  |  1  |  1  |  1  |  1  |  0  |
|      1 |  0  |  1  |  1  |  0  |  0  |  0  |  0  |
|      2 |  1  |  1  |  0  |  1  |  1  |  0  |  1  |
|      3 |  1  |  1  |  1  |  1  |  0  |  0  |  1  |
|      4 |  0  |  1  |  1  |  0  |  0  |  1  |  1  |
|      5 |  1  |  0  |  1  |  1  |  0  |  1  |  1  |
|      6 |  1  |  0  |  1  |  1  |  1  |  1  |  1  |
|      7 |  1  |  1  |  1  |  0  |  0  |  0  |  0  |
|      8 |  1  |  1  |  1  |  1  |  1  |  1  |  1  |
|      9 |  1  |  1  |  1  |  1  |  0  |  1  |  1  |

Cada columna de salida es una función booleana distinta. Para el segmento a, con A como bit de mayor peso, $a=\sum m(0,2,3,5,6,7,8,9)$. Si se garantiza que no llegan códigos inválidos, los minterms 10 a 15 pueden marcarse como indiferentes para simplificar. Si deben apagar el display, se especifican como cero en lugar de indiferentes.

> [!note] NOTA
> Algunos controladores y displays usan salidas activas en bajo. En ese caso 0 enciende un segmento y se debe adaptar la lógica. Un circuito eléctrico real también necesita limitar la corriente de los LED.

## CÓDIGO GRAY REFLEJADO

El código Gray reflejado ordena las palabras de forma que entre valores consecutivos cambia un único bit. No es un sistema posicional ponderado como el binario natural. Es útil, por ejemplo, en sensores de posición donde interesa reducir la ambigüedad durante transiciones.

| DECIMAL | BINARIO NATURAL | GRAY |
| -------:|:---------------:|:----:|
|       0 |       000       | 000  |
|       1 |       001       | 001  |
|       2 |       010       | 011  |
|       3 |       011       | 010  |
|       4 |       100       | 110  |
|       5 |       101       | 111  |
|       6 |       110       | 101  |
|       7 |       111       | 100  |

### BINARIO A GRAY

> [!abstract] FÓRMULA
> 
> $$G=B\oplus(B\gg1)$$
> 
> El desplazamiento es lógico, introduciendo cero por la izquierda; XOR opera bit a bit. Para un ancho fijo, el bit más significativo permanece igual y cada bit inferior es la XOR del bit original con su vecino superior.

> [!example] EJEMPLO
> 
> ```text
> B:      1011
> B >> 1: 0101
> XOR:    1110
> ```
> El código Gray de 11 es `1110`.

### GRAY A BINARIO

El bit más significativo se conserva. Los siguientes se calculan haciendo XOR entre el bit binario ya recuperado y el siguiente bit Gray.

$$B_{n-1}=G_{n-1}$$

$$B_i=B_{i+1}\oplus G_i$$

Para Gray `1110`, se recupera primero 1, después $1\oplus1=0$, después $0\oplus1=1$ y finalmente $1\oplus0=1$. El resultado es `1011`.

## EJERCICIOS

> [!question] EJERCICIO 1
> Codifica 83 en BCD y binario natural de ocho bits.

> [!success]- SOLUCIÓN
> BCD: `1000 0011`. Binario natural: `0101 0011` (64+16+2+1).

> [!question] EJERCICIO 2
> Convierte `1100` de binario natural a Gray.

> [!success]- SOLUCIÓN
> `1100 XOR 0110 = 1010`.
