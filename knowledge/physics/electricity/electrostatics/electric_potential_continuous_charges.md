---
aliases: [Potencial de cargas continuas]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-02 03:59:33
rating:
tags: [Electricity]
---

# POTENCIAL DE CARGAS CONTINUAS

> [!seealso]- MIRA TAMBIÉN
> - [Potencial de cargas puntuales](electric_potential_point_charges.md)
> - [Campo eléctrico de cargas continuas](electric_field_continuous_charges.md)
> - [Relación entre campo eléctrico y potencial](electric_field_and_potential.md)
> - [Ley de Gauss](gauss_law.md)

> [!important] CONCEPTOS IMPORTANTES
> - Cada elemento de carga $dq$ contribuye al potencial con $dV=k\,dq/r$.
> - El potencial se integra como un escalar, sin descomponerlo en componentes.
> - Una distribución infinita puede exigir una referencia de potencial a distancia finita.
> - El potencial de una corteza esférica cargada es constante en su interior.

## DEFINICIÓN

Para obtener el potencial de una distribución continua, se divide la carga en pequeños elementos y se suman sus potenciales. Se puede partir de una densidad lineal, superficial o volumétrica.

> [!abstract] FÓRMULA
> 
> $$dV=k\frac{dq}{r},\qquad V=k\int\frac{dq}{r}$$
> 
> - $dq$: elemento de carga con signo (C).
> - $r$: distancia del elemento al punto de observación (m).
> - La fórmula supone que podemos escoger $V(\infty)=0$ y que la integral converge.

## DISTRIBUCIONES HABITUALES

### ANILLO CARGADO

Un anillo de radio $a$ y carga total uniforme $Q$ tiene todos sus elementos a la misma distancia de un punto sobre el eje, situado a una distancia $z$ del centro. Esa distancia es $r=\sqrt{a^2+z^2}$.

$$V(z)=\frac{k}{\sqrt{a^2+z^2}}\int dq$$

> [!abstract] FÓRMULA
> 
> $$V(z)=\frac{kQ}{\sqrt{a^2+z^2}}$$

En el centro, $V(0)=kQ/a$ aunque el campo allí sea nulo. Lejos del anillo el potencial se aproxima al de una carga puntual.

> [!example] EJEMPLO
> $a=0.3\ \mathrm m$, $z=0.4\ \mathrm m$ y $Q=2\ \mu\mathrm C$.
> 
> $$r=\sqrt{0.3^2+0.4^2}=0.5\ \mathrm m$$
> 
> $$V=8.99\times10^9\frac{2\times10^{-6}}{0.5}=35960\ \mathrm V$$

### DISCO UNIFORME

Un disco de radio $a$ y densidad superficial $\sigma$ se descompone en anillos de radio $s$ y carga $dq=2\pi\sigma s\,ds$. En su eje:

$$V(z)=2\pi k\sigma\int_0^a\frac{s}{\sqrt{s^2+z^2}}\,ds$$

> [!abstract] FÓRMULA
> 
> $$V(z)=\frac{\sigma}{2\varepsilon_0}\left(\sqrt{a^2+z^2}-|z|\right)$$

En el centro, $V(0)=\sigma a/(2\varepsilon_0)$. El valor absoluto permite utilizar la fórmula a ambos lados del disco. Para obtener el campo axial fuera del disco se deriva el potencial con respecto a $z$ y se cambia el signo.

### CORTEZA ESFÉRICA

Una corteza esférica de radio $a$ y carga uniforme $Q$ genera fuera de ella el campo de una carga puntual y dentro un campo nulo. El potencial debe ser continuo en $r=a$.

> [!abstract] FÓRMULA
> 
> $$V(r)=\begin{cases}\dfrac{kQ}{a},&r\le a\\[4pt]\dfrac{kQ}{r},&r>a\end{cases}$$

En el interior el potencial es constante, no necesariamente cero. Para dos cortezas concéntricas de radios $a<b$ y cargas $+Q$ (interior) y $-Q$ (exterior):

$$V(a)-V(b)=kQ\left(\frac1a-\frac1b\right)$$

### HILO RECTO INFINITO

El campo radial es $E_r=\lambda/(2\pi\varepsilon_0 r)$. No podemos escoger el infinito como potencial cero, pues la integral diverge. Elegimos un radio de referencia finito $r_0$.

> [!abstract] FÓRMULA
> 
> $$V(r)-V(r_0)=-\frac{\lambda}{2\pi\varepsilon_0}\ln\left(\frac{r}{r_0}\right)$$

Se obtiene integrando $-E_r\,dr$ entre $r_0$ y $r$. El argumento del logaritmo es adimensional.

> [!example] EJEMPLO
> Para $\lambda=1\ \mu\mathrm{C/m}$, tomando $V(1\ \mathrm m)=0$, calculamos el potencial a 2 m.
> 
> $$V(2)=-\frac{10^{-6}}{2\pi(8.854\times10^{-12})}\ln 2\approx-12459\ \mathrm V$$
> 
> El potencial disminuye al alejarse de un hilo de carga positiva.
