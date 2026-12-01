---
aliases: [Efecto Hall]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-01 06:24:49
rating:
tags: [Electricity]
---

# EFECTO HALL

> [!seealso]- MIRA TAMBIÉN
> - [Fuerza magnética y fuerza de Lorentz](magnetic_force.md)
> - [Campo magnético](magnetic_field.md)
> - [Potencial eléctrico y diferencia de potencial](../electrostatics/electric_potential.md)

> [!important] CONCEPTOS IMPORTANTES
> - La fuerza magnética desvía transversalmente a los portadores de corriente.
> - La acumulación de cargas en lados opuestos produce una tensión Hall.
> - La polaridad de la tensión permite identificar el signo de los portadores dominantes.
> - Los sensores Hall permiten medir campos magnéticos o detectar posiciones.

## DEFINICIÓN

El **efecto Hall** consiste en la aparición de una diferencia de potencial transversal en un material por el que circula una corriente cuando se encuentra sometido a un campo magnético con componente perpendicular al movimiento de los portadores.

## FUNCIONAMIENTO

1. La corriente establece una velocidad media de deriva de los portadores.
2. El campo magnético ejerce la fuerza $q\vec v_d\times\vec B$ y desvía los portadores hacia un lateral.
3. Se acumulan cargas y aparece un campo eléctrico transversal $\vec E_H$.
4. En equilibrio transversal, la fuerza eléctrica compensa a la magnética: $q(\vec E_H+\vec v_d\times\vec B)=0$.

Para una corriente convencional hacia $+x$ y campo hacia $+z$, los portadores, sean positivos o negativos, se desvían hacia $-y$ (aunque sus velocidades de deriva sean opuestas). El signo de la carga acumulada en ese borde sí depende del tipo de portador.

```text
        lateral +y
    +----------------+
 I  |                |  -> +x
 -->|                |
    +----------------+
        lateral -y
 B sale de la pagina (+z)
```

## TENSIÓN HALL

Consideramos una placa de ancho $w$ en la dirección transversal y grosor $t$ en la dirección del campo, con un único tipo de portadores de densidad numérica $n$. El campo es perpendicular a la corriente.

> [!abstract] FÓRMULA (MÓDULO)
> 
> $$|V_H|=v_dBw=\frac{IB}{n|q|t}$$
> 
> - $V_H$: tensión Hall (V).
> - $v_d$: rapidez de deriva ($\mathrm{m/s}$).
> - $n$: número de portadores por unidad de volumen ($\mathrm{m^{-3}}$).
> - $q$: carga de cada portador (C).
> - $t$: grosor (m), paralelo al campo.

La relación se obtiene usando $I=n|q|v_dwt$. El coeficiente Hall del modelo de un solo tipo de portador es $R_H=1/(nq)$; su signo identifica el signo de ese portador. En materiales con varios tipos de portadores, la interpretación requiere un modelo más completo.

> [!example] EJEMPLO
> Una placa tiene $n=10^{22}\ \mathrm{m^{-3}}$, portadores de módulo de carga $1.602\times10^{-19}\ \mathrm C$, grosor $t=0.001\ \mathrm m$, corriente $I=0.1\ \mathrm A$ y campo $B=0.2\ \mathrm T$.
> 
> $$|V_H|=\frac{0.1\times0.2}{10^{22}\times1.602\times10^{-19}\times0.001}\approx0.0125\ \mathrm V$$
> 
> **Resultado:** aproximadamente $12.5\ \mathrm{mV}$.

## APLICACIONES

- Medición de campo magnético.
- Detección sin contacto de la posición de un imán o un elemento móvil.
- Detección de corriente a partir de su campo magnético.
- Caracterización de semiconductores.
