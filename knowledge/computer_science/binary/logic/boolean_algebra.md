---
ai: "x"
aliases: [Boolean algebra, Álgebra booleana]
author: Mindusting
corrected: false
creationDate: 2026-11-24
headerFile: false
modificationDate: 2026-12-15
rating: 
tags: [Binary, DigitalLogic]
---

# ÁLGEBRA DE BOOLE

> [!seealso]- MIRA TAMBIÉN
> - [Propiedades distributivas](distributive_laws.md)
> - [Leyes de De Morgan](../../../mathematic/discrete_mathematics/logic/de_morgan_laws.md)
> - [Puertas lógicas](logic_gates.md)
> - [Formas canónicas](canonical_forms.md)
> - [Mapas de Karnaugh](karnaugh_maps.md)
> - [Construcciones con NAND](nand_composition.md)
> - [Conectores lógicos en matemáticas](../../../mathematic/discrete_mathematics/logic/logical_connectives.md)

> [!important] CONCEPTOS IMPORTANTES
> - El álgebra de Boole opera con dos valores: falso (`0`) y verdadero (`1`).
> - Las expresiones lógicas describen el comportamiento de las puertas y los circuitos.
> - Las leyes de De Morgan permiten transformar expresiones AND/OR en combinaciones con NOT.

## DEFINICIÓN

El **álgebra de Boole** estudia operaciones sobre valores lógicos. Es la base matemática del diseño digital: una expresión determina qué salida debe producir un circuito ante cada combinación de entradas.

> [!abstract] OPERACIONES
> - Negación: $\overline A$ (**NOT**).
> - Conjunción: $A\land B$ o $AB$ (**AND**).
> - Disyunción: $A\lor B$ o $A+B$ en notación booleana (**OR**).
> - Disyunción exclusiva: $A\oplus B$ (**XOR**).
> 
> En fórmulas booleanas, `+` puede representar OR: **no** es una suma entera convencional.

## LEYES FUNDAMENTALES

| Ley          | AND                   | OR                   |
|:------------ |:--------------------- |:-------------------- |
| Identidad    | $A\land1=A$           | $A\lor0=A$           |
| Dominación   | $A\land0=0$           | $A\lor1=1$           |
| Idempotencia | $A\land A=A$          | $A\lor A=A$          |
| Complemento  | $A\land\overline A=0$ | $A\lor\overline A=1$ |
| Conmutativa  | $A\land B=B\land A$   | $A\lor B=B\lor A$    |

Otras propiedades:

$$\overline{\overline A}=A$$

$$A\land(B\lor C)=(A\land B)\lor(A\land C)$$

$$A\lor(A\land B)=A \quad\text{(absorción)}$$

## PRINCIPIO DE DUALIDAD

Una identidad booleana válida tiene una identidad dual, que se obtiene intercambiando AND por OR y OR por AND, así como las constantes 0 y 1. Las variables y sus negaciones se conservan. Por ejemplo, el dual de $A+1=1$ es $A\cdot0=0$.

Las dos leyes distributivas son:

$$A(B+C)=AB+AC$$

$$A+BC=(A+B)(A+C)$$

Ambas permiten expandir o factorizar expresiones. Consultar [propiedades distributivas](distributive_laws.md) para ver las demostraciones, circuitos equivalentes y ejercicios.

También se cumplen las leyes asociativas y las dos formas de absorción:

$$A+(B+C)=(A+B)+C$$

$$(AB)C=A(BC)$$

$$A+AB=A$$

$$A(A+B)=A$$

## PERFECTA INDUCCIÓN

La **perfecta inducción**, en este contexto, es la comprobación exhaustiva de todas las combinaciones de variables booleanas. No es el método de inducción matemática sobre los números naturales. Para dos variables hay cuatro casos; para tres, ocho.

> [!example] EJEMPLO
> Verificar $A+AB=A$:
> 
> |  A  |  B  | AB  | A+AB |  A  |
> |:---:|:---:|:---:|:----:|:---:|
> |  0  |  0  |  0  |  0   |  0  |
> |  0  |  1  |  0  |  0   |  0  |
> |  1  |  0  |  0  |  1   |  1  |
> |  1  |  1  |  1  |  1   |  1  |
> 
> Las dos últimas columnas coinciden en todas las filas; la identidad queda demostrada para el álgebra de dos valores.

## RELACIÓN CON CONJUNTOS Y PROPOSICIONES

AND corresponde a la conjunción y a la intersección de conjuntos; OR a la disyunción y a la unión; NOT a la negación y al complemento respecto al conjunto universal. Las leyes de De Morgan tienen sus equivalentes en las tres notaciones.

## LEYES DE DE MORGAN

> [!abstract] EQUIVALENCIAS
> 
> $$\overline{A\land B}=\overline A\lor\overline B$$
> 
> $$\overline{A\lor B}=\overline A\land\overline B$$

Por ejemplo, "no ocurre A y B a la vez" equivale a "no ocurre A o no ocurre B". Estas transformaciones ayudan a construir una función con puertas NAND o NOR.

Con la notación de suma y producto booleanos, las mismas leyes se escriben $\overline{AB}=\overline A+\overline B$ y $\overline{A+B}=\overline A\cdot\overline B$. En la [nota de De Morgan](../../../mathematic/discrete_mathematics/logic/de_morgan_laws.md) se desarrollan las demostraciones y las aplicaciones bit a bit.

## SIMPLIFICAR UNA EXPRESIÓN

> [!example] EJEMPLO
> 
> $$Y=(A\land B)\lor(A\land\overline B)$$
> 
> Sacando factor común:
> 
> $$Y=A\land(B\lor\overline B)=A\land1=A$$
> 
> El circuito inicial podría usar varias puertas, pero su comportamiento coincide con conectar directamente $A$ a la salida.

## TABLAS DE VERDAD

Para $n$ entradas, una función combinacional tiene $2^n$ filas posibles. La tabla de verdad enumera todas ellas, sin depender de cómo esté construida físicamente.

> [!note] ORDEN DE PRIORIDAD
> Cuando no se ponen paréntesis, suele interpretarse primero NOT, después AND y por último OR. Para evitar dudas, aquí se usan paréntesis en las expresiones complejas.

## EJERCICIOS

1. Simplifica $\overline{A\land B}$ utilizando De Morgan.
2. Simplifica $(A\lor B)\land(A\lor\overline B)$.
3. ¿Cuántas filas tiene una tabla de verdad de cinco entradas?
