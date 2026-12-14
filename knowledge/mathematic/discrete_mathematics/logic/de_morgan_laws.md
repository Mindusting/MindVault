---
ai: "x"
aliases: [Leyes de De Morgan, De Morgan's laws]
author: Mindusting
corrected: false
creationDate: 2026-12-14
headerFile: false
modificationDate: 2026-12-14
rating:
tags: [Math]
---

# LEYES DE DE MORGAN

> [!seealso]- MIRA TAMBIÉN
> - [Conectores lógicos](logical_connectives.md)
> - [Tablas de verdad](truth_tables.md)
> - [Cuantificadores](quantifiers.md)
> - [Teoría de conjuntos](../set_theory.md)
> - [Álgebra de Boole](../../../computer_science/binary/logic/boolean_algebra.md)
> - [Puertas lógicas](../../../computer_science/binary/logic/logic_gates.md)
> - [Chuleta de las leyes de De Morgan](de_morgan_cheatsheet.md)
> - [Ejercicios de las leyes de De Morgan](de_morgan_exercises.md)

> [!important] CONCEPTOS IMPORTANTES
> - ==🟠Negar una expresión completa significa invertir su valor de verdad, no negar únicamente sus variables.==
> - Al distribuir una negación sobre AND u OR se deben negar **todos** los operandos e intercambiar AND por OR, o viceversa.
> - Un operando puede ser una expresión compuesta; los paréntesis indican su alcance.
> - Dos negaciones consecutivas se cancelan en lógica clásica.
> - Las mismas leyes aparecen en conjuntos, cuantificadores, álgebra de Boole, programación y electrónica digital.

## DEFINICIÓN

Las **leyes de De Morgan** son dos equivalencias de la lógica clásica que permiten transformar una negación aplicada a una conjunción o disyunción en una expresión equivalente. Una equivalencia lógica ($\equiv$) indica que las expresiones tienen el mismo valor de verdad para cualquier asignación de sus variables. No indica que los dos lados tengan siempre valor verdadero.

|  SÍMBOLO   | NOMBRE           | CONDICIÓN PARA SER VERDADERO                |
|:----------:|:---------------- |:------------------------------------------- |
|  $\neg A$  | Negación (NOT)   | $A$ es falsa.                               |
| $A\land B$ | Conjunción (AND) | Ambas son verdaderas.                       |
| $A\lor B$  | Disyunción (OR)  | Al menos una es verdadera, incluidas ambas. |

> [!abstract] FÓRMULAS
> 
> $$\neg(A\land B)\equiv\neg A\lor\neg B$$
> 
> $$\neg(A\lor B)\equiv\neg A\land\neg B$$
> 
> - $A$ y $B$: proposiciones o expresiones proposicionales completas.
> - $\neg$: negación del valor de verdad del operando.
> - $\equiv$: equivalencia lógica (también se utiliza $\iff$ en las identidades de lógica).

Las dos leyes se pueden aplicar en ambos sentidos. Por ejemplo, $\neg A\land\neg B\equiv\neg(A\lor B)$ permite reunir dos negaciones en una sola.

## NEGACIÓN DE UNA CONJUNCIÓN

Una conjunción exige que **todas** sus condiciones se cumplan. Su negación es verdadera cuando la conjunción es falsa, es decir, cuando **al menos una** de las condiciones falla. No hace falta que fallen todas.

> [!example] EJEMPLO - DINERO Y TIEMPO
> $A$: tengo dinero. $B$: tengo tiempo.
> 
> - $A\land B$: tengo dinero y tiempo.
> - $\neg(A\land B)$: no es cierto que tenga dinero y tiempo a la vez.
> - $\neg A\lor\neg B$: no tengo dinero o no tengo tiempo (o me faltan ambos).
> 
> Si tengo dinero pero no tengo tiempo, la afirmación original es falsa y su negación es verdadera.

## NEGACIÓN DE UNA DISYUNCIÓN

Una disyunción inclusiva exige que **al menos una** condición se cumpla. Su negación es verdadera únicamente cuando **ninguna** condición se cumple: todas son falsas.

> [!example] EJEMPLO - ORDENADOR Y TELÉFONO
> $A$: tengo un ordenador. $B$: tengo un teléfono.
> 
> - $A\lor B$: tengo ordenador o teléfono (o ambos).
> - $\neg(A\lor B)$: no tengo ninguno de los dos.
> - $\neg A\land\neg B$: no tengo ordenador y no tengo teléfono.

El cambio de operador no es una regla arbitraria: es la consecuencia de negar los requisitos de verdad. Negar "todas" da "al menos una no"; negar "al menos una" da "ninguna".

## DEMOSTRACIÓN MEDIANTE TABLAS DE VERDAD

Para demostrar una equivalencia proposicional basta comparar las columnas finales de todas las asignaciones posibles. Con dos variables existen $2^2=4$ asignaciones. Usaremos $0$ para falso y $1$ para verdadero.

### NEGACIÓN DE AND

| $A$ | $B$ | $A\land B$ | $\neg(A\land B)$ | $\neg A$ | $\neg B$ | $\neg A\lor\neg B$ |
|:---:|:---:|:----------:|:----------------:|:--------:|:--------:|:------------------:|
|  0  |  0  |     0      |      **1**       |    1     |    1     |       **1**        |
|  0  |  1  |     0      |      **1**       |    1     |    0     |       **1**        |
|  1  |  0  |     0      |      **1**       |    0     |    1     |       **1**        |
|  1  |  1  |     1      |      **0**       |    0     |    0     |       **0**        |

### NEGACIÓN DE OR

| $A$ | $B$ | $A\lor B$ | $\neg(A\lor B)$ | $\neg A$ | $\neg B$ | $\neg A\land\neg B$ |
|:---:|:---:|:---------:|:---------------:|:--------:|:--------:|:-------------------:|
|  0  |  0  |     0     |      **1**      |    1     |    1     |        **1**        |
|  0  |  1  |     1     |      **0**      |    1     |    0     |        **0**        |
|  1  |  0  |     1     |      **0**      |    0     |    1     |        **0**        |
|  1  |  1  |     1     |      **0**      |    0     |    0     |        **0**        |

En cada tabla las dos columnas destacadas coinciden en todas las filas; quedan demostradas las dos equivalencias.

### CONTRAEJEMPLOS Y ALCANCE DE LA NEGACIÓN

Para refutar una supuesta equivalencia basta una asignación donde los resultados difieran.

> [!example] EJEMPLO - NEGAR LAS ENTRADAS NO ES NEGAR LA SALIDA
> Tomamos $A=1$ y $B=0$.
> 
> $$\neg(A\land B)=\neg(1\land0)=1$$
> 
> $$\neg A\land\neg B=0\land1=0$$
> 
> No son equivalentes: la primera expresión niega la salida de AND (NAND); la segunda aplica AND a las entradas invertidas (NOR respecto a las entradas originales).

> [!warning] ERROR FRECUENTE
> Cambiar únicamente los operandos o únicamente el operador no basta. La negación exterior se aplica al resultado de toda la expresión, y para distribuirla correctamente hay que realizar ambas transformaciones.

## DOBLE NEGACIÓN Y MÚLTIPLES OPERANDOS

> [!abstract] DOBLE NEGACIÓN
> 
> $$\neg\neg A\equiv A$$

Dos negaciones se anulan; tres equivalen a una. También se aplica a expresiones compuestas: $\neg\neg(A\lor B)\equiv A\lor B$. En ese caso no se modifica el operador interior.

Gracias a la asociatividad podemos extender De Morgan a cualquier cantidad finita de operandos:

$$\neg(A_1\land\cdots\land A_n)\equiv\neg A_1\lor\cdots\lor\neg A_n$$

$$\neg(A_1\lor\cdots\lor A_n)\equiv\neg A_1\land\cdots\land\neg A_n$$

> [!example] EJEMPLO
> 
> $$\begin{aligned}
> \neg(\neg A\lor B\lor\neg C)&\equiv\neg\neg A\land\neg B\land\neg\neg C\\
> &\equiv A\land\neg B\land C
> \end{aligned}$$
> 
> Primero cambiamos todos los operadores de la cadena OR por AND; después eliminamos las dobles negaciones. Son dos pasos distintos.

## EXPRESIONES COMPUESTAS Y FORMA NORMAL DE NEGACIÓN

Una expresión puede contener otras expresiones como operandos. Para aplicar las leyes sin perder el alcance, se identifica el operador principal que está bajo la negación y se consideran sus operandos como unidades completas.

> [!abstract] PROCEDIMIENTO
> 1. Identificar el operador principal dentro de los paréntesis negados.
> 2. Intercambiar $\land$ por $\lor$ o $\lor$ por $\land$.
> 3. Escribir una negación delante de **cada operando completo**, conservando los paréntesis.
> 4. Cancelar dobles negaciones y repetir donde aún haya una negación de una expresión compuesta.
> 5. Comprobar que cada paso conserva el valor de verdad.

> [!example] EJEMPLO - EXPRESIÓN ANIDADA
> 
> $$\begin{aligned}
> &\neg(A\lor(B\land\neg C))\\
> &\equiv\neg A\land\neg(B\land\neg C)\\
> &\equiv\neg A\land(\neg B\lor\neg\neg C)\\
> &\equiv\neg A\land(\neg B\lor C)
> \end{aligned}$$
> 
> El segundo operando de OR es todo $(B\land\neg C)$, no solo $B$.

```text
   NOT            AND
    |            /   \
    OR         NOT    OR
   /  \         |    /  \
  A   AND       A  NOT   C
      / \                |
     B  NOT              B
         |
         C
Original        Resultado
```

La **forma normal de negación** (FNN, *Negation Normal Form* o NNF) de una fórmula proposicional es una expresión que contiene únicamente AND, OR y negaciones directamente aplicadas a variables proposicionales (también se pueden admitir constantes de verdad). Si existen implicaciones o bicondicionales, primero se eliminan mediante sus equivalencias. La FNN no tiene por qué ser la expresión más corta ni estar en forma normal conjuntiva o disyuntiva.

> [!example] EJEMPLO - DOS NEGACIONES SOBRE UN BLOQUE
> 
> $$\begin{aligned}
> &\neg(A\land\neg(B\lor(C\land\neg D)))\\
> &\equiv\neg A\lor\neg\neg(B\lor(C\land\neg D))\\
> &\equiv\neg A\lor(B\lor(C\land\neg D))
> \end{aligned}$$
> 
> No debemos intercambiar el OR interior: las dos negaciones que lo afectaban se han cancelado.

> [!warning] PARÉNTESIS
> $\neg A\land(\neg B\lor C)$ no equivale a $(\neg A\land\neg B)\lor C$. Con $A=1$, $B=1$ y $C=1$, la primera vale 0 y la segunda vale 1. En general NOT tiene prioridad sobre AND y AND sobre OR; conservar los paréntesis evita cambiar el significado.

## TEORÍA DE CONJUNTOS

Las operaciones entre [conjuntos](../set_theory.md) pueden interpretarse como operaciones lógicas sobre la pertenencia de un elemento $x$.

| OPERACIÓN          | CONDICIÓN DE PERTENENCIA        | OPERADOR |
|:------------------ |:------------------------------- |:--------:|
| $A\cup B$          | $x\in A\lor x\in B$             |    OR    |
| $A\cap B$          | $x\in A\land x\in B$            |   AND    |
| $A^c=U\setminus A$ | $x\notin A$, con $x\in U$       |   NOT    |
| $A\triangle B$     | $x$ pertenece exactamente a uno |   XOR    |

> [!abstract] FÓRMULAS
> Dados $A,B\subseteq U$, con un mismo universo $U$:
> 
> $$(A\cap B)^c=A^c\cup B^c$$
> 
> $$(A\cup B)^c=A^c\cap B^c$$
> 
> $$(A^c)^c=A$$

Para justificar la primera ley, sea $x\in U$:

$$\begin{aligned}
x\in(A\cap B)^c&\iff\neg(x\in A\land x\in B)\\
&\iff(x\notin A\lor x\notin B)\\
&\iff x\in A^c\cup B^c
\end{aligned}$$

Para la segunda, se sigue el mismo razonamiento intercambiando unión e intersección. Como las pertenencias coinciden para todos los elementos de $U$, los conjuntos son iguales.

> [!example] EJEMPLO - OPERACIONES CON CONJUNTOS
> Sean $U=\{1,2,3,4,5,6,7,8\}$, $A=\{1,2,3,4\}$ y $B=\{3,4,5,6\}$.
> 
> | OPERACIÓN                 | RESULTADO         |
> |:------------------------- |:----------------- |
> | $A\cup B$                 | $\{1,2,3,4,5,6\}$ |
> | $A\cap B$                 | $\{3,4\}$         |
> | $A\triangle B$            | $\{1,2,5,6\}$     |
> | $A^c$                     | $\{5,6,7,8\}$     |
> | $B^c$                     | $\{1,2,7,8\}$     |
> | $(A\cup B)^c=A^c\cap B^c$ | $\{7,8\}$         |
> | $(A\cap B)^c=A^c\cup B^c$ | $\{1,2,5,6,7,8\}$ |
> 
> Si obtenemos resultados distintos en los dos lados de una ley, hay algún error en las operaciones.

![#center](assets/de_morgan_sets.svg)

> [!warning] UNIÓN, INTERSECCIÓN Y DIFERENCIA SIMÉTRICA
> La unión incluye los elementos comunes; la intersección contiene **solo** los comunes; la diferencia simétrica contiene solo los que pertenecen a exactamente uno de los conjuntos. El complemento de la intersección incluye también los elementos que están fuera de ambos conjuntos.

## CUANTIFICADORES

Los [cuantificadores](quantifiers.md) generalizan las operaciones AND y OR. Si $D=\{a,b,c\}$, entonces:

$$\forall x\in D,\ P(x)\equiv P(a)\land P(b)\land P(c)$$

$$\exists x\in D,\ P(x)\equiv P(a)\lor P(b)\lor P(c)$$

Las equivalencias siguientes son válidas también para dominios infinitos, aunque no podamos enumerar todas las proposiciones como una fórmula finita.

> [!abstract] NEGACIÓN DE CUANTIFICADORES
> 
> $$\neg(\forall x\in D,\ P(x))\equiv\exists x\in D,\ \neg P(x)$$
> 
> $$\neg(\exists x\in D,\ P(x))\equiv\forall x\in D,\ \neg P(x)$$
> 
> Se cambia el cuantificador, se conserva su variable y dominio y se niega su expresión completa.

### LENGUAJE NATURAL

Sea $P(x)$: "el interruptocenterr $x$ está encendido", con el dominio formado por los interruptores del sistema.

| AFIRMACIÓN                   | EXPRESIÓN               | NEGACIÓN EN LENGUAJE NATURAL |
|:---------------------------- |:----------------------- |:---------------------------- |
| Todos están encendidos.      | $\forall x,\ P(x)$      | Al menos uno está apagado.   |
| Al menos uno está encendido. | $\exists x,\ P(x)$      | Ninguno está encendido.      |
| No todos están encendidos.   | $\exists x,\ \neg P(x)$ | Todos están encendidos.      |
| Ninguno está encendido.      | $\forall x,\ \neg P(x)$ | Al menos uno está encendido. |

==🟣"No todos" no significa "ninguno", ni garantiza que alguno sí cumpla la condición.== Si hay cuatro interruptores apagados, tanto "no todos están encendidos" como "ninguno está encendido" son verdaderas. Si hay uno encendido y tres apagados, solo la primera es verdadera.

| ENCENDIDOS (DE 4) | TODOS | NO TODOS | NINGUNO | AL MENOS UNO |
|:-----------------:|:-----:|:--------:|:-------:|:------------:|
|         0         |   0   |    1     |    1    |      0       |
|         1         |   0   |    1     |    0    |      1       |
|         2         |   0   |    1     |    0    |      1       |
|         3         |   0   |    1     |    0    |      1       |
|         4         |   1   |    0     |    0    |      1       |

> [!tip] TRADUCIR ANTES DE NEGAR
> 1. Definir qué significa $P(x)$ y cuál es su dominio.
> 2. Escribir la afirmación original, incluyendo las negaciones que ya contiene.
> 3. Añadir una negación a **toda** la expresión.
> 4. Aplicar las leyes y volver al lenguaje natural.
> 
> Ejemplo: "No todos los archivos están cifrados" se representa como $\neg(\forall x,\ P(x))$. Su negación es $\forall x,\ P(x)$: todos los archivos están cifrados.

### COMPARACIONES Y CUANTIFICADORES ANIDADOS

> [!example] EJEMPLO
> 
> $$\begin{aligned}
> \neg(\forall x\in\mathbb Z,\ x>5)&\equiv\exists x\in\mathbb Z,\ \neg(x>5)\\
> &\equiv\exists x\in\mathbb Z,\ x\leq5
> \end{aligned}$$

> [!example] EJEMPLO - VARIOS CUANTIFICADORES
> 
> $$\begin{aligned}
> &\neg(\forall x,\ \exists y,\ (P(x,y)\land\neg Q(x,y)))\\
> &\equiv\exists x,\ \neg(\exists y,\ (P(x,y)\land\neg Q(x,y)))\\
> &\equiv\exists x,\ \forall y,\ \neg(P(x,y)\land\neg Q(x,y))\\
> &\equiv\exists x,\ \forall y,\ (\neg P(x,y)\lor Q(x,y))
> \end{aligned}$$
> 
> Cambia el tipo de cada cuantificador, no su posición. Los dominios se mantienen.

> [!note] DOMINIO VACÍO
> Si $D=\varnothing$, una afirmación universal sobre $D$ es verdadera por vacuidad y una existencial es falsa. Las leyes siguen siendo válidas; no es necesario suponer que hay al menos un elemento.

## ÁLGEBRA DE BOOLE Y PUERTAS LÓGICAS

En [álgebra de Boole](../../../computer_science/binary/logic/boolean_algebra.md), se suele representar AND mediante $\cdot$, OR mediante $+$ y NOT mediante una barra superior. El signo $+$ no representa una suma aritmética (por ejemplo, $1+1=1$ en esta notación).

> [!abstract] FÓRMULAS
> 
> $$\overline{A\cdot B}=\overline A+\overline B$$
> 
> $$\overline{A+B}=\overline A\cdot\overline B$$

### SIMETRÍA ENTRE AND, OR, NAND Y NOR

![#center](../../../computer_science/binary/logic/assets/logic_gates_conversion.excalidraw.md)


| PUERTA ORIGINAL | INVERTIR AMBAS ENTRADAS | INVERTIR LA SALIDA | INVERTIR ENTRADAS Y SALIDA |
|:---------------:|:-----------------------:|:------------------:|:--------------------------:|
|       AND       |           NOR           |        NAND        |             OR             |
|       OR        |          NAND           |        NOR         |            AND             |
|      NAND       |           OR            |        AND         |            NOR             |
|       NOR       |           AND           |         OR         |            NAND            |

Por ejemplo, $\operatorname{OR}(\neg A,\neg B)=\operatorname{NAND}(A,B)$ y $\operatorname{AND}(\neg A,\neg B)=\operatorname{NOR}(A,B)$. Las flechas verticales siguen las leyes de De Morgan; las horizontales son la definición de NAND y NOR y la doble negación.

| $A$ | $B$ | OR  | NAND | NOR | AND |
|:---:|:---:|:---:|:----:|:---:|:---:|
|  0  |  0  |  0  |  1   |  1  |  0  |
|  0  |  1  |  1  |  1   |  0  |  0  |
|  1  |  0  |  1  |  1   |  0  |  0  |
|  1  |  1  |  1  |  0   |  0  |  1  |

Al invertir ambas entradas, la fila `00` pasa a `11` y `01` a `10`. Con este orden de filas, las columnas de OR y NAND aparecen en orden inverso, igual que NOR y AND. No se trata de invertir cada bit de la columna: eso sería negar la salida. Esta observación depende del orden de las filas, mientras que las equivalencias de las funciones no dependen de él.

### PUERTAS UNIVERSALES

Una puerta es universal si permite construir cualquier función booleana utilizando únicamente puertas de ese tipo. NAND y NOR son universales, porque con cualquiera de ellas se pueden construir NOT, AND y OR.

| FUNCIÓN | SOLO NAND ($N$)      | SOLO NOR ($R$)       |
|:-------:|:-------------------- |:-------------------- |
|   NOT   | $N(A,A)$             | $R(A,A)$             |
|   AND   | $N(T,T)$, $T=N(A,B)$ | $R(R(A,A),R(B,B))$   |
|   OR    | $N(N(A,A),N(B,B))$   | $R(T,T)$, $T=R(A,B)$ |

En los casos que emplean $T$ se reutiliza una misma señal, por lo que bastan dos puertas físicas, no tres. Las construcciones de AND mediante NOR y OR mediante NAND se deducen de De Morgan y la doble negación:

$$\neg(\neg A\lor\neg B)\equiv A\land B$$

$$\neg(\neg A\land\neg B)\equiv A\lor B$$

Esto demuestra equivalencia funcional, no que la implementación física deba realizarse necesariamente con esas puertas. Véase [implementación física](../../../computer_science/binary/logic/physical_logic_gates.md).

## PROGRAMACIÓN

### OPERADORES LÓGICOS EN C

```c
!(a && b) == (!a || !b)
!(a || b) == (!a && !b)
```

Cada comparación ilustra una equivalencia para valores sin efectos secundarios relevantes. En C los operadores lógicos interpretan cero como falso y cualquier valor distinto de cero como verdadero; `!` produce 0 o 1. En código real no hace falta comparar las dos versiones: basta escoger una de ellas.

> [!example] EJEMPLO - CONDICIONES ANIDADAS
> Supongamos que las variables son enteras.
> 
> ```c
> !(x > 0 && (y < 10 || z == 5))
> 
> // Distribuir la primera negacion:
> (!(x > 0) || !(y < 10 || z == 5))
> 
> // Distribuir la segunda y negar comparaciones:
> (x <= 0 || (y >= 10 && z != 5))
> ```

| COMPARACIÓN | NEGACIÓN (ENTEROS O REALES ORDENADOS) |
|:-----------:|:-------------------------------------:|
|  `a == b`   |               `a != b`                |
|  `a != b`   |               `a == b`                |
|   `a < b`   |               `a >= b`                |
|  `a <= b`   |                `a > b`                |
|   `a > b`   |               `a <= b`                |
|  `a >= b`   |                `a < b`                |

> [!warning] COMPARACIONES Y COMA FLOTANTE
> En C, si un operando de coma flotante es NaN, las comparaciones ordenadas pueden ser falsas simultáneamente. En ese caso `!(a < b)` no equivale necesariamente a `a >= b`. Las leyes lógicas siguen siendo válidas; lo que falla es esa sustitución de la comparación.

### OPERACIONES BIT A BIT

`!`, `&&` y `||` operan sobre la verdad lógica de sus operandos completos. `~`, `&` y `|` operan sobre cada posición binaria. De Morgan se cumple en cada bit de palabras del mismo ancho.

> [!example] EJEMPLO - PALABRAS DE 8 BITS
> 
> ```text
> A        = 10101100
> B        = 01101010
> A & B    = 00101000
> ~(A & B) = 11010111
> ~A       = 01010011
> ~B       = 10010101
> ~A | ~B  = 11010111
> 
> A | B    = 11101110
> ~(A | B) = 00010001
> ~A & ~B  = 00010001
> ```

En C, `uint8_t` se promociona a `int` en estas operaciones. Si queremos conservar exactamente los ocho bits bajos, convertimos el resultado explícitamente:

```c
#include <stdint.h>
#include <assert.h>

int main(void)
{
    uint8_t a = 0xAC;
    uint8_t b = 0x6A;

    uint8_t r1 = (uint8_t) ~(a & b);
    uint8_t r2 = (uint8_t) (~a | ~b);
    uint8_t r3 = (uint8_t) ~(a | b);
    uint8_t r4 = (uint8_t) (~a & ~b);

    assert(r1 == r2 && r3 == r4);
    return 0;
}
```

### CUANTIFICADORES EN PYTHON

Las funciones `all()` y `any()` permiten expresar el cuantificador universal y existencial sobre un iterable de valores de verdad. Para un dominio finito y un predicado sin efectos secundarios:

```python
# UNIVERSAL Y SU NEGACION
all(P(x) for x in domain)
not all(P(x) for x in domain)
any(not P(x) for x in domain)  # Equivalente a la anterior

# EXISTENCIAL Y SU NEGACION
any(P(x) for x in domain)
not any(P(x) for x in domain)
all(not P(x) for x in domain)  # Equivalente a la anterior
```

`all([])` devuelve `True` y `any([])` devuelve `False`, en consonancia con la interpretación del dominio vacío. Ambas funciones pueden terminar antes de recorrer todos los elementos (evaluación de cortocircuito).

## RESUMEN

| ÁMBITO                           |    AND    |    OR     |      NOT      |
|:-------------------------------- |:---------:|:---------:|:-------------:|
| Lógica                           |  $\land$  |  $\lor$   |    $\neg$     |
| Boole                            |  $\cdot$  |    $+$    | $\overline A$ |
| Conjuntos                        |  $\cap$   |  $\cup$   |     $A^c$     |
| Cuantificadores (generalización) | $\forall$ | $\exists$ |    $\neg$     |
| C lógico                         |    &&     |   \|\|    |       !       |
| C bit a bit                      |     &     |    \|     |      \~       |
| Python (dominio finito)          |  `all()`  |  `any()`  |     `not`     |

> [!warning] ERRORES FRECUENTES
> - Negar los operandos sin cambiar el operador principal.
> - Olvidar la negación de un operando compuesto o eliminar sus paréntesis antes de tiempo.
> - Aplicar De Morgan dentro de una doble negación ya cancelada.
> - Confundir la negación de "todos" con "ninguno" o con "algunos sí y otros no".
> - Confundir intersección con unión o diferencia simétrica.
> - Cambiar el orden o dominio de los cuantificadores.
> - Confundir la inversión de las entradas de una puerta con la inversión de su salida.

## EJERCICIOS

Los [ejercicios de repaso](de_morgan_exercises.md) contienen problemas de cada uno de estos apartados y soluciones desplegables. Para consultar las equivalencias rápidamente, utilizar la [chuleta](de_morgan_cheatsheet.md).
