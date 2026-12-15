---
ai: "x"
aliases: [Ejercicios de distributividad, Ejercicios de propiedades distributivas]
author: Mindusting
corrected: false
creationDate: 2026-12-15
headerFile: false
modificationDate: 2026-12-15
rating:
tags: [Binary, DigitalLogic, Math]
---

# EJERCICIOS DE LAS PROPIEDADES DISTRIBUTIVAS

> [!seealso]- MIRA TAMBIÉN
> - [Propiedades distributivas](distributive_laws.md)
> - [Álgebra de Boole](boolean_algebra.md)
> - [Ejercicios de De Morgan](../../../mathematic/discrete_mathematics/logic/de_morgan_exercises.md)

> [!tip] CÓMO UTILIZAR ESTOS EJERCICIOS
> Resuelve cada ejercicio antes de desplegar su solución. Escribe los pasos intermedios y conserva los paréntesis. Si tienes dudas, verifica las expresiones mediante una tabla de verdad.

## DISTRIBUCIÓN

> [!example] EJERCICIO 1 - APLICACIÓN DIRECTA
> Expande las siguientes expresiones:
> 
> a) $A\land(B\lor C)$
> 
> b) $A\lor(B\land C)$
> 
> c) $A\land(B\lor C\lor D)$

> [!success]- SOLUCIÓN 1
> a) $(A\land B)\lor(A\land C)$.
> 
> b) $(A\lor B)\land(A\lor C)$.
> 
> c) $(A\land B)\lor(A\land C)\lor(A\land D)$.

> [!example] EJERCICIO 2 - EXPRESIONES COMPUESTAS
> Distribuye hasta obtener una OR de conjunciones en a) y una AND de disyunciones en b):
> 
> a) $(A\lor B)\land(C\lor D)$
> 
> b) $(A\land B)\lor(C\land D)$

> [!success]- SOLUCIÓN 2
> a) $((A\lor B)\land C)\lor((A\lor B)\land D)$
> 
> $$\equiv(A\land C)\lor(B\land C)\lor(A\land D)\lor(B\land D)$$
> 
> b) $((A\land B)\lor C)\land((A\land B)\lor D)$
> 
> $$\equiv(A\lor C)\land(B\lor C)\land(A\lor D)\land(B\lor D)$$

## FACTORIZACIÓN

> [!example] EJERCICIO 3 - FACTOR COMÚN
> Factoriza:
> 
> a) $(A\land B)\lor(A\land C)$
> 
> b) $(A\lor B)\land(A\lor C)$
> 
> c) $(A\land B)\lor(C\land B)$
> 
> d) $(A\land B)\lor(A\land C)\lor(A\land D)$

> [!success]- SOLUCIÓN 3
> a) $A\land(B\lor C)$.
> 
> b) $A\lor(B\land C)$.
> 
> c) $B\land(A\lor C)$, utilizando primero la conmutatividad.
> 
> d) $A\land(B\lor C\lor D)$.

> [!example] EJERCICIO 4 - COMPLEMENTOS
> Simplifica:
> 
> a) $(A\land B)\lor(A\land\neg B)$
> 
> b) $(A\lor B)\land(A\lor\neg B)$

> [!success]- SOLUCIÓN 4
> a) $A\land(B\lor\neg B)\equiv A\land1\equiv A$.
> 
> b) $A\lor(B\land\neg B)\equiv A\lor0\equiv A$.

## DE MORGAN

> [!example] EJERCICIO 5 - COMBINAR PROPIEDADES
> Transforma a forma normal de negación. Factoriza antes cuando sea posible:
> 
> a) $\neg((A\land B)\lor(A\land C))$
> 
> b) $\neg((A\lor B)\land(A\lor C))$
> 
> c) $\neg(A\land(B\lor C))$

> [!success]- SOLUCIÓN 5
> a) $\neg(A\land(B\lor C))\equiv\neg A\lor\neg(B\lor C)\equiv\neg A\lor(\neg B\land\neg C)$.
> 
> b) $\neg(A\lor(B\land C))\equiv\neg A\land\neg(B\land C)\equiv\neg A\land(\neg B\lor\neg C)$.
> 
> c) $\neg A\lor\neg(B\lor C)\equiv\neg A\lor(\neg B\land\neg C)$.
> 
> Los resultados de a) y c) coinciden porque las expresiones originales son equivalentes.

## DEMOSTRACIONES

> [!example] EJERCICIO 6 - TABLA DE VERDAD
> Demuestra las dos propiedades distributivas fundamentales para las ocho combinaciones de $A$, $B$ y $C$.

> [!success]- SOLUCIÓN 6
> 
> | A | B | C | $A(B+C)$ | $AB+AC$ | $A+BC$ | $(A+B)(A+C)$ |
> |:-:|:-:|:-:|:-:|:-:|:-:|:-:|
> | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
> | 0 | 0 | 1 | 0 | 0 | 0 | 0 |
> | 0 | 1 | 0 | 0 | 0 | 0 | 0 |
> | 0 | 1 | 1 | 0 | 0 | 1 | 1 |
> | 1 | 0 | 0 | 0 | 0 | 1 | 1 |
> | 1 | 0 | 1 | 1 | 1 | 1 | 1 |
> | 1 | 1 | 0 | 1 | 1 | 1 | 1 |
> | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
> 
> Cada pareja de columnas de resultados coincide.

> [!example] EJERCICIO 7 - CONTRAEJEMPLO
> Demuestra que $(A\lor B)\land(C\lor D)$ no equivale a $(A\land C)\lor(B\land D)$.

> [!success]- SOLUCIÓN 7
> Para $A=D=1$ y $B=C=0$:
> 
> - Izquierda: $(1\lor0)\land(0\lor1)=1$.
> - Derecha: $(1\land0)\lor(0\land1)=0$.
> 
> Faltan las combinaciones cruzadas $A\land D$ y $B\land C$.

## PROGRAMACIÓN Y CIRCUITOS

> [!example] EJERCICIO 8 - C
> Simplifica las siguientes condiciones suponiendo variables ordinarias y sin efectos secundarios:
> 
> ```c
> (a && b) || (a && c)
> (a || b) && (a || c)
> (x > 0 && y == 5) || (x > 0 && z == 10)
> ```

> [!success]- SOLUCIÓN 8
> 
> ```c
> a && (b || c)
> a || (b && c)
> x > 0 && (y == 5 || z == 10)
> ```

> [!example] EJERCICIO 9 - NÚMERO DE PUERTAS
> Compara el número de puertas necesario para $(A\land B)\lor(A\land C)\lor(A\land D)$ y su forma factorizada. Supón primero que existen puertas OR de tres entradas y después que solo existen puertas de dos entradas.

> [!success]- SOLUCIÓN 9
> La forma factorizada es $A\land(B\lor C\lor D)$.
> 
> - Con OR de tres entradas: la original utiliza 3 AND y 1 OR; la factorizada utiliza 1 OR y 1 AND (4 frente a 2).
> - Con puertas de dos entradas: hacen falta 2 OR para combinar los tres términos; la original utiliza 5 puertas y la factorizada 3.
> 
> El comportamiento lógico es idéntico, aunque el coste y el retardo físicos dependen de la implementación.

> [!example] EJERCICIO 10 - COMPRENSIÓN CONCEPTUAL
> ¿Por qué puede ser útil expandir una expresión aunque aumente el número de puertas?

> [!success]- SOLUCIÓN 10
> Porque permite obtener formas normales, reconocer términos que se pueden cancelar o simplificar y adaptar una expresión a una arquitectura de puertas determinada. Expandir no es necesariamente optimizar; puede ser un paso intermedio.

> [!example] EJERCICIO 11 - BIT A BIT
> Comprueba las dos leyes distributivas con $A=1010_2$, $B=1100_2$ y $C=0011_2$, manteniendo 4 bits.

> [!success]- SOLUCIÓN 11
> Primera ley: $B\lor C=1111_2$, por lo que $A\land(B\lor C)=1010_2$. Por separado, $A\land B=1000_2$ y $A\land C=0010_2$; su OR vale $1010_2$.
> 
> Segunda ley: $B\land C=0000_2$, por lo que $A\lor(B\land C)=1010_2$. Por separado, $A\lor B=1110_2$ y $A\lor C=1011_2$; su AND vale $1010_2$.

## CONJUNTOS Y OTRAS OPERACIONES

> [!example] EJERCICIO 12 - CONJUNTOS
> Sean $A=\{1,2,3\}$, $B=\{2,4\}$ y $C=\{3,4\}$. Calcula ambos miembros de las dos leyes distributivas de conjuntos.

> [!success]- SOLUCIÓN 12
> $A\cap(B\cup C)=\{2,3\}$ y $(A\cap B)\cup(A\cap C)=\{2\}\cup\{3\}=\{2,3\}$.
> 
> $A\cup(B\cap C)=\{1,2,3,4\}$ y $(A\cup B)\cap(A\cup C)=\{1,2,3,4\}\cap\{1,2,3,4\}=\{1,2,3,4\}$.

> [!example] EJERCICIO 13 - XOR
> Demuestra que AND se distribuye respecto a XOR estudiando los casos $A=0$ y $A=1$. ¿Se cumple la propiedad inversa?

> [!success]- SOLUCIÓN 13
> En $A\land(B\oplus C)\equiv(A\land B)\oplus(A\land C)$, si $A=0$ ambos lados valen 0; si $A=1$ ambos lados valen $B\oplus C$.
> 
> XOR no es distributiva respecto a AND en general. Con $A=1$, $B=0$ y $C=1$, $A\oplus(B\land C)=1$ pero $(A\oplus B)\land(A\oplus C)=0$.
