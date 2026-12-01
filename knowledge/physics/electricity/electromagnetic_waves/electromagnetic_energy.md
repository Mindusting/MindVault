---
aliases: [Energía electromagnética y vector de Poynting]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-01 06:24:15
rating:
tags: [Electricity]
---

# ENERGÍA ELECTROMAGNÉTICA Y VECTOR DE POYNTING

> [!seealso]- MIRA TAMBIÉN
> - [Propiedades de las ondas electromagnéticas](wave_properties.md)
> - [Espectro electromagnético](electromagnetic_spectrum.md)
> - [Inductancia y energía magnética](../electromagnetic_induction/inductance.md)
> - [Ecuaciones de Maxwell](maxwell_equations.md)

> [!important] CONCEPTOS IMPORTANTES
> - Los campos eléctrico y magnético almacenan energía y las ondas electromagnéticas la transportan.
> - La densidad de energía se mide en julios por metro cúbico.
> - El vector de Poynting representa el flujo instantáneo de energía por unidad de superficie.
> - La intensidad media de una onda sinusoidal en el vacío es proporcional al cuadrado de su amplitud.

## DENSIDAD DE ENERGÍA

La energía de un campo electromagnético se reparte entre su componente eléctrica y su componente magnética. La densidad de energía es la cantidad de energía almacenada por unidad de volumen.

> [!abstract] FÓRMULAS (VACÍO)
> 
> $$u_E=\frac12\varepsilon_0E^2$$
> 
> $$u_B=\frac{B^2}{2\mu_0}$$
> 
> $$u=u_E+u_B$$
> 
> - $u_E,u_B,u$: densidades de energía ($\mathrm{J/m^3}$).
> - $E$: módulo instantáneo del campo eléctrico (V/m).
> - $B$: módulo instantáneo del campo magnético (T).

Para una onda plana que se propaga en el vacío, $E=cB$ y $c^2=1/(\mu_0\varepsilon_0)$. Por tanto, las dos contribuciones son iguales en cada instante:

$$u_E=u_B,\qquad u=\varepsilon_0E^2=\frac{B^2}{\mu_0}=\frac{EB}{\mu_0c}$$

Estas últimas igualdades no son generales para campos eléctricos y magnéticos arbitrarios; requieren la relación de una onda plana propagante en el vacío.

## VECTOR DE POYNTING

El **vector de Poynting** ($\vec S$) describe la dirección y el flujo de energía electromagnética en un punto. Su dirección coincide con la del transporte de energía.

> [!abstract] FÓRMULA (VACÍO)
> 
> $$\vec S=\frac{1}{\mu_0}(\vec E\times\vec B)$$
> 
> - $\vec S$: flujo de energía por unidad de área y tiempo ($\mathrm{W/m^2}$).
> 
> Para una onda plana con campos perpendiculares:
> 
> $$S=\frac{EB}{\mu_0}=cu$$

El producto vectorial da una dirección perpendicular a ambos campos. La potencia instantánea que atraviesa una superficie se obtiene con $P=\int_A\vec S\cdot d\vec A$.

## INTENSIDAD MEDIA

El valor instantáneo del vector de Poynting cambia durante una oscilación sinusoidal. La **intensidad** $I$ es el promedio temporal de la potencia transportada por unidad de área perpendicular a la propagación. Como el promedio de $\cos^2$ en un periodo vale $1/2$:

> [!abstract] FÓRMULA (ONDA PLANA SINUSOIDAL EN EL VACÍO)
> 
> $$I=\langle S\rangle=\frac12c\varepsilon_0E_0^2=\frac{cB_0^2}{2\mu_0}=\frac{E_0B_0}{2\mu_0}$$
> 
> - $E_0,B_0$: amplitudes máximas, no valores eficaces.
> - $I$: intensidad media ($\mathrm{W/m^2}$).

Si la amplitud eléctrica se duplica, la intensidad se multiplica por cuatro. Si se utiliza el valor eficaz $E_{\mathrm{rms}}=E_0/\sqrt2$, la expresión equivalente es $I=c\varepsilon_0 E_{\mathrm{rms}}^2$.

Para una fuente puntual ideal que radia potencia media $P$ uniformemente en todas las direcciones sin absorción, $I=P/(4\pi r^2)$: la energía se reparte sobre esferas de área creciente.

## EJEMPLOS

> [!example] EJEMPLO 1 - INTENSIDAD DE UNA ONDA
> Una onda plana en el vacío tiene amplitud eléctrica $E_0=100\ \mathrm{V/m}$.
> 
> $$I=\frac12(3\times10^8)(8.854\times10^{-12})(100)^2$$
> 
> $$I\approx13.28\ \mathrm{W/m^2}$$
> 
> A través de una superficie perpendicular de $0.2\ \mathrm{m^2}$, la potencia media es $P=IA\approx2.66\ \mathrm W$.

> [!example] EJEMPLO 2 - ENERGÍA TRANSPORTADA
> Una onda de intensidad media $20\ \mathrm{W/m^2}$ incide perpendicularmente sobre una superficie de $0.5\ \mathrm{m^2}$ durante 3 s.
> 
> $$P=IA=20\times0.5=10\ \mathrm W$$
> 
> $$U=P\Delta t=10\times3=30\ \mathrm J$$
> 
> Esta es la energía incidente; la energía absorbida dependerá de las propiedades de la superficie.

> [!note] NO CONFUNDIR
> La energía total $U$ (J), la densidad de energía $u$ ($\mathrm{J/m^3}$), la potencia $P$ (W), la intensidad media $I$ ($\mathrm{W/m^2}$) y la energía de un fotón $hf$ (J) son magnitudes diferentes. El campo eléctrico y el magnético de una onda plana en el vacío están en fase y tienen densidades de energía iguales, no se alternan entre sí.
