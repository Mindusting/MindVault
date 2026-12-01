---
aliases: [Inductancia y energía magnética]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-01 06:23:54
rating:
tags: [Electricity]
---

# INDUCTANCIA Y ENERGÍA MAGNÉTICA

> [!seealso]- MIRA TAMBIÉN
> - [Ley de Faraday](faradays_law.md)
> - [Ley de Lenz](lenz_law.md)
> - [Circuitos RL (LR)](rl_circuits.md)
> - [Espiras, imanes y solenoides](../magnetism/current_loops_and_solenoids.md)

> [!important] CONCEPTOS IMPORTANTES
> - Una bobina almacena energía en su campo magnético mientras circula corriente.
> - La autoinducción produce una fem que se opone al cambio de la corriente que la genera.
> - La inductancia se mide en henrios (H).
> - La energía almacenada en un inductor lineal es proporcional al cuadrado de la corriente.

## DEFINICIÓN

Un **inductor** es un componente diseñado para presentar inductancia. Suele estar formado por una bobina, con o sin núcleo magnético. Al circular corriente por él se genera un campo magnético, que a su vez atraviesa las propias espiras.

La **autoinductancia** ($L$) es la relación entre el enlace de flujo magnético propio de un circuito y la corriente que lo produce, para un sistema de geometría fija y comportamiento magnético lineal.

> [!abstract] FÓRMULA
> 
> $$\Psi=LI,\qquad L=\frac{\Psi}{I}$$
> 
> - $\Psi$: enlace de flujo ($N\Phi_B$ si todas las vueltas reciben el mismo flujo).
> - $I$: intensidad (A).
> - $L$: inductancia (H).
> 
> $$1\ \mathrm H=1\ \mathrm{Wb/A}=1\ \mathrm{V\cdot s/A}$$

Para un solenoide largo de longitud $l$, área transversal $A$ y $N$ vueltas, con núcleo de aire:

$$L\approx\frac{\mu_0N^2 A}{l}$$

Se obtiene utilizando $B=\mu_0NI/l$, $\Phi_B=BA$ y $\Psi=N\Phi_B$. El número de vueltas aparece al cuadrado porque influye tanto en el campo como en el enlace de flujo.

## AUTOINDUCCIÓN

Al cambiar la corriente también cambia el flujo propio. Según Faraday y Lenz:

> [!abstract] FÓRMULA
> 
> $$\mathcal E_{\mathrm{auto}}=-L\frac{dI}{dt}$$
> 
> Válida para $L$ constante.

La fem inducida se opone al cambio de corriente. Con la convención pasiva de signos (corriente que entra por el terminal positivo), la caída de tensión del inductor es $v_L=L\,dI/dt$. No son dos fenómenos distintos, sino dos convenciones de signo.

> [!example] EJEMPLO
> En una bobina de $0.2\ \mathrm H$, la corriente aumenta uniformemente $3\ \mathrm A$ en $0.1\ \mathrm s$.
> 
> $$\mathcal E_{\mathrm{auto}}=-0.2\frac{3}{0.1}=-6\ \mathrm V$$
> 
> La fem tiene el sentido que se opone al aumento de corriente.

## ENERGÍA MAGNÉTICA ALMACENADA

Para aumentar la corriente de una bobina desde cero, una fuente debe entregar energía contra la autoinducción. Un inductor ideal almacena esa energía, en lugar de disiparla como lo haría una resistencia.

$$P=v_LI=LI\frac{dI}{dt}$$

Integrando desde corriente cero hasta $I$:

> [!abstract] FÓRMULA
> 
> $$U_B=\int_0^I Li\,di=\frac12LI^2$$
> 
> - $U_B$: energía magnética almacenada (J).

> [!example] EJEMPLO
> Una bobina de $L=0.5\ \mathrm H$ transporta $I=4\ \mathrm A$.
> 
> $$U_B=\frac12\times0.5\times4^2=4\ \mathrm J$$
> 
> Si se duplica la corriente, la energía se cuadruplica (si $L$ permanece constante).

En el vacío, la densidad de energía del campo magnético es $u_B=B^2/(2\mu_0)$, medida en $\mathrm{J/m^3}$.

## INDUCCIÓN MUTUA

Si el flujo creado por la corriente $I_1$ en una bobina enlaza una segunda bobina, se puede definir una inductancia mutua $M$ mediante $\Psi_2=MI_1$. Con geometría y $M$ constantes, $\mathcal E_2=-M\,dI_1/dt$.

Este fenómeno es la base de los transformadores. Se distingue de la autoinducción porque el campo de una bobina induce una fem en otra.
