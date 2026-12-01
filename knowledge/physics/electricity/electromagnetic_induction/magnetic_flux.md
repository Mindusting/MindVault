---
aliases: [Flujo magnético]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-01 06:24:01
rating:
tags: [Electricity]
---

# FLUJO MAGNÉTICO

> [!seealso]- MIRA TAMBIÉN
> - [Campo magnético](../magnetism/magnetic_field.md)
> - [Flujo eléctrico](../electrostatics/electric_flux.md)
> - [Ley de Faraday](faradays_law.md)
> - [Ecuaciones de Maxwell](../electromagnetic_waves/maxwell_equations.md)

> [!important] CONCEPTOS IMPORTANTES
> - El flujo magnético es una magnitud escalar con signo y se mide en webers (Wb).
> - Para un campo uniforme depende del área y de la proyección del campo sobre su normal.
> - El flujo puede cambiar aunque el módulo del campo permanezca constante.
> - El flujo magnético neto por cualquier superficie cerrada es cero.

## DEFINICIÓN

El **flujo magnético** ($\Phi_B$) mide la contribución del campo magnético que atraviesa una superficie orientada. Es análogo al flujo eléctrico, pero utiliza el campo magnético $\vec B$.

> [!abstract] FÓRMULA
> 
> $$\Phi_B=\int_S\vec B\cdot d\vec A$$
> 
> Para una superficie plana de área $A$ y un campo uniforme:
> 
> $$\Phi_B=BA\cos\theta$$
> 
> - $B$: magnitud del campo (T).
> - $A$: área ($\mathrm{m^2}$).
> - $\theta$: ángulo entre $\vec B$ y la normal elegida.
> - $\Phi_B$: flujo magnético (Wb).
> 
> $$1\ \mathrm{Wb}=1\ \mathrm{T\cdot m^2}=1\ \mathrm{V\cdot s}$$

## ORIENTACIÓN DE LA SUPERFICIE

Si la normal apunta en el mismo sentido que el campo, el flujo es máximo y positivo. Si apunta en sentido contrario, es negativo. Si el campo es paralelo al plano, el flujo es cero.

```text
 B ->  ->  ->  |  ->  -> normal
 B ->  ->  ->  |  ->
               |
            superficie
```

Para una bobina de $N$ espiras, si todas están atravesadas por el mismo flujo, el enlace total de flujo es $\Psi=N\Phi_B$. La diferencia entre flujo por espira y enlace total resulta importante en la ley de Faraday.

## VARIACIÓN DEL FLUJO

El flujo puede variar si cambia $B$, el área encerrada o el ángulo de la superficie con respecto al campo. También puede cambiar al desplazar una espira rígida a una región de campo diferente.

## EJEMPLOS

> [!example] EJEMPLO 1 - ESPIRA RECTANGULAR
> Una espira de $0.2\ \mathrm m$ por $0.5\ \mathrm m$ está en un campo uniforme de $2\ \mathrm T$ perpendicular al plano y alineado con su normal.
> 
> $$A=0.2\times0.5=0.1\ \mathrm{m^2}$$
> 
> $$\Phi_B=2\times0.1\times\cos0^\circ=0.2\ \mathrm{Wb}$$

> [!example] EJEMPLO 2 - GIRO DE LA ESPIRA
> Si giramos esa espira hasta que su normal forme $60^\circ$ con el campo:
> 
> $$\Phi_B=2\times0.1\times\cos60^\circ=0.1\ \mathrm{Wb}$$
> 
> Si se coloca con el campo paralelo a su plano, el flujo pasa a ser cero.

## LEY DE GAUSS PARA EL MAGNETISMO

A diferencia de la ley de Gauss eléctrica, la magnética no tiene un término de carga encerrada:

$$\oint_S\vec B\cdot d\vec A=0$$

Las líneas magnéticas no tienen fuentes ni sumideros aislados en el electromagnetismo clásico. El flujo que sale de una superficie cerrada compensa el que entra. La ley no exige que el flujo a través de una superficie abierta, como el área de una espira, sea cero.
