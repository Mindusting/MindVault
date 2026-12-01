---
aliases: [Campo magnético de cargas en movimiento]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-01 06:24:56
rating:
tags: [Electricity]
---

# CAMPO MAGNÉTICO DE CARGAS EN MOVIMIENTO

> [!seealso]- MIRA TAMBIÉN
> - [Campo magnético](magnetic_field.md)
> - [Fuerza magnética y fuerza de Lorentz](magnetic_force.md)
> - [Ley de Biot-Savart](biot_savart_law.md)
> - [Herramientas matemáticas para el electromagnetismo](../mathematical_tools.md)

> [!important] CONCEPTOS IMPORTANTES
> - Una carga en movimiento puede generar tanto campo eléctrico como campo magnético.
> - El campo magnético de una carga puntual móvil es perpendicular a su velocidad y a la dirección radial.
> - La expresión elemental de este campo es una aproximación para velocidades pequeñas frente a la de la luz.
> - No hay que confundir la carga que genera el campo con la carga que experimenta una fuerza.

## DEFINICIÓN

Una carga eléctrica en movimiento produce un campo magnético. Para una carga puntual que se mueve a velocidad constante mucho menor que la velocidad de la luz ($v\ll c$), podemos emplear una expresión análoga a la ley de Coulomb, pero con un producto vectorial.

> [!abstract] FÓRMULA
> 
> $$\vec B=\frac{\mu_0}{4\pi}\frac{q(\vec v\times\hat r)}{r^2}$$
> 
> $$B=\frac{\mu_0}{4\pi}\frac{|q|v\sin\theta}{r^2}$$
> 
> - $q$: carga que se mueve (C).
> - $\vec v$: velocidad de esa carga ($\mathrm{m/s}$).
> - $\hat r$: vector unitario desde la carga al punto de observación.
> - $r$: distancia hasta ese punto (m).
> - $\theta$: ángulo entre $\vec v$ y $\hat r$.
> - $\mu_0/(4\pi)\approx10^{-7}\ \mathrm{T\cdot m/A}$.

El campo es máximo para un punto situado perpendicularmente a la velocidad a una distancia dada, y nulo para un punto sobre la recta del movimiento. El signo de la carga cambia el sentido del resultado.

## COMPARACIÓN CON EL CAMPO ELÉCTRICO

En esta aproximación, $\vec E\approx kq\hat r/r^2$ y $\vec B\approx\vec v\times\vec E/c^2$. Ambos campos disminuyen como $1/r^2$ para una dirección fija respecto a una carga puntual de velocidad constante no relativista. La fórmula no describe por sí sola el campo de una carga que acelera ni el de un hilo completo.

> [!example] EJEMPLO 1 - CAMPO PERPENDICULAR
> Una carga $q=2\ \mu\mathrm C$ se mueve hacia $+x$ a $1000\ \mathrm{m/s}$. El punto de observación está a $0.1\ \mathrm m$ de la carga en dirección $+y$.
> 
> $$B=10^{-7}\frac{(2\times10^{-6})(1000)}{0.1^2}=2\times10^{-8}\ \mathrm T$$
> 
> Como $\hat x\times\hat y=\hat z$, el campo apunta hacia $+z$.

> [!example] EJEMPLO 2 - CAMPO EN EL EJE DEL MOVIMIENTO
> Si observamos la misma carga desde un punto situado en la recta del movimiento, $\theta=0^\circ$ o $180^\circ$.
> 
> $$B=0\ \mathrm T$$
> 
> Esto no significa que el campo eléctrico sea cero.

## DE LAS CARGAS A LA CORRIENTE

En un hilo conductor hay muchas cargas móviles. La suma de sus contribuciones magnéticas puede expresarse en función de la corriente convencional y pequeños segmentos del hilo, como establece la ley de Biot-Savart.
