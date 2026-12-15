---
ai: "x"
aliases: [Propiedades distributivas, Leyes distributivas, Distributive laws]
author: Mindusting
corrected: false
creationDate: 2026-12-15
headerFile: false
modificationDate: 2026-12-15
rating:
tags: [Binary, DigitalLogic, Math]
---

# PROPIEDADES DISTRIBUTIVAS

> [!seealso]- MIRA TAMBIÉN
> - [Álgebra de Boole](boolean_algebra.md)
> - [Puertas lógicas](logic_gates.md)
> - [Conectores lógicos](../../../mathematic/discrete_mathematics/logic/logical_connectives.md)
> - [Leyes de De Morgan](../../../mathematic/discrete_mathematics/logic/de_morgan_laws.md)
> - [Teoría de conjuntos](../../../mathematic/discrete_mathematics/set_theory.md)
> - [Funciones lógicas y formas canónicas](canonical_forms.md)
> - [Ejercicios y soluciones](distributive_laws_exercises.md)

> [!important] CONCEPTOS IMPORTANTES
> - ==AND es distributiva respecto a OR y OR es distributiva respecto a AND.==
> - Distribuir una operación permite expandir una expresión sin cambiar su valor de verdad.
> - Aplicar la propiedad en sentido inverso permite extraer factores comunes y puede reducir el número de puertas lógicas.
> - Una equivalencia lógica garantiza la misma salida para entradas estables, pero no necesariamente los mismos tiempos de propagación ni el mismo coste físico.

## DEFINICIÓN

La **propiedad distributiva** permite aplicar una operación a cada uno de los operandos de otra operación. En el [álgebra de Boole](boolean_algebra.md), tanto la conjunción (AND) como la disyunción (OR) se distribuyen respecto a la otra.

En el álgebra ordinaria, la multiplicación se distribuye respecto a la suma:

$$a\times(b+c)=(a\times b)+(a\times c)$$

En cambio, la suma ordinaria no se distribuye respecto a la multiplicación en general. En el álgebra de Boole sí se cumple la propiedad dual, porque el producto representa AND y la suma representa OR, no operaciones aritméticas ordinarias.

| OPERACIÓN  |  LÓGICA  | ÁLGEBRA DE BOOLE | C (LÓGICO) | C (BIT A BIT) |
|:---------- |:--------:|:----------------:|:----------:|:-------------:|
| Conjunción | $\land$  |     $\cdot$      |     &&     |       &       |
| Disyunción |  $\lor$  |       $+$        |    \|\|    |      \|       |
| Negación   | $\neg A$ |  $\overline A$   |!      |      \~       |

## DISTRIBUTIVIDAD DE AND RESPECTO A OR

> [!abstract] EQUIVALENCIA
> 
> $$\boxed{A\land(B\lor C)\equiv(A\land B)\lor(A\land C)}$$
> 
> En notación booleana:
> 
> $$A(B+C)=AB+AC$$

La expresión de la izquierda contiene una AND cuyos operandos son $A$ y la expresión completa $(B\lor C)$. Al distribuir, $A$ se combina mediante AND con cada operando interior; la OR interior pasa a ser la operación principal.

![#center](assets/and_over_or.svg)

El circuito original utiliza dos puertas de dos entradas; el expandido utiliza tres. Las dos conexiones que salen de $A$ en el segundo circuito transportan el mismo valor, no dos variables distintas.

### JUSTIFICACIÓN

Podemos considerar $A$ como una señal de habilitación:

- Si $A=0$, ambas expresiones valen $0$, porque una AND con $0$ siempre vale $0$.
- Si $A=1$, ambas expresiones se reducen a $B\lor C$, porque una AND con $1$ conserva el otro operando.

Como $A$ solo puede valer $0$ o $1$, esto demuestra la equivalencia para cualquier valor de $B$ y $C$.

> [!example] EJEMPLO
> Un usuario puede acceder si está autenticado y es administrador o moderador. Es equivalente a exigir que sea un administrador autenticado o un moderador autenticado.
> 
> ```c
> authenticated && (admin || moderator)
> (authenticated && admin) || (authenticated && moderator)
> ```

## DISTRIBUTIVIDAD DE OR RESPECTO A AND

> [!abstract] EQUIVALENCIA
> 
> $$\boxed{A\lor(B\land C)\equiv(A\lor B)\land(A\lor C)}$$
> 
> En notación booleana:
> 
> $$A+BC=(A+B)(A+C)$$

En este caso la OR se aplica a cada operando de la AND interior. Es la propiedad dual de la anterior: se obtiene intercambiando AND por OR y viceversa.

![#center](assets/or_over_and.svg)

### JUSTIFICACIÓN

- Si $A=1$, ambas expresiones valen $1$, porque una OR con $1$ siempre vale $1$.
- Si $A=0$, ambas expresiones se reducen a $B\land C$, porque una OR con $0$ conserva el otro operando.

> [!example] EJEMPLO
> Un usuario puede acceder si es administrador o si dispone simultáneamente de permisos de lectura y escritura.
> 
> ```c
> admin || (read_permission && write_permission)
> (admin || read_permission) && (admin || write_permission)
> ```

## DEMOSTRACIÓN MEDIANTE TABLAS DE VERDAD

Con tres entradas hay $2^3=8$ combinaciones. Si las columnas de salida coinciden en todas las filas, los circuitos implementan la misma función lógica.

### AND RESPECTO A OR

|  A  |  B  |  C  | $B\lor C$ | $A\land(B\lor C)$ | $A\land B$ | $A\land C$ | $(A\land B)\lor(A\land C)$ |
|:---:|:---:|:---:|:---------:|:-----------------:|:----------:|:----------:|:--------------------------:|
|  0  |  0  |  0  |     0     |         0         |     0      |     0      |             0              |
|  0  |  0  |  1  |     1     |         0         |     0      |     0      |             0              |
|  0  |  1  |  0  |     1     |         0         |     0      |     0      |             0              |
|  0  |  1  |  1  |     1     |         0         |     0      |     0      |             0              |
|  1  |  0  |  0  |     0     |         0         |     0      |     0      |             0              |
|  1  |  0  |  1  |     1     |         1         |     0      |     1      |             1              |
|  1  |  1  |  0  |     1     |         1         |     1      |     0      |             1              |
|  1  |  1  |  1  |     1     |         1         |     1      |     1      |             1              |

### OR RESPECTO A AND

|  A  |  B  |  C  | $B\land C$ | $A\lor(B\land C)$ | $A\lor B$ | $A\lor C$ | $(A\lor B)\land(A\lor C)$ |
|:---:|:---:|:---:|:----------:|:-----------------:|:---------:|:---------:|:-------------------------:|
|  0  |  0  |  0  |     0      |         0         |     0     |     0     |             0             |
|  0  |  0  |  1  |     0      |         0         |     0     |     1     |             0             |
|  0  |  1  |  0  |     0      |         0         |     1     |     0     |             0             |
|  0  |  1  |  1  |     1      |         1         |     1     |     1     |             1             |
|  1  |  0  |  0  |     0      |         1         |     1     |     1     |             1             |
|  1  |  0  |  1  |     0      |         1         |     1     |     1     |             1             |
|  1  |  1  |  0  |     0      |         1         |     1     |     1     |             1             |
|  1  |  1  |  1  |     1      |         1         |     1     |     1     |             1             |

En cada tabla, la quinta y la última columna son idénticas. Esto constituye una demostración por comprobación exhaustiva de las dos propiedades.

## FACTORIZACIÓN

Las equivalencias pueden aplicarse en ambos sentidos. Cuando pasamos de una expresión expandida a otra con un factor común, realizamos una **factorización**.

> [!example] EJEMPLO
> 
> $$\begin{aligned}
> (A\land B)\lor(A\land C)&\equiv A\land(B\lor C)\\
> (A\lor B)\land(A\lor C)&\equiv A\lor(B\land C)
> \end{aligned}$$

El factor común debe aparecer en cada término que se agrupa. Podemos utilizar la conmutatividad para identificarlo aunque los operandos estén escritos en diferente orden:

$$ (A\land B)\lor(C\land B)\equiv B\land(A\lor C) $$

### REDUCCIÓN DE PUERTAS

$$ (A\land B)\lor(A\land C)\lor(A\land D)\equiv A\land(B\lor C\lor D) $$

| IMPLEMENTACIÓN               | EXPANDIDA | FACTORIZADA |
|:---------------------------- |:---------:|:-----------:|
| Con OR de tres entradas      | 4 puertas |  2 puertas  |
| Solo puertas de dos entradas | 5 puertas |  3 puertas  |

La expresión factorizada puede reducir transistores, consumo y área. La mejora real depende de la tecnología, el fan-out (cantidad de entradas que debe alimentar una salida), las puertas disponibles y el retardo de propagación. Una reducción del número de puertas no garantiza por sí sola un circuito más rápido.

## MÚLTIPLES OPERANDOS Y EXPRESIONES COMPUESTAS

Podemos distribuir sobre una cantidad finita de operandos usando repetidamente la propiedad y la asociatividad:

$$A\land(B\lor C\lor D)\equiv(A\land B)\lor(A\land C)\lor(A\land D)$$

$$A\lor(B\land C\land D)\equiv(A\lor B)\land(A\lor C)\land(A\lor D)$$

Un operando también puede ser una expresión completa. Por ejemplo:

$$\begin{aligned}
(A\lor B)\land(C\lor D)&\equiv ((A\lor B)\land C)\lor((A\lor B)\land D)\\
&\equiv(A\land C)\lor(B\land C)\lor(A\land D)\lor(B\land D)
\end{aligned}$$

En el caso dual:

$$\begin{aligned}
(A\land B)\lor(C\land D)&\equiv ((A\land B)\lor C)\land((A\land B)\lor D)\\
&\equiv(A\lor C)\land(B\lor C)\land(A\lor D)\land(B\lor D)
\end{aligned}$$

> [!warning] ERROR FRECUENTE
> No se deben omitir las combinaciones cruzadas. Por ejemplo, $(A\lor B)\land(C\lor D)$ no equivale a $(A\land C)\lor(B\land D)$. Con $A=D=1$ y $B=C=0$, la primera vale $1$ y la segunda $0$.

## RELACIÓN CON LAS LEYES DE DE MORGAN

Las [leyes de De Morgan](../../../mathematic/discrete_mathematics/logic/de_morgan_laws.md) propagan negaciones. Las distributivas expanden o factorizan expresiones. No son la misma transformación, pero pueden combinarse.

> [!example] EJEMPLO
> $$\begin{aligned}
> &\neg((A\land B)\lor(A\land C))\\
> &\equiv\neg(A\land(B\lor C))\\
> &\equiv\neg A\lor\neg(B\lor C)\\
> &\equiv\neg A\lor(\neg B\land\neg C)
> \end{aligned}$$
> Primero extraemos el factor común $A$ y después aplicamos De Morgan dos veces.

También podemos usar la distributividad junto con la ley del complemento:

$$(A\land B)\lor(A\land\neg B)\equiv A\land(B\lor\neg B)\equiv A\land1\equiv A$$

La función original se reduce a una conexión de $A$ a la salida, desde el punto de vista lógico.

## FORMAS NORMALES

Distribuir no siempre reduce el tamaño de una expresión. Puede ser necesario expandirla para obtener una representación con estructura determinada:

- **Forma normal disyuntiva (FND o SOP):** OR de términos AND de literales (variables o sus negaciones).
- **Forma normal conjuntiva (FNC o POS):** AND de términos OR de literales.

Por ejemplo, $(A\lor B)\land C$ está en FNC y $(A\land C)\lor(B\land C)$ es una FND equivalente.

Una forma normal no tiene que ser canónica: en una forma canónica cada término contiene todas las variables de la función. Tampoco tiene que ser mínima. Para obtenerla puede ser necesario aplicar De Morgan y eliminar dobles negaciones antes de distribuir. Consultar [funciones lógicas y formas canónicas](canonical_forms.md).

## PROGRAMACIÓN

Las equivalencias se aplican a condiciones booleanas en C:

```c
// Expanded form
(x > 0 && y == 5) || (x > 0 && z == 10)

// Factored form
x > 0 && (y == 5 || z == 10)
```

> [!warning] EFECTOS SECUNDARIOS
> En C, `&&` y `||` evalúan con cortocircuito. Distribuir o factorizar puede modificar el número de evaluaciones y su orden. Las equivalencias preservan el valor lógico cuando los operandos son valores estables y se evalúan sin efectos secundarios relevantes. No se debe transformar mecánicamente una expresión que contiene llamadas con efectos secundarios, incrementos o lecturas volátiles.

Las propiedades también se cumplen bit a bit para patrones de igual anchura:

```c
(a & (b | c)) == ((a & b) | (a & c))
(a | (b & c)) == ((a | b) & (a | c))
```

En C conviene utilizar tipos enteros sin signo de anchura adecuada y tener presentes las promociones de tipos.

## TEORÍA DE CONJUNTOS

La intersección equivale a AND y la unión a OR en los predicados de pertenencia. Por tanto:

$$A\cap(B\cup C)=(A\cap B)\cup(A\cap C)$$

$$A\cup(B\cap C)=(A\cup B)\cap(A\cup C)$$

Para un elemento $x$, pertenecer a $A\cap(B\cup C)$ significa pertenecer a $A$ y al menos a uno de $B$ o $C$. Esto equivale a pertenecer a $A\cap B$ o a $A\cap C$.

## OTRAS PUERTAS LÓGICAS

No todas las operaciones son distributivas entre sí. Por ejemplo, AND se distribuye respecto a XOR:

$$ A\land(B\oplus C)\equiv(A\land B)\oplus(A\land C) $$

Si $A=0$, ambos lados valen $0$; si $A=1$, ambos lados valen $B\oplus C$.

Sin embargo, XOR no se distribuye respecto a AND en general. Con $A=1$, $B=0$ y $C=1$:

$$\begin{aligned}
1\oplus(0\land1)&=1\\
(1\oplus0)\land(1\oplus1)&=0
\end{aligned}$$

## RESUMEN

| PROPIEDAD          | EQUIVALENCIA      |
|:------------------ |:----------------- |
| AND sobre OR       | $A(B+C)=AB+AC$    |
| OR sobre AND       | $A+BC=(A+B)(A+C)$ |
| Factorización      | $AB+AC=A(B+C)$    |
| Factorización dual | $(A+B)(A+C)=A+BC$ |

## EJERCICIOS

Practicar distribución, factorización, tablas de verdad, diseño digital y programación en [ejercicios de las propiedades distributivas](distributive_laws_exercises.md).
