---
aliases: [Boolean functions, SOP, POS, Minterm, Maxterm]
author: Mindusting
corrected: false
creationDate: 2026-12-01 08:38:09
headerFile: false
modificationDate: 2026-12-01 09:08:27
rating: 
tags: [Binary, DigitalLogic]
---

# FUNCIONES LÓGICAS Y FORMAS CANÓNICAS

> [!seealso]- MIRA TAMBIÉN
> - [Álgebra de Boole](boolean_algebra.md)
> - [Mapas de Karnaugh](karnaugh_maps.md)
> - [Circuitos combinacionales](../components/combinational_logic.md)

> [!important] CONCEPTOS IMPORTANTES
> - Una función lógica asigna una salida a cada combinación de entradas.
> - La suma de minterms describe las filas de salida 1; el producto de maxterms describe las filas de salida 0.
> - Las formas canónicas son sistemáticas, pero no necesariamente mínimas.

## DEFINICIÓN

Una **función lógica** de $n$ variables es una correspondencia entre las $2^n$ combinaciones binarias de entrada y un valor lógico de salida. Puede describirse mediante una expresión algebraica, una tabla de verdad o un circuito de puertas lógicas.

> [!abstract] NOTACIÓN
> 
> $$F:\{0,1\}^n\longrightarrow\{0,1\}$$
> 
> En este documento, $+$ significa OR, el producto significa AND y $\overline A$ significa NOT.

## TABLA DE VERDAD

Sea una función de tres entradas con salida 1 cuando exactamente dos o tres entradas valen 1 (función de mayoría).

| ÍNDICE |  A  |  B  |  C  |  F  |
| ------:|:---:|:---:|:---:|:---:|
|      0 |  0  |  0  |  0  |  0  |
|      1 |  0  |  0  |  1  |  0  |
|      2 |  0  |  1  |  0  |  0  |
|      3 |  0  |  1  |  1  |  1  |
|      4 |  1  |  0  |  0  |  0  |
|      5 |  1  |  0  |  1  |  1  |
|      6 |  1  |  1  |  0  |  1  |
|      7 |  1  |  1  |  1  |  1  |

El índice se obtiene interpretando $ABC$ como un número binario: $i=4A+2B+C$ (aquí la suma es aritmética).

## SUMA DE PRODUCTOS (SOP)

Un **minterm** es un producto lógico que contiene todas las variables exactamente una vez, negadas o sin negar. Vale 1 en una única fila. Para construirlo a partir de una fila, se escribe la variable sin negar si vale 1 y negada si vale 0.

> [!example] EJEMPLO
> Para la fila `011`, el minterm es $\overline A BC$, que solo vale 1 si $A=0$, $B=1$ y $C=1$.

La forma canónica SOP es la OR de los minterms correspondientes a las filas donde $F=1$:

$$F=\overline A BC+A\overline B C+AB\overline C+ABC$$

> [!abstract] NOTACIÓN DECIMAL
> 
> $$F(A,B,C)=\sum m(3,5,6,7)$$

## PRODUCTO DE SUMAS (POS)

Un **maxterm** es una suma lógica que contiene todas las variables exactamente una vez y vale 0 en una única fila. Se escribe sin negar una variable que vale 0 y negada una variable que vale 1. La regla es inversa a la de los minterms.

> [!example] EJEMPLO
> En la fila `001`, $A+B+\overline C$ vale 0, porque las tres entradas de la OR valen 0.

La forma canónica POS es la AND de los maxterms de las filas donde $F=0$:

$$F=(A+B+C)(A+B+\overline C)(A+\overline B+C)(\overline A+B+C)$$

> [!abstract] NOTACIÓN DECIMAL
> 
> $$F(A,B,C)=\prod M(0,1,2,4)$$

## SIMPLIFICACIÓN

Las formas canónicas contienen todos los literales en cada término. Utilizando las leyes booleanas se puede obtener una expresión equivalente más pequeña. En el ejemplo:

$$F=AB+AC+BC$$

La expresión ya no es canónica, pero conserva la forma SOP. Se puede obtener también una POS simplificada:

$$F=(A+B)(A+C)(B+C)$$

## IMPLEMENTACIÓN

Para realizar la SOP simplificada se utilizan tres puertas AND de dos entradas y una OR de tres entradas. La POS utiliza tres OR de dos entradas y una AND de tres entradas. El coste real depende de la tecnología, el número de entradas admisibles y los retardos.

> [!note] NOTA
> No se debe confundir un minterm con cualquier producto lógico ni un maxterm con cualquier suma lógica: las formas canónicas incluyen todas las variables.

## EJERCICIOS

1. Escribe la SOP canónica de la función de dos entradas que vale 1 en `01` y `10`.
2. Escribe su POS canónica.
3. ¿Qué índices corresponden a los maxterms si $F(A,B,C)=\sum m(0,1,4,7)$?
