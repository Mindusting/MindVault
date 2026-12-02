---
aliases: [Campo eléctrico de cargas continuas]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-02 03:56:59
rating:
tags: [Electricity]
---

# CAMPO ELÉCTRICO DE CARGAS CONTINUAS

> [!seealso]- MIRA TAMBIÉN
> - [Campo eléctrico de cargas discretas](electric_field_discrete_charges.md)
> - [Ley de Gauss](gauss_law.md)
> - [Potencial de cargas continuas](electric_potential_continuous_charges.md)
> - [Herramientas matemáticas para el electromagnetismo](../mathematical_tools.md)

> [!important] CONCEPTOS IMPORTANTES
> - Una distribución continua aproxima muchas cargas discretas repartidas por un objeto.
> - La densidad de carga puede ser lineal, superficial o volumétrica.
> - El campo de toda la distribución se obtiene integrando campos infinitesimales.
> - La simetría permite cancelar componentes antes de integrar.

## DEFINICIÓN

Cuando la carga eléctrica está repartida por una región (un hilo, una lámina o un cuerpo tridimensional), tratar cada partícula individual puede ser impracticable. Una **distribución continua de carga** describe cuánto valor de carga corresponde a cada pequeña región del objeto. Es una aproximación macroscópica compatible con la cuantización de la carga.

## DENSIDAD DE CARGA

| DISTRIBUCIÓN | DENSIDAD              | ELEMENTO DE CARGA      | UNIDAD           |
|:------------ |:--------------------- |:---------------------- |:---------------- |
| Hilo         | $\lambda=dQ/dl$       | $dq=\lambda\,dl$       | $\mathrm{C/m}$   |
| Superficie   | $\sigma=dQ/dA$        | $dq=\sigma\,dA$        | $\mathrm{C/m^2}$ |
| Volumen      | $\rho=dQ/d\mathcal V$ | $dq=\rho\,d\mathcal V$ | $\mathrm{C/m^3}$ |

Si la carga es uniforme, las densidades son constantes: $\lambda=Q/l$, $\sigma=Q/A$, $\rho=Q/\mathcal V$. Si no es uniforme, es necesario conocer su dependencia de la posición.

> [!example] EJEMPLO
> Un hilo de 2 m tiene una carga uniforme de $6\ \mu\mathrm C$.
> 
> $$\lambda=\frac{6\times10^{-6}}{2}=3\times10^{-6}\ \mathrm{C/m}$$
> 
> Un tramo de $0.1\ \mathrm m$ contiene $3\times10^{-7}\ \mathrm C$.

## CAMPO DE UNA DISTRIBUCIÓN

Dividimos el objeto en elementos de carga $dq$. Cada elemento es suficientemente pequeño para tratarlo como una carga puntual. Después sumamos todos los campos mediante una integral.

> [!abstract] FÓRMULA
> 
> $$d\vec E=k\frac{dq}{r^2}\hat r$$
> 
> $$\vec E=k\int\frac{\hat r}{r^2}\,dq$$
> 
> - $r$: distancia desde el elemento de carga al punto de observación (m).
> - $\hat r$: vector unitario desde ese elemento hasta el punto.
> - $dq$: carga del elemento, con signo (C).

Tanto $r$ como $\hat r$ pueden cambiar de un elemento a otro. No se puede sacar $r$ fuera de la integral salvo que sea constante en toda la distribución.

## DISTRIBUCIONES HABITUALES

### ANILLO CARGADO

Consideramos un anillo de radio $a$, carga total uniforme $Q$ y un punto a distancia $z$ de su centro sobre el eje perpendicular a su plano. Cada elemento está a la misma distancia $r=\sqrt{a^2+z^2}$. Las componentes transversales se cancelan por pares; las axiales se suman.

> [!abstract] FÓRMULA
> 
> $$E_z=k\frac{Qz}{(a^2+z^2)^{3/2}}$$

Se obtiene proyectando $dE$ sobre el eje: $dE_z=kz\,dq/(a^2+z^2)^{3/2}$ y usando $\int dq=Q$. En el centro ($z=0$), el campo es nulo por simetría. Lejos del anillo se aproxima al de una carga puntual.

> [!example] EJEMPLO
> Si $a=0.3\ \mathrm m$, $z=0.4\ \mathrm m$ y $Q=2\ \mu\mathrm C$:
> 
> $$E_z=8.99\times10^9\frac{(2\times10^{-6})(0.4)}{(0.3^2+0.4^2)^{3/2}}$$
> 
> $$E_z=57536\ \mathrm{N/C}$$
> 
> Apunta hacia $+z$.

### DISCO CARGADO

Un disco uniforme de radio $a$ y densidad $\sigma$ se puede descomponer en anillos concéntricos de radio $s$ y grosor $ds$. Cada anillo tiene $dq=\sigma 2\pi s\,ds$. Para un punto en su eje con $z>0$:

$$E_z=2\pi k\sigma\int_0^a\frac{zs}{(s^2+z^2)^{3/2}}\,ds$$

> [!abstract] FÓRMULA
> 
> $$E_z=\frac{\sigma}{2\varepsilon_0}\left(1-\frac{z}{\sqrt{z^2+a^2}}\right)$$

Cuando el radio aumenta indefinidamente, se obtiene el campo de un plano infinito: $E_z=\sigma/(2\varepsilon_0)$ para el lado $z>0$.

### SEGMENTO CARGADO

Un segmento uniforme de longitud $2a$ ocupa el eje $x$ entre $-a$ y $a$. El punto de observación está a altura $y>0$ sobre su centro. Se cancelan las componentes horizontales.

$$E_y=k\lambda\int_{-a}^{a}\frac{y}{(x^2+y^2)^{3/2}}\,dx=\frac{2k\lambda a}{y\sqrt{a^2+y^2}}$$

Si $a$ es muy grande comparado con $y$, se aproxima al campo de un hilo infinito, $E_y=2k\lambda/y$.

### PLANOS INFINITOS PARALELOS

Un plano uniforme positivo produce un campo que sale por ambos lados; un plano negativo produce un campo que entra. Dos planos infinitos con densidades $+\sigma$ y $-\sigma$ producen, entre ellos, un campo uniforme $E=\sigma/\varepsilon_0$ dirigido del positivo al negativo. Fuera se cancelan.

```text
 + + + + + + +    plano positivo
 v v v v v v v    campo entre los planos
 - - - - - - -    plano negativo
```

> [!tip] NOTA
> No todas las distribuciones requieren resolver integrales complicadas. Si tienen simetría esférica, cilíndrica o plana, la ley de Gauss suele ser una opción más sencilla.
