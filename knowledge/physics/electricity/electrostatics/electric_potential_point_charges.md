---
aliases: [Potencial de cargas puntuales]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-02 03:59:22
rating:
tags: [Electricity]
---

# POTENCIAL DE CARGAS PUNTUALES

> [!seealso]- MIRA TAMBIÉN
> - [Potencial eléctrico y diferencia de potencial](electric_potential.md)
> - [Campo eléctrico de cargas discretas](electric_field_discrete_charges.md)
> - [Potencial de cargas continuas](electric_potential_continuous_charges.md)

> [!important] CONCEPTOS IMPORTANTES
> - El potencial de una carga puntual disminuye en módulo con $1/r$, no con $1/r^2$.
> - El potencial total es la suma algebraica de los potenciales individuales.
> - Con referencia cero en el infinito, una carga positiva genera potencial positivo y una negativa, negativo.
> - La energía potencial de dos cargas depende del signo de ambas y del medio.

## DEFINICIÓN

El **potencial de Coulomb** describe el potencial generado por una carga puntual $Q$ a una distancia $r$. Tomamos el potencial en el infinito como cero.

> [!abstract] FÓRMULA
> 
> $$V=k\frac{Q}{r}$$
> 
> - $Q$: carga que genera el potencial (C).
> - $r$: distancia hasta la carga (m), con $r>0$.
> - $k\approx8.99\times10^9\ \mathrm{N\cdot m^2/C^2}$ en el vacío.
> - $V$: potencial eléctrico (V).

El signo de $Q$ no se elimina. El potencial es escalar: no tiene una dirección en el espacio. El modelo puntual no proporciona un valor finito en la posición de la propia carga.

## PRINCIPIO DE SUPERPOSICIÓN

> [!abstract] FÓRMULA
> 
> $$V(P)=k\sum_{i=1}^{n}\frac{Q_i}{r_i}$$
> 
> $r_i$ es la distancia de cada carga al punto $P$.

A diferencia del campo eléctrico, no es necesario proyectar componentes ni usar vectores. Se suman valores positivos y negativos.

## ENERGÍA POTENCIAL DE DOS CARGAS

Si una carga $q$ se coloca a distancia $r$ de otra carga $Q$, la energía de interacción del sistema de dos cargas es:

$$U=qV=k\frac{Qq}{r}$$

- Mismo signo: $U>0$. Separarlas reduce la energía potencial.
- Signo contrario: $U<0$. Separarlas aumenta la energía potencial.
- A distancia infinita: $U$ tiende a cero.

En un sistema de varias cargas, la energía total de interacción se obtiene sumando una vez cada pareja, $U=k\sum_{i<j}Q_iQ_j/r_{ij}$. No se cuenta la energía propia de cada carga puntual.

## EJEMPLOS

> [!example] EJEMPLO 1 - POTENCIAL DE UNA CARGA
> Para $Q=1\ \mu\mathrm C$ a $r=1\ \mathrm m$:
> 
> $$V=8.99\times10^9\frac{10^{-6}}{1}=8990\ \mathrm V$$
> 
> Si duplicamos la distancia, el potencial es $4495\ \mathrm V$. El campo, en cambio, se reduce a la cuarta parte.

> [!example] EJEMPLO 2 - POTENCIAL NULO Y CAMPO NO NULO
> Dos cargas de $+1\ \mu\mathrm C$ y $-1\ \mu\mathrm C$ están separadas 2 m. En el punto medio cada distancia vale 1 m.
> 
> $$V=k\frac{10^{-6}}{1}+k\frac{-10^{-6}}{1}=0\ \mathrm V$$
> 
> Los dos campos apuntan de la carga positiva a la negativa. Por tanto, se suman:
> 
> $$E=2k\frac{10^{-6}}{1^2}=17980\ \mathrm{N/C}$$
> 
> **Resultado:** potencial cero, pero campo eléctrico distinto de cero.

> [!example] EJEMPLO 3 - ENERGÍA DE INTERACCIÓN
> Dos cargas de $+2\ \mu\mathrm C$ y $-3\ \mu\mathrm C$ están separadas $0.5\ \mathrm m$.
> 
> $$U=8.99\times10^9\frac{(2\times10^{-6})(-3\times10^{-6})}{0.5}=-0.10788\ \mathrm J$$
> 
> Su energía potencial es negativa con respecto a la separación infinita.
