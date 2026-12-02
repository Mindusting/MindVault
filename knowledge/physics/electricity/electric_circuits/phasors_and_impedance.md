---
aliases: ["Fasores, impedancia y potencia en corriente alterna"]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-01 07:19:23
rating:
tags: [Electricity]
---

# FASORES, IMPEDANCIA Y POTENCIA EN CORRIENTE ALTERNA

> [!seealso]- MIRA TAMBIÉN
> - [Corriente alterna y valores eficaces](alternating_current.md)
> - [Reactancia y fase en circuitos de corriente alterna](reactance.md)
> - [Circuitos RLC en serie y en paralelo](rlc_circuits.md)
> - [Leyes de Kirchhoff](kirchhoff_laws.md)

> [!important] CONCEPTOS IMPORTANTES
> - Un fasor representa amplitud y fase de una sinusoide.
> - La impedancia compleja incorpora resistencia y reactancia.
> - Las corrientes y tensiones alternas desfasadas se suman como fasores, no como magnitudes positivas.
> - La potencia activa depende del coseno del desfase.

## DEFINICIÓN

Un **fasor** es una representación de una magnitud sinusoidal mediante un número complejo. Permite resolver un circuito lineal en régimen sinusoidal permanente sin escribir las derivadas en cada ecuación. Se utiliza una frecuencia común a todas las señales y se conserva la información sobre amplitud y fase.

Adoptaremos fasores con amplitud **eficaz**, de forma que $v(t)=\sqrt2 V_{\mathrm{ef}}\cos(\omega t+\varphi)$ se representa por:

$$\underline V=V_{\mathrm{ef}}e^{j\varphi}=V_{\mathrm{ef}}(\cos\varphi+j\sin\varphi)$$

En electricidad se usa $j$ para la unidad imaginaria ($j^2=-1$), pues $i$ suele representar la corriente. La notación subrayada indica un fasor, no un valor instantáneo. La magnitud de $a+jb$ es $\sqrt{a^2+b^2}$ y su fase se calcula con $\operatorname{atan2}(b,a)$.

## IMPEDANCIA COMPLEJA

La **impedancia** $\underline Z$ relaciona los fasores de tensión y corriente:

> [!abstract] FÓRMULA
> 
> $$\underline V=\underline Z\,\underline I,\qquad \underline Z=R+jX$$
> 
> $$|\underline Z|=\sqrt{R^2+X^2},\qquad \arg\underline Z=\operatorname{atan2}(X,R)$$
> 
> $R$ es la parte real, $X$ la reactancia con signo; ambas en ohmios.

| COMPONENTE  | IMPEDANCIA                           |
|:----------- |:------------------------------------ |
| Resistencia | $\underline Z_R=R$                   |
| Bobina      | $\underline Z_L=j\omega L=jX_L$      |
| Condensador | $\underline Z_C=1/(j\omega C)=-jX_C$ |

¿Por qué aparece $j$? Una derivada de $e^{j\omega t}$ equivale a multiplicar por $j\omega$. En una bobina $v=L\,di/dt$ se transforma en $\underline V=j\omega L\underline I$. En un condensador $i=C\,dv/dt$ se transforma en $\underline I=j\omega C\underline V$.

## ASOCIACIONES

En serie se suman las impedancias complejas, porque la corriente es común. En paralelo se suman sus inversas, porque la tensión es común:

$$\underline Z_{\mathrm{serie}}=\sum_k\underline Z_k$$

$$\frac1{\underline Z_{\mathrm{paralelo}}}=\sum_k\frac1{\underline Z_k}$$

La inversa se llama **admitancia**, $\underline Y=1/\underline Z$, y su unidad es el siemens (S). Se aplican las leyes de Kirchhoff a los fasores completos.

> [!example] EJEMPLO
> Una resistencia de 3 ohmios en serie con una reactancia inductiva de 4 ohmios presenta $\underline Z=3+j4\ \Omega$.
> 
> $$|\underline Z|=\sqrt{3^2+4^2}=5\ \Omega$$
> 
> $$\varphi=\arctan(4/3)\approx53.13\ \text{grados}$$
> 
> Para $\underline V=10+j0\ \mathrm V$, $\underline I=10/(3+j4)=1.2-j1.6\ \mathrm A$. Su magnitud es 2 A eficaces y su fase -53.13 grados. No se debe sumar $3+4$ para obtener la oposición total.

## POTENCIA EN CORRIENTE ALTERNA

Sea $\delta=\varphi_V-\varphi_I$ el ángulo de la tensión respecto a la corriente. Al promediar el producto de dos sinusoides se obtiene:

> [!abstract] POTENCIA ACTIVA
> 
> $$P=V_{\mathrm{ef}}I_{\mathrm{ef}}\cos\delta$$
> 
> Se mide en vatios (W). Es la energía neta transferida por unidad de tiempo.

La **potencia aparente** es $S=V_{\mathrm{ef}}I_{\mathrm{ef}}$ en voltamperios (VA). La **potencia reactiva** es $Q=V_{\mathrm{ef}}I_{\mathrm{ef}}\sin\delta$ en voltamperios reactivos (var). Para señales sinusoidales:

$$S^2=P^2+Q^2$$

La potencia compleja se escribe $\underline S=\underline V\underline I^*=P+jQ$, donde el asterisco indica conjugado complejo. Con esta convención, $Q>0$ indica una carga inductiva y $Q<0$ una capacitiva.

El **factor de potencia** de una carga sinusoidal pasiva es $P/S=\cos\delta$. Un factor bajo implica que, para entregar una potencia activa determinada con una tensión fija, se requiere una corriente eficaz mayor.

> [!example] EJEMPLO
> Para el circuito de 3 y 4 ohmios anterior, $V_{\mathrm{ef}}=10\ \mathrm V$ e $I_{\mathrm{ef}}=2\ \mathrm A$.
> 
> $$S=20\ \mathrm{VA},\quad P=20\times0.6=12\ \mathrm W,\quad Q=20\times0.8=16\ \mathrm{var}$$
> 
> Se comprueba que $P=I_{\mathrm{ef}}^2 R=4\times3=12\ \mathrm W$. La parte inductiva no consume energía neta en el modelo ideal.

## ERRORES FRECUENTES

- Mezclar valores de pico y eficaces en la misma ecuación de potencia.
- Sumar amplitudes de tensiones que no tienen la misma fase.
- Confundir reactancia con impedancia: la primera es la parte imaginaria con signo, mientras la segunda contiene también la resistencia.
- Usar fasores para mezclar directamente frecuencias distintas. En un circuito lineal pueden analizarse por separado y superponerse las señales temporales.
