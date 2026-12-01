---
aliases: [Karnaugh map, K-map, Dont care]
author: Mindusting
corrected: false
creationDate: 2026-12-01 08:38:09
headerFile: false
modificationDate: 2026-12-01 09:09:29
rating: 
tags: [Binary, DigitalLogic]
---

# MAPAS DE KARNAUGH

> [!seealso]- MIRA TAMBIÉN
> - [Formas canónicas](canonical_forms.md)
> - [Álgebra de Boole](boolean_algebra.md)
> - [Circuitos combinacionales](../components/combinational_logic.md)

> [!important] CONCEPTOS IMPORTANTES
> - Los mapas de Karnaugh ordenan las combinaciones mediante código Gray.
> - Se agrupan celdas adyacentes en bloques rectangulares cuyo tamaño es potencia de dos.
> - Los bordes opuestos son adyacentes; las diagonales no.
> - Las condiciones indiferentes pueden aprovecharse para simplificar.

## DEFINICIÓN

Un **mapa de Karnaugh** es una representación gráfica de una tabla de verdad que permite encontrar expresiones booleanas simplificadas. Su orden se elige para que dos celdas vecinas difieran en una única variable. Al agruparlas, esa variable se elimina mediante la identidad $X+\overline X=1$.

## ORDEN GRAY

Para dos variables, el orden de las columnas o filas es `00`, `01`, `11`, `10`. No se utiliza el orden binario ascendente `00`, `01`, `10`, `11`, porque `01` y `10` difieren en dos bits.

Un mapa de cuatro variables dispone de 16 celdas:

| AB / CD | 00  | 01  | 11  | 10  |
|:------- |:---:|:---:|:---:|:---:|
| 00      | m0  | m1  | m3  | m2  |
| 01      | m4  | m5  | m7  | m6  |
| 11      | m12 | m13 | m15 | m14 |
| 10      | m8  | m9  | m11 | m10 |

La primera y la última fila son vecinas. Lo mismo sucede con las columnas extremas. Las cuatro esquinas pueden constituir un grupo de cuatro celdas.

## SIMPLIFICAR EN SOP

1. Rellena el mapa con los valores de la función.
2. Agrupa los unos en rectángulos de 1, 2, 4, 8, 16,... celdas. No incluyas ceros.
3. Busca grupos máximos y cubre todos los unos; los grupos pueden solaparse.
4. Por cada grupo, conserva solo las variables que permanecen constantes. Si valen 1 se escriben directamente; si valen 0 se niegan.
5. Combina los productos mediante OR. Entre distintas coberturas válidas, elige una de coste reducido.

> [!example] EJEMPLO
> Sea $F(A,B,C)=\sum m(0,2,4,5,6,7)$:
> 
> | A / BC | 00  | 01  | 11  | 10  |
> |:------ |:---:|:---:|:---:|:---:|
> | 0      |  1  |  0  |  0  |  1  |
> | 1      |  1  |  1  |  1  |  1  |
> 
> - Grupo 1: fila inferior completa. A permanece a 1; B y C cambian. Término: $A$.
> - Grupo 2: primera y última columnas, ambas filas. C permanece a 0; A y B cambian. Término: $\overline C$.
> 
> $$F=A+\overline C$$
> 
> Los grupos comparten las celdas de índices 4 y 6. Esto está permitido y permite obtener términos más sencillos.

## SIMPLIFICAR EN POS

Se agrupan los **ceros** siguiendo las mismas reglas geométricas. Por cada grupo se forma una suma de las variables constantes: si una vale 0 se escribe directamente, si vale 1 se niega. Finalmente se multiplican las sumas.

En el ejemplo anterior, los ceros están en la primera fila, columnas `01` y `11`. A vale 0, C vale 1 y B cambia. La suma resultante es $(A+\overline C)$, que coincide con la función obtenida en SOP.

## FUNCIONES INCOMPLETAMENTE ESPECIFICADAS

Una celda indiferente se marca con `X` (*don't care*) cuando esa combinación de entradas no debe producir un valor concreto, por ejemplo si el código no se utiliza. Se puede tratar como 0 o 1 para facilitar la agrupación, pero no es obligatorio cubrirla.

> [!example] EJEMPLO
> $F(A,B,C)=\sum m(1,3)$ con condiciones indiferentes $d(5,7)$.
> 
> | A / BC | 00  | 01  | 11  | 10  |
> |:------ |:---:|:---:|:---:|:---:|
> | 0      |  0  |  1  |  1  |  0  |
> | 1      |  0  |  X  |  X  |  0  |
> 
> Usando las dos X como unos se forma un grupo de cuatro. Solo C es constante a 1, por lo que $F=C$ es una implementación válida para las entradas especificadas.

## ERRORES FRECUENTES

- Ordenar las columnas como números binarios ascendentes.
- Formar grupos de tres o seis celdas, o agrupar en diagonal.
- Ignorar los bordes opuestos o prohibir solapamientos.
- Incluir una celda de valor 0 en una agrupación SOP, o una de valor 1 en POS.
- Eliminar una variable que no cambia dentro del grupo.

## EJERCICIOS

1. Simplifica $F(A,B,C)=\sum m(0,1,2,3,7)$ mediante SOP.
2. Simplifica $F(A,B,C,D)=\sum m(0,2,8,10)$ usando la adyacencia de los bordes.
3. Simplifica en POS una función con ceros en los índices 0, 1, 4 y 5 de tres variables.
