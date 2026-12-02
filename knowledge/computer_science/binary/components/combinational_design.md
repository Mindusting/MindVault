---
aliases: [Diseño combinacional, Logic synthesis]
author: Mindusting
corrected: false
creationDate: 2026-12-02 04:27:00
headerFile: false
modificationDate: 2026-12-02 04:27:00
rating:
tags: [Binary, DigitalLogic]
---

# DISEÑO DE CIRCUITOS COMBINACIONALES

> [!seealso]- MIRA TAMBIÉN
> - [Circuitos combinacionales](combinational_logic.md)
> - [Álgebra de Boole](../logic/boolean_algebra.md)
> - [Formas canónicas](../logic/canonical_forms.md)
> - [Mapas de Karnaugh](../logic/karnaugh_maps.md)

> [!important] CONCEPTOS IMPORTANTES
> - Primero se describe qué debe hacer el circuito; después se decide cómo construirlo.
> - Una misma función lógica puede tener varias implementaciones equivalentes.
> - Simplificar una expresión permite reducir recursos, pero no garantiza el menor retardo físico.

## DEFINICIÓN

El **diseño combinacional** consiste en transformar una especificación de comportamiento en un circuito que produce salidas exclusivamente a partir de sus entradas actuales. Una especificación puede estar escrita en lenguaje natural, como una tabla de verdad o como una función booleana.

Para realizar el diseño conviene separar cinco tareas: definir las señales, traducir las condiciones, comprobar la tabla de verdad, simplificar las ecuaciones y elegir los componentes que las implementan.

## EJEMPLO DE DISEÑO COMPLETO

Tres sensores $A$, $B$ y $C$ controlan una señal de autorización $F$. Cada sensor vale 1 cuando está activo. Se autoriza una operación cuando:

- A y B están activos.
- Ni A ni C están activos.
- B está activo y C no lo está.

Es suficiente cumplir cualquiera de las tres condiciones. No es necesario que se cumplan todas simultáneamente.

### EXPRESIÓN INICIAL

La conjunción se representa mediante un producto lógico y la disyunción mediante una suma lógica. La negación se representa mediante una barra superior.

$$F=AB+\overline A\,\overline C+B\overline C$$

Por ejemplo, cuando $A=0$, $B=0$ y $C=0$, la segunda condición se cumple aunque las otras dos sean falsas; por tanto, $F=1$.

### TABLA DE VERDAD

|  A  |  B  |  C  | AB  | $\overline A\overline C$ | $B\overline C$ |  F  |
|:---:|:---:|:---:|:---:|:------------------------:|:--------------:|:---:|
|  0  |  0  |  0  |  0  |            1             |       0        |  1  |
|  0  |  0  |  1  |  0  |            0             |       0        |  0  |
|  0  |  1  |  0  |  0  |            1             |       1        |  1  |
|  0  |  1  |  1  |  0  |            0             |       0        |  0  |
|  1  |  0  |  0  |  0  |            0             |       0        |  0  |
|  1  |  0  |  1  |  0  |            0             |       0        |  0  |
|  1  |  1  |  0  |  1  |            0             |       1        |  1  |
|  1  |  1  |  1  |  1  |            0             |       0        |  1  |

Tomando A como el bit de mayor peso, la forma canónica SOP es $F=\sum m(0,2,6,7)$; la POS es $F=\prod M(1,3,4,5)$.

### SIMPLIFICACIÓN ALGEBRAICA

El término $B\overline C$ parece necesario, pero se puede eliminar aplicando la identidad $A+\overline A=1$ y la absorción:

$$B\overline C=B\overline C(A+\overline A)=AB\overline C+\overline A B\overline C$$

Sustituyendo en la expresión inicial y agrupando:

$$F=AB(1+\overline C)+\overline A\overline C(1+B)$$

Como $1+X=1$ en álgebra de Boole:

$$F=AB+\overline A\overline C$$

La simplificación corresponde al teorema del consenso: el término que combina B y la negación de C es redundante para la función ideal.

### SIMPLIFICACIÓN MEDIANTE KARNAUGH

| A / BC | 00 | 01 | 11 | 10 |
|:------:|:--:|:--:|:--:|:--:|
| 0      | 1  | 0  | 0  | 1  |
| 1      | 0  | 0  | 1  | 1  |

El primer grupo une los extremos de la fila A=0 (m0 y m2); C permanece a 0 y B cambia. Produce $\overline A\overline C$. El segundo une m6 y m7; A y B permanecen a 1 y C cambia. Produce $AB$. Se obtiene la misma expresión anterior.

### IMPLEMENTACIÓN CON PUERTAS

```text
 A ------+--[AND]-----+
 B ------+            |
                      +--[OR]--> F
 A --[NOT]--+         |
 C --[NOT]--+--[AND]--+
```

La expresión original exige tres productos y la simplificada solo dos. Los inversores de A y C pueden compartirse con otros bloques.

### IMPLEMENTACIÓN CON NAND

Por la ley de De Morgan:

$$F=\overline{\overline{AB}\cdot\overline{\overline A\overline C}}$$

Se necesitan dos NAND para obtener las negaciones de A y C (uniendo sus entradas), dos NAND para los productos y una última NAND que combine ambos resultados.

> [!note] NOTA
> La eliminación del término de consenso puede introducir un pulso transitorio si A cambia mientras B=1 y C=0, debido a que las puertas tienen retardos distintos. Si la salida no puede tolerar ese pulso, conservar el término redundante puede ser conveniente. La equivalencia de tablas de verdad no implica equivalencia temporal.

## EJERCICIOS

> [!question] EJERCICIO 1
> Diseña un circuito cuya salida sea 1 si al menos dos de tres sensores están activos. Obtén la SOP mínima.

> [!success]- SOLUCIÓN
> Los minterms son 3, 5, 6 y 7. Los tres grupos de dos celdas que incluyen m7 producen $AB$, $AC$ y $BC$. Por tanto, $F=AB+AC+BC$.

> [!question] EJERCICIO 2
> Implementa la función anterior mediante un decodificador 3:8 activo en alto.

> [!success]- SOLUCIÓN
> Conecta A, B y C al decodificador y las salidas 3, 5, 6 y 7 a una OR de cuatro entradas.
