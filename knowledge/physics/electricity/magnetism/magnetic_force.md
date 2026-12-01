---
aliases: [Fuerza magnética y fuerza de Lorentz]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-01 06:25:00
rating:
tags: [Electricity]
---

# FUERZA MAGNÉTICA Y FUERZA DE LORENTZ

> [!seealso]- MIRA TAMBIÉN
> - [Campo magnético](magnetic_field.md)
> - [Efecto Hall](hall_effect.md)
> - [Espiras, imanes y solenoides](current_loops_and_solenoids.md)
> - [Herramientas matemáticas para el electromagnetismo](../mathematical_tools.md)

> [!important] CONCEPTOS IMPORTANTES
> - La fuerza magnética sobre una carga depende de su velocidad, carga y campo magnético.
> - La fuerza es perpendicular a la velocidad y al campo.
> - Un campo magnético por sí solo no realiza trabajo sobre una carga puntual.
> - Una carga que se mueve perpendicularmente a un campo uniforme describe una circunferencia.

## FUERZA SOBRE UNA CARGA

Una carga eléctrica de valor $q$ que se mueve con velocidad $\vec v$ en un campo magnético $\vec B$ experimenta la fuerza magnética:

> [!abstract] FÓRMULA
> 
> $$\vec F_B=q(\vec v\times\vec B)$$
> 
> $$F_B=|q|vB\sin\theta$$
> 
> - $q$: carga (C).
> - $v$: rapidez ($\mathrm{m/s}$).
> - $B$: magnitud del campo (T).
> - $\theta$: ángulo entre la velocidad y el campo.
> - $F_B$: módulo de la fuerza (N).

Si $\theta=0^\circ$ o $180^\circ$, la fuerza es cero. Si $\theta=90^\circ$, es máxima. Para una carga positiva su sentido sigue la regla del producto vectorial de la mano derecha. Para una carga negativa se invierte ese sentido.

La fuerza total si existen campo eléctrico y magnético es la **fuerza de Lorentz**:

$$\vec F=q(\vec E+\vec v\times\vec B)$$

> [!example] EJEMPLO
> $q=2\ \mu\mathrm C$, $\vec v$ dirigida hacia $+x$ con $v=3000\ \mathrm{m/s}$ y $\vec B$ hacia $+y$ con $B=0.5\ \mathrm T$.
> 
> $$F_B=2\times10^{-6}\times3000\times0.5=0.003\ \mathrm N$$
> 
> La fuerza apunta hacia $+z$. Si la carga es negativa, apunta hacia $-z$.

## MOVIMIENTO DE UNA PARTÍCULA CARGADA

El campo magnético no cambia la rapidez de una partícula si es la única fuerza que actúa, pues $P=\vec F_B\cdot\vec v=0$. Sí puede cambiar la dirección de su velocidad.

Si la velocidad es perpendicular a un campo uniforme, la fuerza magnética actúa como fuerza centrípeta. En el régimen no relativista:

> [!abstract] FÓRMULAS
> 
> $$|q|vB=\frac{mv^2}{r}$$
> 
> $$r=\frac{mv}{|q|B},\qquad T=\frac{2\pi m}{|q|B}$$
> 
> - $m$: masa (kg).
> - $r$: radio de la órbita (m).
> - $T$: periodo, tiempo para completar una vuelta (s).

Si la velocidad tiene una componente paralela al campo, esta no cambia y la componente perpendicular genera una rotación: el movimiento es helicoidal. En el caso no relativista, el periodo no depende del radio ni de la rapidez.

> [!example] EJEMPLO
> Un protón ($m\approx1.67\times10^{-27}\ \mathrm{kg}$, $q\approx1.60\times10^{-19}\ \mathrm C$) entra perpendicularmente a $B=0.2\ \mathrm T$ con rapidez $10^5\ \mathrm{m/s}$.
> 
> $$r=\frac{(1.67\times10^{-27})(10^5)}{(1.60\times10^{-19})(0.2)}\approx0.00522\ \mathrm m$$
> 
> $$T=\frac{2\pi(1.67\times10^{-27})}{(1.60\times10^{-19})(0.2)}\approx3.28\times10^{-7}\ \mathrm s$$

## FUERZA SOBRE UN CONDUCTOR CON CORRIENTE

Las cargas móviles de un cable experimentan una fuerza magnética que se transmite al conductor.

> [!abstract] FÓRMULA
> 
> $$\vec F_B=I(\vec l\times\vec B),\qquad F_B=IlB\sin\theta$$
> 
> - $I$: intensidad de corriente (A).
> - $\vec l$: vector longitud del tramo, orientado según la corriente convencional (m).
> - $\theta$: ángulo entre el tramo orientado y el campo.
> 
> Válida para un tramo recto situado en un campo uniforme.

> [!example] EJEMPLO
> Un tramo de cable de $0.2\ \mathrm m$ conduce $3\ \mathrm A$ perpendicularmente a un campo de $0.5\ \mathrm T$.
> 
> $$F_B=3\times0.2\times0.5=0.3\ \mathrm N$$
> 
> El sentido se obtiene con la regla de la mano derecha aplicada a la corriente convencional y al campo.
