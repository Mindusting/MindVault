---
aliases: [Campo magnético]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-01 06:24:52
rating:
tags: [Electricity]
---

# CAMPO MAGNÉTICO

> [!seealso]- MIRA TAMBIÉN
> - [Fuerza magnética y fuerza de Lorentz](magnetic_force.md)
> - [Campo magnético de cargas en movimiento](magnetic_field_moving_charges.md)
> - [Ley de Biot-Savart](biot_savart_law.md)
> - [Ley de Ampère](ampere_law.md)
> - [Herramientas matemáticas para el electromagnetismo](../mathematical_tools.md)

> [!important] CONCEPTOS IMPORTANTES
> - El campo magnético $\vec B$ es una magnitud vectorial medida en teslas (T).
> - Las cargas en movimiento, las corrientes y los imanes pueden generar campos magnéticos.
> - Las líneas de campo magnético no tienen principio ni final; el flujo magnético neto por una superficie cerrada es cero.
> - La dirección del campo de una corriente se determina mediante la regla de la mano derecha.

## DEFINICIÓN

El **campo magnético** ($\vec B$) describe la interacción magnética en cada punto del espacio. Una carga eléctrica en movimiento puede experimentar una fuerza debido a él; también pueden hacerlo corrientes eléctricas e imanes.

Un imán permanente posee polos norte y sur. Si se divide un imán en dos, se obtienen dos imanes con sus propios polos, no polos magnéticos aislados. El magnetismo de los materiales se relaciona con los momentos magnéticos microscópicos y su organización.

## UNIDAD DE MEDIDA

La unidad del Sistema Internacional es el **tesla** ($\mathrm T$).

$$1\ \mathrm T=1\ \frac{\mathrm N}{\mathrm{A\cdot m}}=1\ \frac{\mathrm{Wb}}{\mathrm{m^2}}$$

El gauss (G) es otra unidad de campo magnético: $1\ \mathrm G=10^{-4}\ \mathrm T$.

> [!abstract] PERMEABILIDAD DEL VACÍO
> 
> $$\mu_0\approx4\pi\times10^{-7}\ \mathrm{T\cdot m/A}$$
> 
> Esta constante aparece en las expresiones de campos magnéticos en el vacío. En medios materiales la respuesta magnética puede ser diferente.

## LÍNEAS DE CAMPO

Las líneas de campo indican la dirección tangente a $\vec B$ y su intensidad relativa. Fuera de un imán van del polo norte al sur; dentro regresan del sur al norte, formando lazos. No se cruzan en puntos donde el campo está definido y no es nulo.

```text
   /------->-------\
  /                 \
 [ N <------------ S ]
  \                 /
   \------->-------/
```

## CORRIENTE ELÉCTRICA Y CAMPO MAGNÉTICO

La corriente convencional se define en el sentido en que se moverían cargas positivas. En un metal los electrones se desplazan, en promedio, en el sentido contrario.

Un cable rectilíneo largo con corriente genera líneas de campo circulares alrededor del cable. Para saber su sentido, apunta el pulgar de la mano derecha en el sentido de la corriente; los dedos curvados indican el sentido de las líneas magnéticas.

Para un cable ideal infinito, $B=\mu_0 I/(2\pi r)$, donde $r$ es la distancia perpendicular al cable. Esta fórmula se desarrolla en la ley de Ampère.

> [!example] EJEMPLO
> Una corriente sale perpendicularmente de la página hacia el observador. Sus líneas de campo giran en sentido antihorario vistas por ese observador. Si la corriente entra en la página, giran en sentido horario.

## CAMPO ELÉCTRICO Y MAGNÉTICO

| PROPIEDAD                | CAMPO ELÉCTRICO                     | CAMPO MAGNÉTICO       |
|:------------------------ |:----------------------------------- |:--------------------- |
| Símbolo                  | $\vec E$                            | $\vec B$              |
| Unidad                   | $\mathrm{N/C}$ o $\mathrm{V/m}$     | $\mathrm T$           |
| Fuerza sobre carga       | $q\vec E$                           | $q\vec v\times\vec B$ |
| Carga en reposo          | Puede experimentar fuerza           | Fuerza magnética nula |
| Líneas de campo estático | Pueden empezar o terminar en cargas | No tienen extremos    |

Ambos campos forman parte del electromagnetismo; pueden estar relacionados cuando varían en el tiempo.
