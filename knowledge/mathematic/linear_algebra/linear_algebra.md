---
aliases: [Álgebra lineal en matemáticas]
author: Mindusting
corrected: false
creationDate: 2026-10-21 07:27:22
headerFile: false
modificationDate: 2026-12-03 05:42:18
rating: 
tags: [Math]
---

# ÁLGEBRA LINEAL

> [!seealso]- MIRA TAMBIÉN
> - [Matemáticas](../mathematic.md)
> - [Matemáticas discretas](../discrete_mathematics/discrete_mathematics.md)

El **álgebra lineal** es la rama de las matemáticas que estudia los [vectores](vector.md), los espacios vectoriales, las [matrices](matrix.md), los sistemas de ecuaciones lineales y las transformaciones lineales. Permite representar y resolver problemas en los que las relaciones entre las variables son lineales.

Los [escalares](scalar.md) son los números con los que se multiplican los vectores; las matrices permiten organizar coeficientes y representar transformaciones lineales mediante coordenadas. Estos conceptos son fundamentales en física, geometría, gráficos por computador, análisis de datos y programación científica.

Esta carpeta reúne definiciones, notación, operaciones, ejemplos resueltos y chuletas de repaso. El orden sugerido parte de los escalares y vectores, continúa con las matrices y sus operaciones, y después introduce los determinantes y las matrices inversas.

> [!important] CONCEPTOS IMPORTANTES
> - Un [escalar](scalar.md) es un elemento del cuerpo de números utilizado, como $\mathbb R$ o $\mathbb C$.
> - Los [vectores](vector.md) pueden sumarse y multiplicarse por escalares. En $\mathbb R^n$ se representan mediante $n$ componentes.
> - Una combinación lineal es una suma de vectores multiplicados por escalares.
> - Una [matriz](matrix.md) es una disposición rectangular de elementos organizada en filas y columnas.
> - El producto matricial representa, entre otras cosas, la composición de transformaciones lineales; no es conmutativo en general.
> - El [determinante](matrix_determinants.md) es un escalar asociado a una matriz cuadrada. Un determinante nulo indica que la matriz no es invertible.
> - Una [matriz inversa](matrix_inverse.md) permite deshacer el efecto de una transformación lineal invertible.

## TEMAS

- Escalares y vectores:
    - [Escalares](scalar.md): signo, valor absoluto y multiplicación por escalares.
    - [Vectores](vector.md): componentes, magnitud, dirección, normalización, operaciones y proyecciones.
- Matrices:
    - [Matrices](matrix.md): dimensiones, notación, tipos y relación con los vectores.
    - [Operaciones con matrices](matrix_operations.md): suma, resta, producto, transposición y operaciones por filas.
    - [Determinantes](matrix_determinants.md): cálculo, cofactores, desarrollo de Laplace y propiedades.
    - [Matrices inversas](matrix_inverse.md): condiciones de existencia, cálculo y propiedades.

## RELACIÓN ENTRE LOS CONCEPTOS

Un escalar multiplica a un vector; un conjunto de vectores puede formar las columnas de una matriz. Las matrices permiten expresar simultáneamente varias combinaciones lineales y representar cómo se transforma un vector.

> [!abstract] NOTACIÓN
> 
> $$\vec v\in\mathbb R^n,\qquad A\in\mathbb R^{m\times n}$$
> 
> $$\vec y=A\vec v\in\mathbb R^m$$
> 
> - $\vec v$: vector de entrada de $n$ componentes.
> - $A$: matriz de $m$ filas y $n$ columnas.
> - $\vec y$: vector resultante de $m$ componentes.

> [!example] EJEMPLO
> Una matriz de dos filas y dos columnas transforma un vector de dos componentes:
> 
> $$A=\begin{pmatrix}2&0\\0&3\end{pmatrix},\qquad \vec v=\begin{pmatrix}1\\2\end{pmatrix}$$
> 
> $$A\vec v=\begin{pmatrix}2\cdot1+0\cdot2\\0\cdot1+3\cdot2\end{pmatrix}=\begin{pmatrix}2\\6\end{pmatrix}$$
> 
> La transformación multiplica la primera componente por 2 y la segunda por 3. Como $\det(A)=6\ne0$, existe una matriz inversa que permite recuperar el vector original.

## MATRICES Y SISTEMAS DE ECUACIONES

Un sistema de ecuaciones lineales se puede expresar mediante un producto matricial:

$$A\vec x=\vec b$$

- $A$: matriz de coeficientes.
- $\vec x$: vector de incógnitas.
- $\vec b$: vector de términos independientes.

Si $A$ es cuadrada e invertible, la solución es única y se puede expresar como $\vec x=A^{-1}\vec b$. Si no es invertible o no es cuadrada, esta expresión no es aplicable y se debe estudiar el sistema mediante otros métodos, como la eliminación por filas.

Las operaciones elementales se desarrollan en [Operaciones con matrices](matrix_operations.md), y el método de Gauss-Jordan aplicado al cálculo de inversas se explica en [Matrices inversas](matrix_inverse.md).

## CHULETAS

- [Chuleta de vectores](vector_cheatsheet.md)
- [Chuleta de matrices](matrix_cheatsheet.md)

## RELACIÓN CON MATEMÁTICAS DISCRETAS

- [Matrices booleanas](../discrete_mathematics/boolean_matrices.md): matrices que utilizan valores booleanos y operaciones lógicas en lugar de las operaciones aritméticas habituales.
- [Relaciones binarias y cierres](../discrete_mathematics/binary_relations.md): representación de relaciones entre elementos mediante matrices booleanas.

## ORDEN DE ESTUDIO RECOMENDADO

1. **Fundamentos numéricos:** [escalares](scalar.md), valor absoluto y multiplicación por escalares.
2. **Vectores:** [componentes, magnitud y operaciones](vector.md); estudiar el producto escalar, el ángulo entre vectores y la proyección después de dominar las operaciones básicas.
3. **Matrices:** [representación y tipos](matrix.md), seguidos de las [operaciones matriciales](matrix_operations.md), prestando especial atención a las dimensiones y al orden de los factores.
4. **Determinantes:** [cálculo y propiedades](matrix_determinants.md), empezando por matrices de orden 2 y 3.
5. **Matrices inversas:** [existencia y cálculo](matrix_inverse.md), utilizando determinantes y operaciones elementales por filas.
6. **Repaso:** [chuleta de vectores](vector_cheatsheet.md) y [chuleta de matrices](matrix_cheatsheet.md), junto con los ejemplos y ejercicios de las notas anteriores.

## TEMAS PENDIENTES

> [!todo]- AMPLIACIÓN DEL ÁLGEBRA LINEAL
> - Espacios y subespacios vectoriales.
> - Combinaciones lineales, conjuntos generadores e independencia lineal.
> - Bases, dimensión y cambios de base.
> - Rango de una matriz y resolución de sistemas de ecuaciones lineales.
> - Aplicaciones lineales, núcleo e imagen.
> - Valores y vectores propios; diagonalización.
> - Ortogonalidad, bases ortonormales y método de Gram-Schmidt.

Estos conceptos forman parte del álgebra lineal, pero todavía no disponen de una nota específica en esta carpeta. No se incluyen enlaces hasta que existan sus archivos.
