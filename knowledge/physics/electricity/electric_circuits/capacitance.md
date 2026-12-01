---
aliases: ["Capacitancia y condensadores"]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-01 07:18:52
rating:
tags: [Electricity]
---

# CAPACITANCIA Y CONDENSADORES

> [!seealso]- MIRA TAMBIÉN
> - [Potencial eléctrico](../electrostatics/electric_potential.md)
> - [Conductores y aislantes](../electrostatics/conductors_and_insulators.md)
> - [Circuitos RC](rc_circuits.md)
> - [Reactancia y fase en circuitos de corriente alterna](reactance.md)
> - [Memoria dinámica de acceso aleatorio (DRAM)](../../memory/dram.md)

> [!important] CONCEPTOS IMPORTANTES
> - Un condensador almacena cargas opuestas en dos conductores separados por un aislante.
> - La capacitancia relaciona carga y tensión.
> - La tensión de un condensador ideal no cambia instantáneamente con una corriente finita.
> - La energía queda almacenada en el campo eléctrico.

## DEFINICIÓN

Un **condensador** (*capacitor*) está formado por dos conductores, denominados armaduras, separados por un medio aislante llamado **dieléctrico**. Al conectar una fuente, esta extrae electrones de una armadura y los deposita en la otra. Así aparecen cargas $+Q$ y $-Q$ y un campo eléctrico entre ellas.

```text
        armaduras
           +Q -Q
     ----- |  | -----
           |  |
          aislante
```

La carga neta del conjunto puede seguir siendo cero; decir que almacena una carga $Q$ se refiere a la magnitud de la carga de una armadura. La **capacitancia** mide cuánta carga se separa por cada voltio de diferencia de potencial.

> [!abstract] FÓRMULA
> 
> $$C=\frac{Q}{V},\qquad Q=CV$$
> 
> - $C$: capacitancia (F).
> - $Q$: magnitud de la carga de una armadura (C).
> - $V$: diferencia de potencial entre armaduras (V).
> 
> $$1\ \mathrm F=1\ \mathrm{C/V}$$

El faradio es una unidad grande: son comunes $\mu\mathrm F=10^{-6}\ \mathrm F$, $\mathrm{nF}=10^{-9}\ \mathrm F$ y $\mathrm{pF}=10^{-12}\ \mathrm F$.

## CONDENSADOR DE PLACAS PARALELAS

Si las placas de área $A$ están separadas por una distancia $d$ pequeña frente a sus dimensiones, se desprecia el campo de borde. Para un dieléctrico lineal y homogéneo:

$$E\approx\frac{Q}{\varepsilon A},\qquad V=Ed$$

> [!abstract] FÓRMULA
> 
> $$C=\frac{\varepsilon A}{d},\qquad \varepsilon=\varepsilon_r\varepsilon_0$$
> 
> - $\varepsilon_0\approx8.854\times10^{-12}\ \mathrm{F/m}$: permitividad del vacío.
> - $\varepsilon_r$: permitividad relativa del dieléctrico.
> - $A$: área enfrentada ($\mathrm{m^2}$).
> - $d$: separación (m).

Aumentar el área, reducir la separación o usar un dieléctrico de mayor permitividad aumenta la capacitancia. El dieléctrico no es un conductor: su polarización modifica el campo y la relación entre carga y tensión.

> [!example] EJEMPLO
> Dos placas de $0.01\ \mathrm{m^2}$ separadas 1 mm en el vacío presentan $C\approx8.854\times10^{-11}\ \mathrm F=88.54\ \mathrm{pF}$. Con un dieléctrico ideal de $\varepsilon_r=4$, la capacitancia es aproximadamente 354 pF.

## CORRIENTE Y TENSIÓN

Con la convención pasiva (la corriente entra por el terminal positivo), para $C$ constante:

> [!abstract] FÓRMULA
> 
> $$i_C=\frac{dq}{dt}=C\frac{dv_C}{dt}$$

Si la tensión no cambia, la corriente ideal es cero. Por eso un condensador conectado a una fuente continua mediante una resistencia deja de conducir corriente cuando termina el transitorio. En alterna, su tensión cambia periódicamente y aparece una corriente de carga y descarga. No es necesario que los electrones atraviesen el dieléctrico.

## ENERGÍA ALMACENADA

Para aumentar la carga de una armadura en $dq$, es necesario transferir energía $dU=v\,dq$. Como $v=q/C$ aumenta mientras se carga:

> [!abstract] FÓRMULA
> 
> $$U=\int_0^Q\frac{q}{C}\,dq=\frac{Q^2}{2C}=\frac12 CV^2=\frac12 QV$$
> 
> $U$ se mide en julios (J).

> [!example] EJEMPLO
> Un condensador de $100\ \mu\mathrm F$ a 10 V tiene $Q=10^{-3}\ \mathrm C$ y $U=0.005\ \mathrm J=5\ \mathrm{mJ}$. A 20 V su carga se duplica, pero su energía se cuadruplica.

## ASOCIACIONES

### EN PARALELO

Las tensiones son iguales y las cargas se suman:

$$C_{\mathrm{eq}}=C_1+C_2+\cdots+C_n$$

### EN SERIE

Si los nodos internos están inicialmente neutros y aislados, las magnitudes de las cargas son iguales y las tensiones se suman:

$$\frac1{C_{\mathrm{eq}}}=\frac1{C_1}+\frac1{C_2}+\cdots+\frac1{C_n}$$

> [!example] EJEMPLO
> Dos condensadores de 6 y 3 microfaradios dan 9 microfaradios en paralelo y 2 microfaradios en serie. Las fórmulas tienen la estructura inversa a las de las resistencias.

## CONDENSADORES REALES

Presentan fugas de corriente, resistencia serie y una tensión máxima nominal. Algunos son polarizados y requieren una polaridad determinada. La carga no se conserva indefinidamente en un condensador real: este hecho es fundamental para entender el refresco de la [Memoria dinámica de acceso aleatorio (DRAM)](../../memory/dram.md).
