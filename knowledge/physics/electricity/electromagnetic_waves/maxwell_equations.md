---
aliases: [Ecuaciones de Maxwell]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-01 06:24:27
rating:
tags: [Electricity]
---

# ECUACIONES DE MAXWELL

> [!seealso]- MIRA TAMBIÉN
> - [Ley de Gauss](../electrostatics/gauss_law.md)
> - [Ley de Ampère](../magnetism/ampere_law.md)
> - [Ley de Faraday](../electromagnetic_induction/faradays_law.md)
> - [Flujo magnético](../electromagnetic_induction/magnetic_flux.md)
> - [Propiedades de las ondas electromagnéticas](wave_properties.md)

> [!important] CONCEPTOS IMPORTANTES
> - Las cuatro ecuaciones de Maxwell describen el electromagnetismo clásico.
> - Las cargas eléctricas son fuentes del campo eléctrico; no existen monopolos magnéticos en esta teoría.
> - Un campo magnético variable puede generar un campo eléctrico con circulación no nula.
> - Las corrientes y los campos eléctricos variables generan circulación magnética.

## DEFINICIÓN

Las **ecuaciones de Maxwell** reúnen las relaciones fundamentales entre campos eléctricos, campos magnéticos, cargas y corrientes. No se restringen a campos estacionarios: describen también los campos que cambian con el tiempo y permiten predecir la existencia de ondas electromagnéticas.

Usaremos su forma integral en el vacío, con las cargas y corrientes presentes descritas explícitamente. $S$ representa una superficie, $C$ una curva cerrada que limita una superficie abierta, $d\vec A$ un elemento de área orientado y $d\vec l$ un desplazamiento tangente a una curva. La orientación de $C$ y la normal de $S$ siguen la regla de la mano derecha.

## LEY DE GAUSS ELÉCTRICA

> [!abstract] FÓRMULA
> 
> $$\oint_S\vec E\cdot d\vec A=\frac{Q_{\mathrm{int}}}{\varepsilon_0}$$

El flujo eléctrico neto por una superficie cerrada es proporcional a la carga neta encerrada. Una carga positiva produce flujo neto saliente; una negativa, entrante.

## LEY DE GAUSS MAGNÉTICA

> [!abstract] FÓRMULA
> 
> $$\oint_S\vec B\cdot d\vec A=0$$

El flujo magnético neto por cualquier superficie cerrada es nulo. No hay un término análogo a la carga eléctrica encerrada para el magnetismo clásico. Esto no significa que el campo magnético sea cero.

## LEY DE FARADAY

> [!abstract] FÓRMULA
> 
> $$\oint_C\vec E\cdot d\vec l=-\frac{d}{dt}\int_S\vec B\cdot d\vec A$$

Un flujo magnético variable a través de una superficie limitada por una curva fija produce circulación del campo eléctrico. El signo negativo expresa la oposición a la variación del flujo (ley de Lenz). A diferencia del campo electrostático, este campo eléctrico inducido puede realizar trabajo neto sobre una carga que recorre una trayectoria cerrada.

## LEY DE AMPÈRE-MAXWELL

> [!abstract] FÓRMULA
> 
> $$\oint_C\vec B\cdot d\vec l=\mu_0\int_S\vec J\cdot d\vec A+\mu_0\varepsilon_0\frac{d}{dt}\int_S\vec E\cdot d\vec A$$
> 
> - $\vec J$: densidad de corriente de conducción ($\mathrm{A/m^2}$).
> - $\int_S\vec J\cdot d\vec A=I_{\mathrm{enc}}$: corriente que atraviesa la superficie (A).
> - $\mu_0$: permeabilidad magnética del vacío.
> - $\varepsilon_0$: permitividad eléctrica del vacío.

La primera parte es la ley de Ampère magnetostática. Maxwell añadió la segunda para describir la contribución de un campo eléctrico variable. Se denomina **corriente de desplazamiento** a $I_d=\varepsilon_0\,d\Phi_E/dt$, aunque no supone necesariamente que las cargas atraviesen físicamente la superficie.

> [!example] EJEMPLO - CONDENSADOR QUE SE CARGA
> Entre las placas de un condensador ideal no hay corriente de conducción, pero al cargarse cambia el campo eléctrico entre ellas. La ley de Ampère-Maxwell explica por qué hay campo magnético también en esa región. Si $d\Phi_E/dt=10^{10}\ \mathrm{N\cdot m^2/(C\cdot s)}$:
> 
> $$I_d=8.854\times10^{-12}\times10^{10}=0.08854\ \mathrm A$$

## FORMA DIFERENCIAL

Las ecuaciones también pueden escribirse de forma local, para cada punto del espacio:

| LEY             | EXPRESIÓN                                                                    |
|:--------------- |:---------------------------------------------------------------------------- |
| Gauss eléctrica | $\nabla\cdot\vec E=\rho/\varepsilon_0$                                       |
| Gauss magnética | $\nabla\cdot\vec B=0$                                                        |
| Faraday         | $\nabla\times\vec E=-\partial\vec B/\partial t$                              |
| Ampère-Maxwell  | $\nabla\times\vec B=\mu_0\vec J+\mu_0\varepsilon_0\partial\vec E/\partial t$ |

- $\rho$: densidad volumétrica de carga ($\mathrm{C/m^3}$).
- $\nabla\cdot$: divergencia; describe el flujo neto que sale de una región infinitesimal por unidad de volumen.
- $\nabla\times$: rotacional; describe la circulación local del campo.

Esta notación es más compacta, pero no es imprescindible dominarla para interpretar las leyes en su forma integral.

## ONDAS ELECTROMAGNÉTICAS

En el vacío sin cargas ni corrientes, las variaciones de los campos eléctrico y magnético están acopladas. Las ecuaciones admiten soluciones que se propagan como ondas con rapidez:

$$c=\frac{1}{\sqrt{\mu_0\varepsilon_0}}\approx3.00\times10^8\ \mathrm{m/s}$$

El resultado coincide con la velocidad de la luz en el vacío. No implica que los campos se creen alternativamente con un retraso temporal: en una onda plana sinusoidal que se propaga en el vacío, ambos están en fase.
