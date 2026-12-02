---
aliases: [Campo eléctrico de cargas discretas]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-02 03:56:39
rating:
tags: [Electricity]
---

# CAMPO ELÉCTRICO DE CARGAS DISCRETAS

> [!seealso]- MIRA TAMBIÉN
> - [Campo eléctrico](electric_field.md)
> - [Principio de superposición](superposition_principle.md)
> - [Campo eléctrico de cargas continuas](electric_field_continuous_charges.md)
> - [Herramientas matemáticas para el electromagnetismo](../mathematical_tools.md)

> [!important] CONCEPTOS IMPORTANTES
> - Cada carga genera su propio campo eléctrico, independientemente de las demás.
> - El campo total es la suma vectorial de todos los campos individuales.
> - La distancia de cada carga al punto de observación se calcula por separado.
> - Un campo nulo en un punto no implica que no haya cargas ni que el potencial sea nulo.

## DEFINICIÓN

Un conjunto de **cargas discretas** está formado por cargas individuales que podemos identificar y tratar como puntuales. Para hallar el campo eléctrico en un punto $P$ no necesitamos colocar una carga de prueba allí: basta conocer las posiciones y los valores de las cargas que lo generan.

> [!abstract] FÓRMULA VECTORIAL
> 
> $$\vec{E}(\vec{r})=k\sum_{i=1}^{n}q_i\frac{\vec{r}-\vec{r}_i}{|\vec{r}-\vec{r}_i|^3}$$
> 
> - $\vec{r}$: posición del punto donde se calcula el campo (m).
> - $\vec{r}_i$: posición de la carga $i$ (m).
> - $q_i$: valor con signo de la carga $i$ (C).
> - $k\approx8.99\times10^9\ \mathrm{N\cdot m^2/C^2}$ en el vacío.
> - $\vec{E}$: campo resultante ($\mathrm{N/C}$).

La distancia se eleva al cubo en esta expresión porque el numerador ya contiene un vector de módulo $r$. Es equivalente a $\vec E_i=kq_i\hat r_i/r_i^2$ si $\hat r_i$ apunta desde la carga hacia el punto estudiado.

## PROCEDIMIENTO

1. Dibuja las cargas y el punto $P$; escoge los ejes.
2. Convierte todas las cargas a culombios y las distancias a metros.
3. Calcula la magnitud de cada campo: $E_i=k|q_i|/r_i^2$.
4. Asigna el sentido (sale de una carga positiva, entra en una negativa).
5. Suma las componentes de todos los campos.

En dos dimensiones, $E_x=\sum_i E_{ix}$ y $E_y=\sum_i E_{iy}$. El módulo resultante es $E=\sqrt{E_x^2+E_y^2}$.

## EJEMPLOS

> [!example] EJEMPLO 1 - CARGAS DEL MISMO SIGNO
> Dos cargas de $+2\ \mu\mathrm{C}$ y $+8\ \mu\mathrm{C}$ se sitúan en $x=0$ y $x=3\ \mathrm{m}$. Calculamos el campo en $x=1\ \mathrm{m}$.
> 
> ```text
> A(+) ----- P ----- ----- B(+)
>          E_A -> <- E_B
> ```
> 
> $$E_A=k\frac{2\times10^{-6}}{1^2}=17980\ \mathrm{N/C}$$
> 
> $$E_B=k\frac{8\times10^{-6}}{2^2}=17980\ \mathrm{N/C}$$
> 
> El primer campo apunta hacia la derecha y el segundo hacia la izquierda. $E_x=17980-17980=0$.
> 
> **Resultado:** el campo es nulo en $P$, aunque ambas cargas siguen generando campo.

> [!example] EJEMPLO 2 - CARGAS DE SIGNO OPUESTO
> Si sustituimos la segunda carga del ejemplo anterior por $-8\ \mu\mathrm{C}$, su campo en $P$ apunta hacia ella (hacia la derecha).
> 
> $$E_x=17980+17980=35960\ \mathrm{N/C}$$
> 
> **Resultado:** los campos se refuerzan, en vez de cancelarse.

> [!example] EJEMPLO 3 - CAMPOS PERPENDICULARES
> Una carga de $+1\ \mu\mathrm{C}$ se encuentra en $(-1,0)$ y otra de $-1\ \mu\mathrm{C}$ en $(0,1)$, en metros. Se quiere hallar el campo en el origen.
> 
> El campo de la primera carga apunta hacia $+x$; el de la segunda, hacia $+y$. Ambos tienen módulo $8990\ \mathrm{N/C}$.
> 
> $$\vec{E}=(8990,8990)\ \mathrm{N/C}$$
> 
> $$E=8990\sqrt{2}\approx12714\ \mathrm{N/C}$$
> 
> **Resultado:** campo orientado $45^\circ$ respecto al eje $x$ positivo.

## FUERZA SOBRE UNA CARGA DE PRUEBA

Una vez calculado el campo total, la fuerza sobre una carga $q_0$ situada en $P$ es $\vec F=q_0\vec E$. No se incluye el campo propio de $q_0$ al calcular la fuerza que las otras cargas ejercen sobre ella.
