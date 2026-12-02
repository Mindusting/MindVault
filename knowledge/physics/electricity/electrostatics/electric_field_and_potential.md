---
aliases: [Relación entre campo eléctrico y potencial]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-02 03:59:48
rating:
tags: [Electricity]
---

# RELACIÓN ENTRE CAMPO ELÉCTRICO Y POTENCIAL

> [!seealso]- MIRA TAMBIÉN
> - [Potencial eléctrico y diferencia de potencial](electric_potential.md)
> - [Potencial de cargas continuas](electric_potential_continuous_charges.md)
> - [Conductores y aislantes](conductors_and_insulators.md)
> - [Herramientas matemáticas para el electromagnetismo](../mathematical_tools.md)

> [!important] CONCEPTOS IMPORTANTES
> - El campo electrostático apunta en la dirección en la que el potencial decrece más rápidamente.
> - El campo se obtiene mediante el gradiente negativo del potencial.
> - Un campo nulo en una región implica un potencial constante en cada parte conectada de ella, no necesariamente cero.
> - Las superficies equipotenciales son perpendiculares al campo donde este no es nulo.

## DEFINICIÓN

El campo eléctrico y el potencial son dos formas de describir la misma interacción electrostática. El potencial describe la energía por unidad de carga; el campo describe la fuerza por unidad de carga. Cuanto más rápido cambia el potencial con la posición, mayor es el campo.

## DEL POTENCIAL AL CAMPO

Si el potencial depende de una sola coordenada $x$:

> [!abstract] FÓRMULA
> 
> $$E_x=-\frac{dV}{dx}$$
> 
> Si el potencial solo depende de la distancia radial $r$:
> 
> $$E_r=-\frac{dV}{dr}$$

En tres dimensiones, el gradiente reúne las derivadas parciales respecto a cada coordenada:

$$\vec E=-\nabla V=-\left(\frac{\partial V}{\partial x},\frac{\partial V}{\partial y},\frac{\partial V}{\partial z}\right)$$

El signo negativo indica que el campo apunta hacia donde el potencial disminuye. Sus unidades equivalentes son $\mathrm{N/C}$ y $\mathrm{V/m}$.

> [!example] EJEMPLO 1 - CAMPO A PARTIR DE UN POTENCIAL LINEAL
> Si $V(x)=60-15x$ en voltios, con $x$ en metros:
> 
> $$E_x=-\frac{d}{dx}(60-15x)=15\ \mathrm{V/m}$$
> 
> El campo es constante y apunta hacia $+x$.

> [!example] EJEMPLO 2 - CAMPO DE UNA CARGA PUNTUAL
> Partimos del potencial $V(r)=kQ/r=kQr^{-1}$.
> 
> $$E_r=-\frac{d}{dr}(kQr^{-1})=\frac{kQ}{r^2}$$
> 
> El signo de $Q$ determina si el campo es radial saliente o entrante.

## DEL CAMPO AL POTENCIAL

La operación inversa consiste en integrar el campo:

$$V_B=V_A-\int_A^B\vec E\cdot d\vec l$$

Necesitamos conocer un valor de referencia $V_A$. La integral de línea tiene el mismo valor para cualquier trayectoria entre los puntos en electrostática.

> [!example] EJEMPLO
> En una región con campo uniforme $E_x=-10\ \mathrm{V/m}$, si $V(0)=5\ \mathrm V$:
> 
> $$V(3)=5-\int_0^3(-10)\,dx=35\ \mathrm V$$
> 
> El potencial crece al avanzar contra el campo.

## SUPERFICIES EQUIPOTENCIALES

Una superficie equipotencial contiene puntos con el mismo potencial. Desplazar una carga a lo largo de ella no requiere trabajo neto de la fuerza electrostática ($W=-q\Delta V=0$). El campo, cuando no es nulo, es perpendicular a la superficie.

```text
V=30 V     V=20 V     V=10 V
   |          |          |
-->|--------->|--------->|--> E
   |          |          |
```

Las equipotenciales de una carga puntual aislada son esferas concéntricas. Las de un campo uniforme son planos perpendiculares al campo. La superficie de un conductor en equilibrio electrostático también es equipotencial.

> [!warning] NO CONFUNDIR
> - $V=0$ en un punto no implica $\vec E=0$ allí.
> - $\vec E=0$ en un punto no implica $V=0$ allí.
> - Si $V$ es constante en toda una región, el campo es cero en su interior.
> - Si $\vec E$ es cero en una región conectada, el potencial es constante en ella.
