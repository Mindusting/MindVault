---
ai: "w"
aliases: [Ley de Coulomb]
author: Mindusting
corrected: false
creationDate: 2026-11-05
headerFile: false
modificationDate: 2026-12-16
rating: 
tags: [Electricity]
---

# LEY DE COULOMB

> [!seealso]- MIRA TAMBÉN
> - [Carga eléctrica](electric_charge.md)
> - [Principio de superposición](superposition_principle.md)
> - [Campo eléctrico](electric_field.md)

> [!important] CONCEPTOS IMPORTANTES
> - La fuerza eléctrica se mide en **newtons** ($N$), no en [culombios](electric_charge.md#UNIDAD%20DE%20MEDIDA).
> - La distancia debe expresarse en metros.
> - Las cargas deben expresarse en [**culombios** ($C$)](electric_charge.md#UNIDAD%20DE%20MEDIDA).
> - El valor de $k$ indicado en los ejemplos corresponde al vacío; en otros medios puede cambiar.
> - Las dos cargas experimentan fuerzas de igual magnitud y sentidos contrarios.
> - La ley se aplica directamente a cargas puntuales en reposo.

## DEFINICIÓN

La **ley de Coulomb** describe la ==🟣fuerza eléctrica que ejercen entre sí dos cargas eléctricas en reposo.==

- ==🟠**Mismo signo:** las cargas se repelen.==
- ==🟠**Distinto signo:** las cargas se atraen.==
- ==🟣La fuerza aumenta cuanto mayores son las cargas.==
- ==🟣La fuerza disminuye cuanto mayor es la distancia entre ellas.==

> [!abstract] FÓRMULA  
> 
> $$F = k \frac{|q_1q_2|}{r^2}$$
> 
> - $F$: magnitud de la fuerza eléctrica ($\mathrm{N}$).
> - $k$: constante de Coulomb ($\mathrm{N \cdot m^2 / C^2}$).
> - $q_1, q_2$: cargas eléctricas ($\mathrm{C}$).
> - $r$: distancia entre las cargas ($\mathrm{m}$).
> 
> ---
> 
> En el vacío:
> 
> $$k \approx 8.99 \times 10^9\ \mathrm{N \cdot m^2 / C^2}$$

La fórmula calcula la [**magnitud**](../../../mathematic/linear_algebra/scalar.md#VALOR%20ABSOLUTO) de la fuerza ($F$). Para determinar su sentido, debemos observar los signos de las cargas.

%%

```text
 Atracción  |  Repulsión
(+)-> <-(-) | <-(+) (+)->
            | <-(-) (-)->
```

%%

![#center](assets/attraction_and_repulsion.excalidraw.md)

```python
def coulomb(q1, q2, r, k = 8.99e9):
    return k * (abs(q1 * q2) / (r * r))
```

## PROPIEDADES

### PROPORCIONALIDAD DE LAS CARGAS

==🟠La fuerza es directamente proporcional al producto de las magnitudes de las cargas.==

$$F \propto |q_1 q_2|$$

- Duplicar una carga: fuerza $\times 2$.
- Triplicar una carga: fuerza $\times 3$.
- Duplicar ambas cargas: fuerza $\times 4$.

---

```mermaid
xychart
    title "Fuerza en base a la distancia"
    
    x-axis "Multiplicador del producto" -2 --> 2
    y-axis "Multiplicador de la fuerza (F)" -2 --> 4

    line "prod" [-2.0, -1.8, -1.6, -1.4, -1.2, -1.0, -0.8, -0.6, -0.4, -0.2, 0.0, 0.2, 0.4, 0.6, 0.8, 1.0, 1.2, 1.4, 1.6, 1.8, 2.0]
    line "F" [4.0, 3.24, 2.56, 1.96, 1.44, 1.0, 0.64, 0.36, 0.16, 0.04, 0.0, 0.04, 0.16, 0.36, 0.64, 1.0, 1.44, 1.96, 2.56, 3.24, 4.0]
```

```python
def propiedad_cargas(q1, q2):
    return abs(q1 * q2)
```

### PROPORCIONALIDAD DE LA DISTANCIA

==🟠La fuerza es inversamente proporcional al cuadrado de la distancia.==

$$F \propto \frac{1}{r^2}$$

- Duplicar la distancia: fuerza $\div 4$.
- Triplicar la distancia: fuerza $\div 9$.
- Reducir la distancia a la mitad: fuerza $\times 4$.

---

%%

```text
 Mayor cercanía
  mayor fuerza
   (+)=><=(-)

 Menor cercanía
  menor fuerza
(+)->      <-(-)
```

%%

![#center](assets/distance_proportionality.excalidraw.md)

---

%%

ESTE ESQUEMA ES EL ANTIGUO!

```text
 4.00 | #.
 3.75 | # .
 3.50 | # .
 3.25 | #  .
 3.00 | #  .
 3.75 | #   .
 3.50 | #   .
 3.25 | #    .
 2.00 | #    .
 1.75 | #     #.
 1.50 | #     #  .
 1.25 | #     #    .
 1.00 | #     #     #...
 0.75 | #     #     #   ..#..
 0.50 | #     #     #     #  ...#..
 0.25 | #     #     #     #     #  ...#.....#
      +-----------------------------------------
        0.50  0.75  1.00  1.25  1.50  1.75  2.00
```

```mermaid
xychart
    title "Fuerza en base a la distancia"
    x-axis "Multiplicador de la distancia" [0.25, 0.5, 0.75, 1.0, 1.25, 1.5, 1.75, 2.0]
    y-axis "Multiplicador de la fuerza" 0 --> 16
    line [16.0, 4.0, 1.78, 1.0, 0.64, 0.44, 0.33, 0.25]
```

%%

```mermaid
xychart
    title "Proporción de la fuerza en base a la distancia"

    x-axis "Multiplicador de la distancia (r)" 0.5 --> 2
    y-axis "Multiplicador de la fuerza (F)" 0 --> 4

    line "r" [0.5, 0.6, 0.7, 0.8, 0.9, 1.0, 1.1, 1.2, 1.3, 1.4, 1.5, 1.6, 1.7, 1.8, 1.9, 2.0]
    line "F" [4.0, 2.78, 2.04, 1.56, 1.23, 1.0, 0.83, 0.69, 0.59, 0.51, 0.44, 0.39, 0.35, 0.31, 0.28, 0.25]
```

```python
def propiedad_distancia(r):
    return 1 / (r * r)
```

## DIRECCIÓN Y SENTIDO

La fuerza eléctrica es una [**magnitud vectorial**](../../../mathematic/linear_algebra/vector.md#MAGNITUD%20DE%20UN%20VECTOR).

- ==🟠**Dirección:** la recta que une ambas cargas.==
- ==🟠**Sentido:** depende de si se atraen o se repelen.==
- ==🟠**Magnitud:** se calcula mediante la ley de Coulomb.==

==🟣Las fuerzas que ejercen las dos cargas entre sí tienen igual magnitud y sentidos opuestos:==

$$\vec{F}_{12} = -\vec{F}_{21}$$

## EJEMPLOS

> [!example] EJEMPLO 1 - CALCULAR LA FUERZA  
> Dos cargas $q_1 = +2, \mu \mathrm{C}$ y $q_2 = -3, \mu \mathrm{C}$ están separadas $0.5, \mathrm{m}$.
> 
> Convertimos las cargas:
> 
> $$
> q_1 = 2 \times 10^{-6}\ \mathrm{C}\\
> q_2 = -3 \times 10^{-6}\ \mathrm{C}
> $$
> 
> Aplicamos la fórmula:
> 
> $$F = 8.99 \times 10^9 \frac{|(2 \times 10^{-6})(-3 \times 10^{-6})|}{0.5^2}$$
> 
> $$F \approx 0.216\ \mathrm{N}$$
> 
> **Resultado:** fuerza de atracción de aproximadamente $0.216, \mathrm{N}$.
> ```python
> q1 =  2e-6
> q2 = -3e-6
> m  =  0.5
> print(coulomb(q1, q2, 0.5))
> # SALIDA
> # 0.21576
> ```

> [!example] EJEMPLO 2 - CAMBIO DE DISTANCIA  
> Dos cargas se repelen con una fuerza de $20, \mathrm{N}$. ¿Qué ocurre si duplicamos la distancia?
> 
> $$F_{\text{nueva}} = \frac{F_{\text{inicial}}}{2^2}$$
> 
> $$F_{\text{nueva}} = \frac{20}{4} = 5\ \mathrm{N}$$
> 
> **Resultado:** la fuerza disminuye a $5,\mathrm{N}$.
