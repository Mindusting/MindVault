---
aliases: [Flujo eléctrico]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-02 03:57:13
rating:
tags: [Electricity]
---

# FLUJO ELÉCTRICO

> [!seealso]- MIRA TAMBIÉN
> - [Campo eléctrico](electric_field.md)
> - [Ley de Gauss](gauss_law.md)
> - [Herramientas matemáticas para el electromagnetismo](../mathematical_tools.md)
> - [Flujo magnético](../electromagnetic_induction/magnetic_flux.md)

> [!important] CONCEPTOS IMPORTANTES
> - El flujo mide la componente del campo eléctrico que atraviesa una superficie.
> - Es una magnitud escalar con signo.
> - El ángulo se mide respecto a la normal, no respecto al plano de la superficie.
> - En una superficie cerrada se utiliza la normal exterior.

## DEFINICIÓN

El **flujo eléctrico** ($\Phi_E$) caracteriza cuánto campo eléctrico atraviesa una superficie orientada. Podemos imaginar una ventana atravesada por líneas de campo; al girarla, cambia la parte del campo que pasa perpendicularmente por ella, aunque el campo no cambie.

## SUPERFICIE PLANA Y CAMPO UNIFORME

> [!abstract] FÓRMULA
> 
> $$\Phi_E=\vec E\cdot\vec A=EA\cos\theta$$
> 
> - $E$: módulo del campo ($\mathrm{N/C}$).
> - $A$: área de la superficie ($\mathrm{m^2}$).
> - $\vec A=A\hat n$: vector área perpendicular al plano.
> - $\theta$: ángulo entre el campo y la normal elegida.
> - $\Phi_E$: flujo eléctrico ($\mathrm{N\cdot m^2/C}$).

|   ÁNGULO    | FLUJO |
|:-----------:|:-----:|
|  $0^\circ$  | $EA$  |
| $90^\circ$  |  $0$  |
| $180^\circ$ | $-EA$ |

Si el campo es paralelo al plano, es perpendicular a la normal: no atraviesa la superficie.

## SUPERFICIE ARBITRARIA

En una superficie curva o con campo variable, dividimos el área en elementos $d\vec A=\hat n\,dA$ y sumamos sus aportaciones.

$$\Phi_E=\int_S\vec E\cdot d\vec A$$

Si la superficie es cerrada, escribimos $\oint_S$ y elegimos las normales hacia fuera. Las contribuciones salientes son positivas y las entrantes, negativas. La suma puede ser cero aunque exista campo sobre cada parte de la superficie.

> [!example] EJEMPLO 1 - SUPERFICIE INCLINADA
> $E=200\ \mathrm{N/C}$, $A=0.3\ \mathrm{m^2}$ y la normal forma $60^\circ$ con el campo.
> 
> $$\Phi_E=200\times0.3\times\cos60^\circ=30\ \mathrm{N\cdot m^2/C}$$
> 
> Si se invierte la orientación de la normal, el flujo es $-30\ \mathrm{N\cdot m^2/C}$.

> [!example] EJEMPLO 2 - CAJA EN UN CAMPO UNIFORME
> Un cubo de lado 1 m se encuentra en un campo uniforme de $100\ \mathrm{N/C}$ paralelo al eje $x$.
> 
> - Cara derecha: flujo saliente $+100\ \mathrm{N\cdot m^2/C}$.
> - Cara izquierda: flujo entrante $-100\ \mathrm{N\cdot m^2/C}$.
> - Las otras cuatro caras: flujo nulo.
> 
> **Resultado:** el flujo total del cubo es cero, no su campo eléctrico.
