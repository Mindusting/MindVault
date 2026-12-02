---
aliases: [Propiedades de las ondas electromagnéticas]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-01 06:24:31
rating:
tags: [Electricity]
---

# PROPIEDADES DE LAS ONDAS ELECTROMAGNÉTICAS

> [!seealso]- MIRA TAMBIÉN
> - [Ecuaciones de Maxwell](maxwell_equations.md)
> - [Espectro electromagnético](electromagnetic_spectrum.md)
> - [Energía electromagnética y vector de Poynting](electromagnetic_energy.md)
> - [Herramientas matemáticas para el electromagnetismo](../mathematical_tools.md)

> [!important] CONCEPTOS IMPORTANTES
> - Las ondas electromagnéticas son perturbaciones de los campos eléctrico y magnético que pueden propagarse en el vacío.
> - En una onda plana en el vacío los campos son perpendiculares entre sí y a la propagación.
> - En el vacío todas las frecuencias se propagan con la misma velocidad $c$.
> - La frecuencia y la longitud de onda se relacionan por $c=\lambda f$.

## DEFINICIÓN

Una **onda electromagnética** es una perturbación de los campos eléctrico y magnético que transporta energía a través del espacio. A diferencia del sonido, que necesita un medio material, las ondas electromagnéticas pueden propagarse en el vacío. Las cargas eléctricas aceleradas pueden emitir radiación electromagnética.

## PROPIEDADES DE UNA ONDA PERIÓDICA

| MAGNITUD           |  SÍMBOLO  | SIGNIFICADO                                       | UNIDAD |
|:------------------ |:---------:|:------------------------------------------------- |:------:|
| Longitud de onda   | $\lambda$ | Distancia entre puntos consecutivos de igual fase |   m    |
| Frecuencia         |    $f$    | Número de ciclos por segundo                      |   Hz   |
| Periodo            |    $T$    | Tiempo que dura un ciclo                          |   s    |
| Amplitud eléctrica |   $E_0$   | Máximo módulo del campo eléctrico sinusoidal      |  V/m   |
| Amplitud magnética |   $B_0$   | Máximo módulo del campo magnético sinusoidal      |   T    |

> [!abstract] FÓRMULAS
> 
> $$f=\frac1T,\qquad v=\lambda f$$
> 
> En el vacío, $v=c=299792458\ \mathrm{m/s}$ (valor exacto). En cálculos aproximados se emplea $3\times10^8\ \mathrm{m/s}$.
> 
> $$1\ \mathrm{Hz}=1\ \mathrm{s^{-1}}$$

La frecuencia no indica cuántos metros recorre la onda por segundo, sino cuántas oscilaciones completa. En un medio transparente la velocidad puede ser diferente, y puede depender de la frecuencia. Al atravesar una frontera estacionaria, la frecuencia se conserva y cambia la longitud de onda si cambia la velocidad.

## ONDA PLANA SINUSOIDAL

En una onda plana que avanza hacia $+x$, podemos representar el campo eléctrico en $+y$ y el campo magnético en $+z$:

$$\vec E(x,t)=E_0\cos(kx-\omega t)\hat y$$

$$\vec B(x,t)=B_0\cos(kx-\omega t)\hat z$$

Aquí $k=2\pi/\lambda$ es el número de onda (rad/m), no la constante de Coulomb, y $\omega=2\pi f$ es la frecuencia angular (rad/s).

Ambos campos oscilan con la misma frecuencia y fase; son máximos y nulos en los mismos puntos e instantes. Se cumple $E_0=cB_0$ en el vacío. Son ondas transversales porque la oscilación de los campos es perpendicular a la dirección de propagación.

```text
  E (+y)
  ^
  |
  +-------> propagacion (+x)
 /
B (+z, sale del plano xy)
```

La dirección de propagación coincide con la del producto vectorial $\vec E\times\vec B$.

La **polarización** describe la orientación de la oscilación del campo eléctrico. En el caso anterior es lineal en el eje $y$.

## EFECTO DOPPLER

El efecto Doppler es el cambio de frecuencia observada debido al movimiento relativo entre la fuente de una onda y el observador. Si se acercan radialmente, se observa una frecuencia mayor; si se alejan, una menor. La velocidad de la luz en el vacío no cambia por ese movimiento. Este fenómeno se utiliza, por ejemplo, en radar y astronomía.

> [!example] EJEMPLO 1 - ONDA DE RADIO
> Una onda de frecuencia $100\ \mathrm{MHz}=10^8\ \mathrm{Hz}$ se propaga en el vacío.
> 
> $$\lambda=\frac{3\times10^8}{10^8}=3\ \mathrm m$$
> 
> $$T=\frac1{10^8}=10^{-8}\ \mathrm s=10\ \mathrm{ns}$$

> [!example] EJEMPLO 2 - RELACIÓN ENTRE CAMPOS
> En una onda plana en el vacío, la amplitud eléctrica es $E_0=300\ \mathrm{V/m}$.
> 
> $$B_0=\frac{E_0}{c}=\frac{300}{3\times10^8}=10^{-6}\ \mathrm T$$
> 
> **Resultado:** amplitud magnética de $1\ \mu\mathrm T$.
