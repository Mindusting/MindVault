---
aliases: ["Resistencia eléctrica y ley de Ohm"]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-01 07:19:17
rating:
tags: [Electricity]
---

# RESISTENCIA ELÉCTRICA Y LEY DE OHM

> [!seealso]- MIRA TAMBIÉN
> - [Corriente eléctrica y circuitos de corriente continua](electric_current.md)
> - [Asociaciones de resistencias](resistor_associations.md)
> - [Leyes de Kirchhoff](kirchhoff_laws.md)
> - [Corriente alterna y valores eficaces](alternating_current.md)

> [!important] CONCEPTOS IMPORTANTES
> - La resistencia dificulta el paso de corriente.
> - La ley de Ohm describe componentes óhmicos con resistencia constante.
> - Una resistencia ideal transforma energía eléctrica en calor.
> - La resistividad es una propiedad del material; la resistencia depende también de la geometría.

## DEFINICIÓN

La **resistencia eléctrica** ($R$) cuantifica la oposición al paso de la corriente. En un metal, los portadores interactúan con la red cristalina y con sus defectos, de modo que parte de la energía que reciben del campo se transfiere al material. Este proceso explica el calentamiento por **efecto Joule**.

> [!abstract] LEY DE OHM
> 
> $$V=IR,\qquad I=\frac VR,\qquad R=\frac VI$$
> 
> - $V$: caída de tensión en el componente (V).
> - $I$: corriente que lo atraviesa (A).
> - $R$: resistencia ($\Omega$).
> 
> $$1\ \Omega=1\ \mathrm{V/A}$$

Un componente es **óhmico** si su relación $V/I$ permanece constante dentro del rango de operación estudiado. La gráfica de $V$ frente a $I$ es una recta de pendiente $R$. Un diodo o un filamento que se calienta notablemente no cumple en general ese modelo.

```mermaid
xychart
    title "Resistencia de 10 ohmios"
    x-axis "Corriente (A)" [0, 0.5, 1, 1.5, 2]
    y-axis "Tension (V)" 0 --> 20
    line [0, 5, 10, 15, 20]
```

> [!example] EJEMPLO
> Una resistencia de $220\ \Omega$ está conectada a una fuente ideal de 5 V.
> 
> $$I=5/220\approx0.02273\ \mathrm A=22.73\ \mathrm{mA}$$
> 
> Si se mantiene la misma resistencia y se duplica la tensión, se duplica la corriente.

## RESISTIVIDAD Y GEOMETRÍA

Para un conductor homogéneo de sección transversal constante:

> [!abstract] FÓRMULA
> 
> $$R=\rho\frac{l}{A}$$
> 
> - $\rho$: resistividad ($\Omega\cdot\mathrm m$).
> - $l$: longitud (m).
> - $A$: área de la sección transversal ($\mathrm{m^2}$).

Un cable más largo presenta mayor resistencia porque ofrece un camino más extenso. Un cable con mayor sección ofrece más caminos en paralelo y tiene menor resistencia. La resistividad depende del material y de la temperatura.

> [!example] EJEMPLO
> Un cable idealizado de cobre con $\rho=1.7\times10^{-8}\ \Omega\cdot\mathrm m$, longitud de 10 m y sección de $1\ \mathrm{mm^2}=10^{-6}\ \mathrm{m^2}$ presenta:
> 
> $$R=1.7\times10^{-8}\frac{10}{10^{-6}}=0.17\ \Omega$$

## POTENCIA DISIPADA

La potencia absorbida por una resistencia es $P=VI$. Sustituyendo la ley de Ohm se obtienen expresiones equivalentes.

> [!abstract] FÓRMULA
> 
> $$P=VI=I^2R=\frac{V^2}{R}$$
> 
> Si la potencia es constante, la energía convertida en calor durante $t$ es $W=Pt$.

> [!example] EJEMPLO
> Una resistencia de $100\ \Omega$ está sometida a 10 V.
> 
> $$I=0.1\ \mathrm A,\qquad P=10\times0.1=1\ \mathrm W$$
> 
> En 60 s disiparía 60 J. Una resistencia real debe elegirse con una potencia nominal y margen adecuados: no basta con que coincida su valor en ohmios.

## CÓDIGO DE COLORES DE RESISTENCIAS

En una resistencia de cuatro bandas, las dos primeras representan cifras significativas, la tercera el multiplicador y la cuarta la tolerancia.

| COLOR    | CIFRA | MULTIPLICADOR |
|:-------- | -----:| -------------:|
| Negro    |     0 |        $10^0$ |
| Marrón   |     1 |        $10^1$ |
| Rojo     |     2 |        $10^2$ |
| Naranja  |     3 |        $10^3$ |
| Amarillo |     4 |        $10^4$ |
| Verde    |     5 |        $10^5$ |
| Azul     |     6 |        $10^6$ |
| Violeta  |     7 |        $10^7$ |
| Gris     |     8 |        $10^8$ |
| Blanco   |     9 |        $10^9$ |
| Oro      |     - |     $10^{-1}$ |
| Plata    |     - |     $10^{-2}$ |

Como cuarta banda, oro indica tolerancia de $\pm5\%$ y plata de $\pm10\%$; marrón indica $\pm1\%$ y rojo $\pm2\%$. En resistencias de cinco bandas suelen emplearse tres cifras significativas.

> [!example] EJEMPLO
> Marrón, negro, rojo y oro: $10\times10^2=1000\ \Omega=1\ \mathrm{k\Omega}$, con tolerancia del 5 %. Su valor dentro de tolerancia está entre 950 y 1050 ohmios.

## ERRORES FRECUENTES

- A tensión fija, aumentar $R$ disminuye la potencia; a corriente fija, aumentarla incrementa la potencia. No hay contradicción: se está manteniendo constante una magnitud distinta.
- Una caída de tensión no significa que se pierdan electrones en una resistencia.
- No confundir el prefijo $\mathrm m$ (mili, $10^{-3}$) con $\mathrm M$ (mega, $10^6$).
