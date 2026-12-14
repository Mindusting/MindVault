---
ai: "x"
aliases: [Ejercicios de De Morgan, Ejercicios resueltos de De Morgan]
author: Mindusting
corrected: false
creationDate: 2026-12-14
headerFile: false
modificationDate: 2026-12-14
rating:
tags: [Math]
---

# EJERCICIOS DE LAS LEYES DE DE MORGAN

> [!seealso]- MIRA TAMBIÉN
> - [Leyes de De Morgan](de_morgan_laws.md)
> - [Chuleta](de_morgan_cheatsheet.md)
> - [Teoría de conjuntos](../set_theory.md)
> - [Cuantificadores](quantifiers.md)
> - [Ejercicios de diseño digital](../../../computer_science/binary/digital_logic_exercises.md)

> [!tip] CÓMO UTILIZAR ESTOS EJERCICIOS
> Resuelve cada ejercicio antes de desplegar su solución. Escribe los pasos intermedios, especialmente cuando una negación afecta a una expresión compuesta. Si dos fórmulas equivalentes te dan resultados distintos, revisa el cálculo o construye una tabla de verdad.

## FUNDAMENTOS

> [!example] EJERCICIO 1 - APLICACIÓN DIRECTA
> Aplica las leyes de De Morgan a las expresiones:
> 
> a) $\neg(A\land B)$
> 
> b) $\neg(X\lor Y)$
> 
> c) $\neg(R\land S)$

> [!success]- SOLUCIÓN 1
> a) $\neg A\lor\neg B$.
> 
> b) $\neg X\land\neg Y$.
> 
> c) $\neg R\lor\neg S$.
> 
> En todos los casos se niegan los dos operandos y se cambia el operador.

> [!example] EJERCICIO 2 - SENTIDO INVERSO
> Expresa cada fórmula con una única negación exterior:
> 
> a) $\neg A\land\neg B$
> 
> b) $\neg X\lor\neg Y$
> 
> c) $\neg A\lor\neg B\lor\neg C$

> [!success]- SOLUCIÓN 2
> a) $\neg(A\lor B)$.
> 
> b) $\neg(X\land Y)$.
> 
> c) $\neg(A\land B\land C)$.

> [!example] EJERCICIO 3 - NEGAR UNA FRASE COMPLETA
> Sean $P$: "la puerta está abierta" y $Q$: "la luz está encendida". Niega la afirmación "la puerta está abierta y la luz está encendida". Explica por qué "la puerta está cerrada y la luz está apagada" no es la negación correcta.

> [!success]- SOLUCIÓN 3
> $\neg(P\land Q)\equiv\neg P\lor\neg Q$: "la puerta está cerrada o la luz está apagada" (o ambas).
> 
> Contraejemplo: puerta abierta y luz apagada. La afirmación original es falsa y su negación debe ser verdadera, pero "puerta cerrada y luz apagada" también es falsa.

> [!example] EJERCICIO 4 - DEMOSTRACIÓN POR TABLA DE VERDAD
> Demuestra las equivalencias:
> 
> a) $\neg(\neg A\lor\neg B)\equiv A\land B$
> 
> b) $\neg(\neg A\land\neg B)\equiv A\lor B$

> [!success]- SOLUCIÓN 4
> 
> | A | B | $\neg(\neg A\lor\neg B)$ | $A\land B$ | $\neg(\neg A\land\neg B)$ | $A\lor B$ |
> |:-:|:-:|:-:|:-:|:-:|:-:|
> | 0 | 0 | 0 | 0 | 0 | 0 |
> | 0 | 1 | 0 | 0 | 1 | 1 |
> | 1 | 0 | 0 | 0 | 1 | 1 |
> | 1 | 1 | 1 | 1 | 1 | 1 |
> 
> En cada pareja las columnas finales coinciden en todas las asignaciones.

> [!example] EJERCICIO 5 - CONTRAEJEMPLOS
> Indica cuáles son equivalencias válidas. Si alguna no lo es, encuentra una asignación que la refute.
> 
> a) $\neg(A\land B)\equiv\neg A\lor\neg B$
> 
> b) $\neg(A\lor B)\equiv\neg A\lor\neg B$
> 
> c) $\neg(\neg A\land\neg B)\equiv A\lor B$
> 
> d) $\neg(A\land\neg B)\equiv\neg A\land B$

> [!success]- SOLUCIÓN 5
> a) Verdadera: De Morgan.
> 
> b) Falsa: con $A=1,B=0$, el lado izquierdo vale 0 y el derecho vale 1.
> 
> c) Verdadera: De Morgan y doble negación.
> 
> d) Falsa: con $A=B=0$, el lado izquierdo vale 1 y el derecho vale 0. La expresión equivalente correcta es $\neg A\lor B$.

## DOBLE NEGACIÓN Y EXPRESIONES COMPUESTAS

> [!example] EJERCICIO 6 - DOBLE NEGACIÓN
> Simplifica:
> 
> a) $\neg\neg A$
> 
> b) $\neg\neg\neg A$
> 
> c) $\neg(A\lor\neg B)$
> 
> d) $\neg(\neg A\land\neg B)$

> [!success]- SOLUCIÓN 6
> a) $A$.
> 
> b) $\neg A$.
> 
> c) $\neg A\land\neg\neg B\equiv\neg A\land B$.
> 
> d) $\neg\neg A\lor\neg\neg B\equiv A\lor B$.

> [!example] EJERCICIO 7 - VARIOS OPERANDOS
> Transforma a forma normal de negación:
> 
> a) $\neg(A\lor B\lor C)$
> 
> b) $\neg(A\land B\land C\land D)$
> 
> c) $\neg(\neg A\lor B\lor\neg C)$
> 
> d) $\neg(A\land\neg B\land C\land\neg D)$

> [!success]- SOLUCIÓN 7
> a) $\neg A\land\neg B\land\neg C$.
> 
> b) $\neg A\lor\neg B\lor\neg C\lor\neg D$.
> 
> c) $\neg\neg A\land\neg B\land\neg\neg C\equiv A\land\neg B\land C$.
> 
> d) $\neg A\lor\neg\neg B\lor\neg C\lor\neg\neg D\equiv\neg A\lor B\lor\neg C\lor D$.

> [!example] EJERCICIO 8 - EXPRESIONES ANIDADAS
> Transforma a forma normal de negación:
> 
> a) $\neg(A\lor(B\land C))$
> 
> b) $\neg(A\land(B\lor\neg C))$
> 
> c) $\neg((A\lor B)\land(C\lor D))$
> 
> d) $\neg((\neg A\land B)\lor(C\land\neg D))$

> [!success]- SOLUCIÓN 8
> a) $\neg A\land\neg(B\land C)\equiv\neg A\land(\neg B\lor\neg C)$.
> 
> b) $\neg A\lor\neg(B\lor\neg C)\equiv\neg A\lor(\neg B\land C)$.
> 
> c) $\neg(A\lor B)\lor\neg(C\lor D)\equiv(\neg A\land\neg B)\lor(\neg C\land\neg D)$.
> 
> d) $\neg(\neg A\land B)\land\neg(C\land\neg D)\equiv(A\lor\neg B)\land(\neg C\lor D)$.

> [!example] EJERCICIO 9 - ALCANCE Y PARÉNTESIS
> ¿Son equivalentes $\neg A\land(\neg B\lor C)$ y $(\neg A\land\neg B)\lor C$? Justifica la respuesta. ¿Cuál es la forma normal de negación de $\neg(A\lor(B\land\neg C))$?

> [!success]- SOLUCIÓN 9
> No son equivalentes: con $A=B=C=1$, la primera vale 0 y la segunda vale 1. La forma correcta es la primera:
> 
> $$\neg A\land\neg(B\land\neg C)\equiv\neg A\land(\neg B\lor C)$$

> [!example] EJERCICIO 10 - RETO DE DOBLE NEGACIÓN ANIDADA
> Transforma a FNN:
> 
> a) $\neg(A\lor\neg(B\land(C\lor\neg D)))$
> 
> b) $\neg(A\land\neg(B\lor(C\land\neg D)))$
> 
> c) $\neg((A\lor\neg B)\land(\neg C\lor D))$

> [!success]- SOLUCIÓN 10
> a) $\neg A\land\neg\neg(B\land(C\lor\neg D))\equiv\neg A\land B\land(C\lor\neg D)$.
> 
> b) $\neg A\lor\neg\neg(B\lor(C\land\neg D))\equiv\neg A\lor B\lor(C\land\neg D)$.
> 
> c) $\neg(A\lor\neg B)\lor\neg(\neg C\lor D)\equiv(\neg A\land B)\lor(C\land\neg D)$.
> 
> En a) y b) se cancela la doble negación del bloque interior; no se cambian sus operadores.

## TEORÍA DE CONJUNTOS

> [!example] EJERCICIO 11 - TRANSFORMACIÓN SIMBÓLICA
> Aplica De Morgan y elimina complementos dobles:
> 
> a) $(A\cup B)^c$
> 
> b) $(A\cap B)^c$
> 
> c) $(A\cup B^c\cup C)^c$
> 
> d) $(A\cap(B\cup C))^c$

> [!success]- SOLUCIÓN 11
> a) $A^c\cap B^c$.
> 
> b) $A^c\cup B^c$.
> 
> c) $A^c\cap(B^c)^c\cap C^c=A^c\cap B\cap C^c$.
> 
> d) $A^c\cup(B\cup C)^c=A^c\cup(B^c\cap C^c)$.

> [!example] EJERCICIO 12 - OPERACIONES ENTRE CONJUNTOS
> Sean $U=\{1,2,3,4,5,6,7,8,9,10\}$, $A=\{1,2,3,4,5\}$ y $B=\{4,5,6,7\}$.
> 
> Calcula las nueve expresiones y comprueba las dos leyes de De Morgan:
> 
> a) $A\cup B$; b) $A\cap B$; c) $A\triangle B$;
> 
> d) $A^c$; e) $B^c$; f) $(A\cup B)^c$;
> 
> g) $A^c\cap B^c$; h) $(A\cap B)^c$; i) $A^c\cup B^c$.

> [!success]- SOLUCIÓN 12
> 
> | APARTADO | RESULTADO |
> |:---:|:---|
> | a | $\{1,2,3,4,5,6,7\}$ |
> | b | $\{4,5\}$ |
> | c | $\{1,2,3,6,7\}$ |
> | d | $\{6,7,8,9,10\}$ |
> | e | $\{1,2,3,8,9,10\}$ |
> | f | $\{8,9,10\}$ |
> | g | $\{8,9,10\}$ |
> | h | $\{1,2,3,6,7,8,9,10\}$ |
> | i | $\{1,2,3,6,7,8,9,10\}$ |
> 
> f=g y h=i. Para h se complementa $\{4,5\}$ (la intersección), no la unión.

> [!example] EJERCICIO 13 - REPASO DE INTERSECCIÓN Y COMPLEMENTO
> Sean $U=\{0,1,2,3,4,5,6,7\}$, $A=\{0,1,2,3\}$ y $B=\{2,3,4,5\}$.
> 
> a) $A\cap B$; b) $(A\cap B)^c$; c) $A^c\cup B^c$; d) $A\triangle B$.

> [!success]- SOLUCIÓN 13
> a) $\{2,3\}$.
> 
> b) $\{0,1,4,5,6,7\}$.
> 
> c) $\{4,5,6,7\}\cup\{0,1,6,7\}=\{0,1,4,5,6,7\}$.
> 
> d) $\{0,1,4,5\}$. A diferencia de b), no contiene los elementos exteriores a ambos conjuntos.

> [!example] EJERCICIO 14 - DEMOSTRACIÓN POR PERTENENCIA
> Demuestra $(A\cup B)^c=A^c\cap B^c$ razonando sobre un elemento arbitrario $x\in U$.

> [!success]- SOLUCIÓN 14
> 
> $$\begin{aligned}
> x\in(A\cup B)^c&\iff\neg(x\in A\lor x\in B)\\
> &\iff(x\notin A\land x\notin B)\\
> &\iff x\in A^c\cap B^c
> \end{aligned}$$
> 
> Como esto se cumple para cualquier $x$ del universo común, los dos conjuntos son iguales.

## CUANTIFICADORES Y LENGUAJE NATURAL

> [!example] EJERCICIO 15 - COMPARACIONES
> Distribuye las negaciones y simplifica:
> 
> a) $\neg(\forall x\in\mathbb Z,\ x>5)$
> 
> b) $\neg(\exists x\in\mathbb Z,\ x=0)$
> 
> c) $\neg(\forall x\in\mathbb R,\ x\neq2)$
> 
> d) $\neg(\exists x\in\mathbb R,\ x\geq10)$

> [!success]- SOLUCIÓN 15
> a) $\exists x\in\mathbb Z,\ x\leq5$.
> 
> b) $\forall x\in\mathbb Z,\ x\neq0$.
> 
> c) $\exists x\in\mathbb R,\ x=2$.
> 
> d) $\forall x\in\mathbb R,\ x<10$.
> 
> Se conserva el dominio en todos los casos. No se pregunta si las afirmaciones son verdaderas, sino por expresiones equivalentes a sus negaciones.

> [!example] EJERCICIO 16 - TRADUCCIÓN Y NEGACIÓN
> Define $P(x)$ y su dominio en cada apartado. Escribe la afirmación original y su negación en notación matemática; traduce después la negación al lenguaje natural sin utilizar "No es cierto que...".
> 
> a) Todos los procesadores funcionan correctamente.
> 
> b) Existe al menos un archivo cifrado.
> 
> c) Todos los usuarios tienen permisos de administrador.
> 
> d) Existe al menos un dispositivo sin conexión a Internet.
> 
> e) Ningún programa contiene errores.
> 
> f) No todos los interruptores están encendidos.

> [!success]- SOLUCIÓN 16
> Los dominios son, respectivamente, los procesadores, archivos, usuarios, dispositivos, programas e interruptores del contexto.
> 
> | APARTADO | $P(x)$ | ORIGINAL | NEGACIÓN | TRADUCCIÓN |
> |:---:|:---|:---|:---|:---|
> | a | Funciona bien | $\forall x,P(x)$ | $\exists x,\neg P(x)$ | Al menos un procesador no funciona correctamente. |
> | b | Está cifrado | $\exists x,P(x)$ | $\forall x,\neg P(x)$ | Ningún archivo está cifrado. |
> | c | Tiene permisos | $\forall x,P(x)$ | $\exists x,\neg P(x)$ | Al menos un usuario no tiene permisos de administrador. |
> | d | Tiene conexión | $\exists x,\neg P(x)$ | $\forall x,P(x)$ | Todos los dispositivos tienen conexión a Internet. |
> | e | Contiene errores | $\forall x,\neg P(x)$ | $\exists x,P(x)$ | Al menos un programa contiene errores. |
> | f | Está encendido | $\neg(\forall x,P(x))$ | $\forall x,P(x)$ | Todos los interruptores están encendidos. |
> 
> En f), la frase original ya contiene una negación exterior. La segunda negación se cancela con la primera.

> [!example] EJERCICIO 17 - TODOS, ALGUNOS Y NINGUNO
> Hay cuatro interruptores y los cuatro están apagados. Indica si las afirmaciones son verdaderas o falsas:
> 
> a) Todos están encendidos.
> 
> b) No todos están encendidos.
> 
> c) Ninguno está encendido.
> 
> d) Existe al menos uno encendido.
> 
> e) Existe al menos uno apagado.
> 
> f) No todos están apagados.

> [!success]- SOLUCIÓN 17
> a) Falsa; b) verdadera; c) verdadera; d) falsa; e) verdadera; f) falsa.
> 
> b) y c) pueden ser verdaderas a la vez. "No todos" exige que exista al menos un contraejemplo, no que exista también un elemento que cumpla.

> [!example] EJERCICIO 18 - NEGAR AFIRMACIONES YA NEGADAS
> Representa y niega las frases (especifica el predicado y su dominio):
> 
> a) No todos los números reales son positivos.
> 
> b) Ningún archivo está cifrado.
> 
> c) No todos los programas contienen errores.
> 
> d) Existe al menos un usuario sin contraseña.

> [!success]- SOLUCIÓN 18
> a) $P(x):x>0$, dominio $\mathbb R$. Original: $\neg(\forall x,P(x))$. Negación: $\forall x,P(x)$, es decir, todos los reales son positivos (afirmación falsa).
> 
> b) $P(x)$: está cifrado, dominio de archivos. Original: $\forall x,\neg P(x)$. Negación: $\exists x,P(x)$, al menos un archivo está cifrado.
> 
> c) $P(x)$: contiene errores, dominio de programas. Original: $\neg(\forall x,P(x))$. Negación: $\forall x,P(x)$, todos los programas contienen errores.
> 
> d) $P(x)$: tiene contraseña, dominio de usuarios. Original: $\exists x,\neg P(x)$. Negación: $\forall x,P(x)$, todos los usuarios tienen contraseña.

> [!example] EJERCICIO 19 - CUANTIFICADORES ANIDADOS
> Distribuye las negaciones conservando el orden de los cuantificadores:
> 
> a) $\neg(\forall x,\exists y,P(x,y))$
> 
> b) $\neg(\exists x,\forall y,P(x,y))$
> 
> c) $\neg(\forall x,\exists y,\forall z,P(x,y,z))$
> 
> d) $\neg(\forall x,\exists y,(P(x,y)\land\neg Q(x,y)))$

> [!success]- SOLUCIÓN 19
> a) $\exists x,\forall y,\neg P(x,y)$.
> 
> b) $\forall x,\exists y,\neg P(x,y)$.
> 
> c) $\exists x,\forall y,\exists z,\neg P(x,y,z)$.
> 
> d) $\exists x,\forall y,\neg(P(x,y)\land\neg Q(x,y))\equiv\exists x,\forall y,(\neg P(x,y)\lor Q(x,y))$.

> [!example] EJERCICIO 20 - CONTRAEJEMPLO Y DOMINIO VACÍO
> a) Si no todos los elementos cumplen $P$, ¿podemos asegurar que alguno sí lo cumple? Justifica.
> 
> b) Si el dominio es vacío, ¿qué valores tienen $\forall x,P(x)$ y $\exists x,P(x)$? ¿Se conserva De Morgan?

> [!success]- SOLUCIÓN 20
> a) No. Sea $D=\{1,2,3\}$ y $P(x)$ la condición $x<0$. Todos incumplen, así que "no todos cumplen" es verdadera, aunque ninguno cumple.
> 
> b) La universal es verdadera por vacuidad y la existencial es falsa. $\neg\forall x,P(x)$ y $\exists x,\neg P(x)$ son ambas falsas; $\neg\exists x,P(x)$ y $\forall x,\neg P(x)$ son ambas verdaderas.

## ÁLGEBRA DE BOOLE Y BINARIO

> [!example] EJERCICIO 21 - NOTACIÓN BOOLEANA
> Simplifica manteniendo la notación de suma, producto y barra superior:
> 
> a) $\overline{A+B}$
> 
> b) $\overline{\overline A\cdot B}$
> 
> c) $\overline{(A+B)\cdot(C+\overline D)}$
> 
> d) $\overline{\overline A+\overline B+\overline C}$

> [!success]- SOLUCIÓN 21
> a) $\overline A\cdot\overline B$.
> 
> b) $A+\overline B$.
> 
> c) $\overline{(A+B)}+\overline{(C+\overline D)}=(\overline A\cdot\overline B)+(\overline C\cdot D)$.
> 
> d) $A\cdot B\cdot C$.

> [!example] EJERCICIO 22 - OPERACIONES DE 8 BITS
> 
> ```text
> A = 10101100
> B = 01101010
> ```
> 
> Calcula `~(A & B)`, `~A | ~B`, `~(A | B)` y `~A & ~B`. Conserva los 8 bits.

> [!success]- SOLUCIÓN 22
> 
> ```text
> A & B    = 00101000
> ~(A & B) = 11010111
> ~A       = 01010011
> ~B       = 10010101
> ~A | ~B  = 11010111
> A | B    = 11101110
> ~(A | B) = 00010001
> ~A & ~B  = 00010001
> ```
> 
> Los resultados coinciden por parejas. En C, convertir el resultado a `uint8_t` para conservar los ocho bits bajos.

> [!example] EJERCICIO 23 - NUEVOS PATRONES BINARIOS
> Repite las cuatro operaciones anteriores con `A = 11010010` y `B = 10100110`.

> [!success]- SOLUCIÓN 23
> 
> ```text
> A & B    = 10000010
> ~(A & B) = 01111101
> ~A       = 00101101
> ~B       = 01011001
> ~A | ~B  = 01111101
> A | B    = 11110110
> ~(A | B) = 00001001
> ~A & ~B  = 00001001
> ```

## PROGRAMACIÓN

> [!example] EJERCICIO 24 - COMPARACIONES EN C
> Reescribe las expresiones eliminando los operadores `!` independientes. Todas las variables son enteras.
> 
> ```c
> // A
> !(x > 5 && y < 10)
> // B
> !(x == 0 || y == 0)
> // C
> !(x >= 10 || y <= 5)
> ```

> [!success]- SOLUCIÓN 24
> 
> ```c
> // A
> x <= 5 || y >= 10
> // B
> x != 0 && y != 0
> // C
> x < 10 && y > 5
> ```

> [!example] EJERCICIO 25 - CONDICIONES ANIDADAS EN C
> Elimina los operadores `!` independientes (variables enteras). Escribe los pasos intermedios.
> 
> ```c
> // A
> !(x > 0 && (y < 10 || z == 5))
> // B
> !((a == 0 && b != 0) || c > 10)
> // C
> !((x > 5 && y <= 3) || (z != 0 && w == 1))
> // D
> !(x > 0 && (y == 0 || z < 5))
> ```

> [!success]- SOLUCIÓN 25
> 
> ```c
> // A
> !(x > 0) || !(y < 10 || z == 5)
> x <= 0 || (y >= 10 && z != 5)
> 
> // B
> !(a == 0 && b != 0) && !(c > 10)
> (a != 0 || b == 0) && c <= 10
> 
> // C
> !(x > 5 && y <= 3) && !(z != 0 && w == 1)
> (x <= 5 || y > 3) && (z == 0 || w != 1)
> 
> // D
> !(x > 0) || !(y == 0 || z < 5)
> x <= 0 || (y != 0 && z >= 5)
> ```
> 
> En A y D no se debe olvidar negar la expresión compuesta de la derecha.

> [!example] EJERCICIO 26 - CUANTIFICADORES EN PYTHON
> ¿Qué funciones son equivalentes para cualquier lista de booleanos, incluida la lista vacía?
> 
> ```python
> def function_a(values):
>     return not all(values)
> 
> def function_b(values):
>     return all(not x for x in values)
> 
> def function_c(values):
>     return any(not x for x in values)
> 
> def function_d(values):
>     return not any(values)
> ```

> [!success]- SOLUCIÓN 26
> `function_a` equivale a `function_c`: negar que todos sean verdaderos equivale a que alguno sea falso.
> 
> `function_b` equivale a `function_d`: todos son falsos si y solo si no existe ninguno verdadero.
> 
> | LISTA | a | b | c | d |
> |:---|:-:|:-:|:-:|:-:|
> | `[]` | F | V | F | V |
> | `[True, True]` | F | F | F | F |
> | `[True, False]` | V | F | V | F |
> | `[False, False]` | V | V | V | V |

## CIRCUITOS DIGITALES

> [!example] EJERCICIO 27 - SIMETRÍA DE LAS PUERTAS
> Identifica la puerta equivalente a cada expresión:
> 
> a) $\operatorname{NAND}(\neg A,\neg B)$
> 
> b) $\operatorname{NOR}(\neg A,\neg B)$
> 
> c) $\neg\operatorname{NAND}(\neg A,\neg B)$
> 
> d) $\neg\operatorname{NOR}(\neg A,\neg B)$

> [!success]- SOLUCIÓN 27
> a) OR: $\neg(\neg A\land\neg B)\equiv A\lor B$.
> 
> b) AND: $\neg(\neg A\lor\neg B)\equiv A\land B$.
> 
> c) NOR: es la negación de a).
> 
> d) NAND: es la negación de b).

> [!example] EJERCICIO 28 - CONSTRUIR PUERTAS UNIVERSALES
> Construye NOT, AND y OR utilizando exclusivamente puertas NAND. Repite el ejercicio utilizando exclusivamente NOR. Indica cuántas puertas son necesarias si se puede reutilizar la salida de una misma puerta.

> [!success]- SOLUCIÓN 28
> 
> ```text
> Solo NAND:
> NOT = NAND(A, A)                 (1 puerta)
> T   = NAND(A, B)
> AND = NAND(T, T)                 (2 puertas)
> OR  = NAND(NAND(A,A), NAND(B,B)) (3 puertas)
> 
> Solo NOR:
> NOT = NOR(A, A)                  (1 puerta)
> T   = NOR(A, B)
> OR  = NOR(T, T)                  (2 puertas)
> AND = NOR(NOR(A,A), NOR(B,B))    (3 puertas)
> ```
> 
> En los circuitos de dos puertas, $T$ es una única señal que se conecta a las dos entradas de la segunda puerta. Los de tres puertas aplican De Morgan directamente.

## COMPRENSIÓN CONCEPTUAL

> [!example] EJERCICIO 29 - EXPLICAR LAS LEYES
> a) ¿Por qué negar una conjunción exige cambiar AND por OR al distribuir la negación?
> 
> b) ¿Por qué negar ambas entradas de una AND no equivale a negar su salida?
> 
> c) ¿Cómo se relacionan los cuantificadores con AND y OR?
> 
> d) ¿Qué diferencia hay entre "no todos cumplen" y "ninguno cumple"?

> [!success]- SOLUCIÓN 29
> a) AND exige que todas las condiciones sean verdaderas. Al negar esa exigencia, basta que al menos una sea falsa, lo que se expresa con OR entre las condiciones negadas. Para OR sucede lo contrario: su negación exige que todas sean falsas.
> 
> b) La inversión de entradas produce $\neg A\land\neg B$ (NOR respecto a $A,B$); la inversión de salida produce $\neg(A\land B)$ (NAND). Con $A=1,B=0$, la primera vale 0 y la segunda 1.
> 
> c) En un dominio finito, el universal es una conjunción de todos los casos del predicado y el existencial una disyunción de todos esos casos. En dominios infinitos se mantiene la interpretación de todos/al menos uno, no una fórmula finita que los enumere.
> 
> d) "No todos" asegura que existe un elemento que incumple, pero no dice si alguno cumple. "Ninguno" indica que todos incumplen. En un dominio no vacío con todos falsos, ambas frases son verdaderas.

> [!example] EJERCICIO 30 - RETO DE REPASO
> Sea $D=\{1,2,3\}$, $P(x): x>1$ y $Q(x): x=3$.
> 
> a) Niega $\forall x\in D,\ (P(x)\land\neg Q(x))$ y lleva el resultado hasta los predicados individuales.
> 
> b) Calcula el valor de verdad de la afirmación original y de la negación usando el dominio.
> 
> c) Si $A=\{x\in D:P(x)\}$ y $B=\{x\in D:Q(x)\}$, calcula $(A\cap B^c)^c$ y comprueba si coincide con $A^c\cup B$.

> [!success]- SOLUCIÓN 30
> a) $\exists x\in D,\ \neg(P(x)\land\neg Q(x))\equiv\exists x\in D,\ (\neg P(x)\lor Q(x))$.
> 
> b) La original es falsa (por ejemplo, $x=1$ no satisface $P$). La negación es verdadera (la satisface $x=1$ y también $x=3$).
> 
> c) $A=\{2,3\}$, $B=\{3\}$, $B^c=\{1,2\}$, $A\cap B^c=\{2\}$ y $(A\cap B^c)^c=\{1,3\}$. Por otra parte, $A^c\cup B=\{1\}\cup\{3\}=\{1,3\}$. Se cumple la ley.
