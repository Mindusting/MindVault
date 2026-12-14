---
ai: "x"
aliases: [Leyes de De Morgan (Chuleta)]
author: Mindusting
corrected: false
creationDate: 2026-12-14
headerFile: false
modificationDate: 2026-12-14
rating:
tags: [CheatSheet, Math]
---

# LEYES DE DE MORGAN (CHULETA)

> [!seealso]- MIRA TAMBIÉN
> - [Leyes de De Morgan](de_morgan_laws.md)
> - [Ejercicios y soluciones](de_morgan_exercises.md)

> [!note] NOTA
> Esta es una chuleta para repasar las equivalencias; las explicaciones, demostraciones y ejemplos desarrollados se encuentran en la [nota principal](de_morgan_laws.md).

## LÓGICA PROPOSICIONAL

> [!abstract] FÓRMULAS
> 
> $$\neg(A\land B)\equiv\neg A\lor\neg B$$
> 
> $$\neg(A\lor B)\equiv\neg A\land\neg B$$
> 
> $$\neg\neg A\equiv A$$

- Identificar el operador principal.
- Cambiar AND por OR o viceversa y negar **cada operando completo**.
- Eliminar dobles negaciones y repetir hasta llegar a las proposiciones individuales (forma normal de negación).
- Mantener los paréntesis. NOT tiene prioridad sobre AND; AND sobre OR.

Ejemplo: $\neg(A\lor(B\land\neg C))\equiv\neg A\land\neg(B\land\neg C)\equiv\neg A\land(\neg B\lor C)$.

## CONJUNTOS

$$(A\cap B)^c=A^c\cup B^c$$

$$(A\cup B)^c=A^c\cap B^c$$

$$(A^c)^c=A$$

|   OPERACIÓN    | SIGNIFICADO                        |
|:--------------:|:---------------------------------- |
|   $A\cup B$    | Al menos en uno (OR).              |
|   $A\cap B$    | En ambos (AND).                    |
| $A\triangle B$ | Exactamente en uno (XOR).          |
|     $A^c$      | Fuera de $A$, dentro de $U$ (NOT). |

## CUANTIFICADORES

$$\neg(\forall x\in D,\ P(x))\equiv\exists x\in D,\ \neg P(x)$$

$$\neg(\exists x\in D,\ P(x))\equiv\forall x\in D,\ \neg P(x)$$

Conservar el orden, la variable y el dominio de los cuantificadores.

| ORIGINAL | NEGACIÓN |
|:---|:---|
| Todos cumplen. | Al menos uno no cumple. |
| Al menos uno cumple. | Ninguno cumple. |
| Ninguno cumple. | Al menos uno cumple. |
| No todos cumplen. | Todos cumplen. |

> [!warning] NOTA
> "No todos cumplen" no asegura que alguno cumpla. Si todos incumplen, la frase sigue siendo verdadera en un dominio no vacío.

## ÁLGEBRA DE BOOLE Y PUERTAS LÓGICAS

$$\overline{AB}=\overline A+\overline B$$

$$\overline{A+B}=\overline A\cdot\overline B$$

| PUERTA | INVERTIR AMBAS ENTRADAS | INVERTIR SALIDA |
|:------:|:-----------------------:|:---------------:|
|  AND   |           NOR           |      NAND       |
|   OR   |          NAND           |       NOR       |
|  NAND  |           OR            |       AND       |
|  NOR   |           AND           |       OR        |

[Simetría entre puertas lógicas.](de_morgan_laws.md#SIMETRÍA%20ENTRE%20AND,%20OR,%20NAND%20Y%20NOR)

## PROGRAMACIÓN

```c
!(a && b) == (!a || !b)
!(a || b) == (!a && !b)

~(a & b) == (~a | ~b)
~(a | b) == (~a & ~b)
```

Para comparaciones entre enteros: `==` <-> `!=`, `<` <-> `>=`, `>` <-> `<=`.

En Python, agrupar las negaciones explícitamente al comparar expresiones:

```python
(not all(values)) == any(not x for x in values)
(not any(values)) == all(not x for x in values)
```

## COMPROBACIÓN

- Las dos formas de una equivalencia deben dar el mismo resultado para todas las entradas.
- La negación de una afirmación debe dar el valor contrario a la afirmación original.
- Basta un contraejemplo para refutar una equivalencia.
