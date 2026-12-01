---
aliases: [Ley de Biot-Savart]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-01 06:24:41
rating:
tags: [Electricity]
---

# LEY DE BIOT-SAVART

> [!seealso]- MIRA TAMBIÉN
> - [Campo magnético de cargas en movimiento](magnetic_field_moving_charges.md)
> - [Espiras, imanes y solenoides](current_loops_and_solenoids.md)
> - [Ley de Ampère](ampere_law.md)
> - [Herramientas matemáticas para el electromagnetismo](../mathematical_tools.md)

> [!important] CONCEPTOS IMPORTANTES
> - La ley de Biot-Savart calcula el campo magnético creado por corrientes estacionarias.
> - Cada elemento de corriente contribuye con un campo vectorial.
> - La distancia al punto de observación y la orientación del elemento deben tenerse en cuenta.
> - El campo de un elemento disminuye con $1/r^2$; el de un hilo infinito completo disminuye con $1/r$.

## DEFINICIÓN

La **ley de Biot-Savart** relaciona el campo magnético en un punto con la corriente que circula por un conductor. Para una corriente estacionaria $I$, dividimos el conductor en elementos de longitud $d\vec l$ orientados según el sentido de la corriente.

> [!abstract] FÓRMULA
> 
> $$d\vec B=\frac{\mu_0}{4\pi}\frac{I\,d\vec l\times\hat r}{r^2}$$
> 
> $$\vec B=\frac{\mu_0 I}{4\pi}\int_C\frac{d\vec l\times\hat r}{r^2}$$
> 
> - $I$: corriente (A).
> - $d\vec l$: elemento de longitud del conductor (m).
> - $\hat r$: vector unitario desde el elemento al punto estudiado.
> - $r$: distancia del elemento al punto (m).
> - $C$: trayectoria del conductor.

## PROCEDIMIENTO

Se escoge un sistema de coordenadas, se expresa cada elemento del conductor y el vector que lo conecta con el punto de observación, se calcula el producto vectorial y se integran sus componentes. La simetría puede hacer que algunas componentes se cancelen.

### HILO RECTO INFINITO

Un hilo en el eje $z$ conduce una corriente $I$ hacia $+z$. Para un punto situado a distancia perpendicular $a$, todas las contribuciones apuntan en la dirección tangencial alrededor del hilo. La magnitud se calcula mediante:

$$B=\frac{\mu_0 I}{4\pi}\int_{-\infty}^{\infty}\frac{a}{(a^2+z^2)^{3/2}}\,dz$$

> [!abstract] RESULTADO
> 
> $$B=\frac{\mu_0 I}{2\pi a}$$

Para un hilo finito simétrico respecto al punto, de longitud $2l$, la misma integral entre $-l$ y $l$ da $B=\mu_0 I l/(2\pi a\sqrt{a^2+l^2})$. La corriente real debe cerrar un circuito; esta última fórmula describe únicamente la contribución de ese segmento.

### ESPIRA CIRCULAR

Para una espira circular de radio $a$, un punto a distancia axial $z$ se encuentra a distancia $\sqrt{a^2+z^2}$ de todos los elementos. Las componentes transversales se cancelan y las axiales se suman.

> [!abstract] FÓRMULA
> 
> $$B_z=\frac{\mu_0Ia^2}{2(a^2+z^2)^{3/2}}$$
> 
> Se elige el eje positivo según la normal de la espira determinada por la corriente. En el centro ($z=0$), $B=\mu_0 I/(2a)$.

## EJEMPLOS

> [!example] EJEMPLO 1 - HILO RECTO LARGO
> Un hilo conduce $5\ \mathrm A$. Calculamos el campo a $0.1\ \mathrm m$ del hilo, lejos de sus extremos.
> 
> $$B\approx\frac{4\pi\times10^{-7}\times5}{2\pi\times0.1}=10^{-5}\ \mathrm T$$
> 
> El campo es tangencial a la circunferencia de radio $0.1\ \mathrm m$ alrededor del hilo.

> [!example] EJEMPLO 2 - ESPIRA
> Una espira circular de radio $0.05\ \mathrm m$ conduce $2\ \mathrm A$.
> 
> $$B=\frac{4\pi\times10^{-7}\times2}{2\times0.05}\approx2.51\times10^{-5}\ \mathrm T$$
> 
> Si se duplica su radio manteniendo la corriente, el campo en su centro se reduce a la mitad.
