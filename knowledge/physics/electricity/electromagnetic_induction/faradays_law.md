---
aliases: [Ley de Faraday]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-01 06:23:50
rating:
tags: [Electricity]
---

# LEY DE FARADAY

> [!seealso]- MIRA TAMBIÉN
> - [Flujo magnético](magnetic_flux.md)
> - [Ley de Lenz](lenz_law.md)
> - [Inductancia y energía magnética](inductance.md)
> - [Ecuaciones de Maxwell](../electromagnetic_waves/maxwell_equations.md)

> [!important] CONCEPTOS IMPORTANTES
> - Una variación del flujo magnético enlazado por un circuito induce una fuerza electromotriz.
> - La fuerza electromotriz se mide en voltios, no en newtons.
> - No hace falta que el campo magnético cambie si cambia el área o la orientación de la espira.
> - Una fem inducida puede existir sin corriente; para que circule corriente se necesita un camino conductor cerrado.

## DEFINICIÓN

La **inducción electromagnética** es el fenómeno por el cual una variación del flujo magnético asociado a un circuito produce una fuerza electromotriz (fem). La ley de Faraday establece cuánto vale esta fem.

> [!abstract] FÓRMULA
> 
> $$\mathcal E=-\frac{d\Phi_B}{dt}$$
> 
> Para $N$ espiras atravesadas por el mismo flujo:
> 
> $$\mathcal E=-N\frac{d\Phi_B}{dt}=-\frac{d\Psi}{dt}$$
> 
> - $\mathcal E$: fuerza electromotriz inducida (V).
> - $\Phi_B$: flujo por una espira (Wb).
> - $\Psi$: enlace total de flujo (Wb, contando vueltas).
> - $t$: tiempo (s).
> 
> El signo negativo corresponde a la ley de Lenz. Para una variación finita, la fem media es $\overline{\mathcal E}=-N\Delta\Phi_B/\Delta t$.

La fem representa el trabajo por unidad de carga asociado a recorrer el circuito. Para un lazo estacionario en un campo magnético variable, el campo eléctrico inducido no es conservativo: su circulación puede ser distinta de cero.

## FORMAS DE INDUCIR UNA FEM

- Mover un imán acercándolo o alejándolo de una bobina.
- Cambiar la corriente que genera el campo magnético próximo a la bobina.
- Girar una espira en un campo magnético uniforme.
- Deformar la espira cambiando el área que encierra.

Una espira rígida que se mueve en un campo completamente uniforme sin cambiar de área ni orientación no experimenta fem neta por esa traslación. Un flujo constante, aunque sea grande, no produce fem neta en el lazo.

### FEM DE MOVIMIENTO

Una barra conductora de longitud $l$ que se mueve con velocidad $v$ dentro de un campo $B$ puede separar cargas por la fuerza magnética. Si barra, velocidad y campo son mutuamente perpendiculares, el módulo de la diferencia de potencial entre extremos en circuito abierto es:

$$|\mathcal E|=Blv$$

En otras orientaciones, hay que considerar la proyección de $\vec v\times\vec B$ a lo largo de la barra. El simple movimiento de un conductor no garantiza una fem.

## GENERADOR Y TRANSFORMADOR

En un generador ideal, una bobina de área $A$ gira a velocidad angular constante $\omega$ dentro de un campo uniforme. Si su normal está alineada con el campo en $t=0$:

$$\Phi_B=BA\cos(\omega t)$$

$$\mathcal E=NBA\omega\sin(\omega t)$$

La energía mecánica del giro se convierte en energía eléctrica si se conecta una carga al generador. Un transformador, en cambio, emplea la variación de corriente en una bobina primaria para inducir una fem en una secundaria. Una corriente continua estable en el primario no produce una fem sostenida en el secundario.

## EJEMPLOS

> [!example] EJEMPLO 1 - CAMPO VARIABLE
> Una bobina de 50 espiras de $0.02\ \mathrm{m^2}$ permanece con su plano perpendicular al campo y su normal alineada con él. La magnitud del campo aumenta uniformemente de $0.1\ \mathrm T$ a $0.5\ \mathrm T$ en $0.2\ \mathrm s$.
> 
> $$\Delta\Phi_B=(0.5-0.1)\times0.02=0.008\ \mathrm{Wb}$$
> 
> $$\mathcal E=-50\frac{0.008}{0.2}=-2\ \mathrm V$$
> 
> El signo es relativo a la orientación elegida. El módulo de la fem es 2 V.

> [!example] EJEMPLO 2 - BARRA EN MOVIMIENTO
> Una barra de $0.4\ \mathrm m$ se mueve a $3\ \mathrm{m/s}$ perpendicularmente a un campo de $0.2\ \mathrm T$, con la barra orientada según $\vec v\times\vec B$.
> 
> $$|\mathcal E|=0.2\times0.4\times3=0.24\ \mathrm V$$
