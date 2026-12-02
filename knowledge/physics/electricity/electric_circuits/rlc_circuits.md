---
aliases: ["Circuitos RLC en serie y en paralelo"]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-01 07:19:48
rating:
tags: [Electricity]
---

# CIRCUITOS RLC EN SERIE Y EN PARALELO

> [!seealso]- MIRA TAMBIÉN
> - [Corriente alterna y valores eficaces](alternating_current.md)
> - [Reactancia y fase en circuitos de corriente alterna](reactance.md)
> - [Fasores, impedancia y potencia en corriente alterna](phasors_and_impedance.md)
> - [Leyes de Kirchhoff](kirchhoff_laws.md)
> - [Circuitos RC](rc_circuits.md)
> - [Circuitos RL](../electromagnetic_induction/rl_circuits.md)

> [!important] CONCEPTOS IMPORTANTES
> - Un circuito RLC contiene resistencia, inductancia y capacitancia.
> - En serie, la reactancia total es $X_L-X_C$.
> - En paralelo, las corrientes de bobina y condensador se oponen en fase.
> - La resonancia ocurre cuando las contribuciones reactivas se compensan.

## DEFINICIÓN

Un **circuito RLC** (también denominado LRC o LCR) contiene una resistencia $R$, una bobina $L$ y un condensador $C$. La resistencia disipa energía, mientras que la bobina y el condensador pueden intercambiarla entre sus campos magnético y eléctrico.

En esta nota se estudian componentes ideales alimentados por una fuente sinusoidal de frecuencia $f>0$, después de que hayan desaparecido los transitorios. Se usa $X_L=\omega L$, $X_C=1/(\omega C)$ y $\omega=2\pi f$.

## CIRCUITO RLC EN SERIE

```text
        R          L          C
+-----[   ]------(coil)------| |-----+
|                                    |
+----------- fuente AC --------------+
```

Todos los elementos llevan la misma corriente. La tensión total es la suma fasorial de las tensiones individuales. Tomando la corriente como referencia, $V_R=IR$ está en fase, $V_L=IX_L$ se adelanta 90 grados y $V_C=IX_C$ se retrasa 90 grados.

> [!abstract] FÓRMULAS
> 
> $$\underline Z=R+j(X_L-X_C)$$
> 
> $$Z=|\underline Z|=\sqrt{R^2+(X_L-X_C)^2}$$
> 
> $$I_{\mathrm{ef}}=\frac{V_{\mathrm{ef}}}{Z},\qquad I_m=\frac{V_m}{Z}$$
> 
> $$\tan\delta=\frac{X_L-X_C}{R}$$
> 
> Para $R>0$, $\delta=\arctan((X_L-X_C)/R)$.

Si $v(t)=V_m\cos(\omega t)$, la corriente es $i(t)=I_m\cos(\omega t-\delta)$. El desfase es un ángulo; no es una diferencia de frecuencia. Todas las magnitudes sinusoidales del circuito tienen la frecuencia de la fuente.

- Si $X_L>X_C$, el circuito es inductivo y $\delta>0$.
- Si $X_L<X_C$, es capacitivo y $\delta<0$.
- Si $X_L=X_C$, la impedancia es real y tensión y corriente están en fase.

> [!example] EJEMPLO - SERIE
> $R=20\ \Omega$, $L=0.1\ \mathrm H$, $C=100\ \mu\mathrm F$, $f=100\ \mathrm{Hz}$ y $V_{\mathrm{ef}}=12\ \mathrm V$.
> 
> $$X_L\approx62.83\ \Omega,\qquad X_C\approx15.92\ \Omega$$
> 
> $$Z=\sqrt{20^2+(62.83-15.92)^2}\approx51.00\ \Omega$$
> 
> $$I_{\mathrm{ef}}\approx0.2353\ \mathrm A,\qquad\delta\approx66.91\ \text{grados}$$
> 
> La potencia media es $I_{\mathrm{ef}}^2 R\approx1.11\ \mathrm W$. La tensión eficaz en la bobina es aproximadamente 14.8 V, mayor que los 12 V de la fuente. Es posible porque las tensiones reactivas se oponen en fase y no se suman aritméticamente.

## RESONANCIA EN SERIE

La resonancia se obtiene al igualar las magnitudes reactivas:

$$\omega_0L=\frac1{\omega_0 C}$$

> [!abstract] FRECUENCIA DE RESONANCIA
> 
> $$\omega_0=\frac1{\sqrt{LC}},\qquad f_0=\frac1{2\pi\sqrt{LC}}$$

En serie, $Z=R$ en resonancia y, para una fuente de tensión fija y $R>0$, la corriente alcanza su máximo $V_{\mathrm{ef}}/R$. Las tensiones en la bobina y el condensador tienen la misma magnitud y fases opuestas. Los elementos intercambian energía sin que ello elimine las pérdidas de la resistencia.

> [!example] EJEMPLO
> Con los valores anteriores, $f_0=1/(2\pi\sqrt{0.1\times100\times10^{-6}})\approx50.33\ \mathrm{Hz}$. A esa frecuencia la corriente eficaz es $12/20=0.6\ \mathrm A$ y la potencia media, 7.2 W.

## CIRCUITO RLC EN PARALELO

```text
 +--------+--------+--------+
 |        |        |        |
AC       [R]     (coil)    | | C
 |        |        L        |
  +--------+--------+--------+
```

Las tres ramas tienen la misma tensión. La corriente resistiva está en fase con ella, la inductiva se retrasa 90 grados y la capacitiva se adelanta 90 grados. Tomando la tensión como referencia:

$$I_R=\frac{V_{\mathrm{ef}}}{R},\quad I_L=\frac{V_{\mathrm{ef}}}{X_L},\quad I_C=\frac{V_{\mathrm{ef}}}{X_C}$$

> [!abstract] FÓRMULAS
> 
> $$\underline I=I_R+j(I_C-I_L)$$
> 
> $$I_{\mathrm{total}}=\sqrt{I_R^2+(I_C-I_L)^2}$$
> 
> $$\underline Y=\frac1R+j\left(\frac1{X_C}-\frac1{X_L}\right)$$
> 
> $$\frac1Z=\sqrt{\left(\frac1R\right)^2+\left(\frac1{X_C}-\frac1{X_L}\right)^2}$$

El desfase de la corriente total respecto a la tensión es $\operatorname{atan2}(I_C-I_L,I_R)$. Se recuerda que $Z$ en las expresiones sin subrayado es la magnitud de la impedancia, no su valor complejo.

> [!example] EJEMPLO - PARALELO
> Usando $V_{\mathrm{ef}}=12\ \mathrm V$ y los componentes del ejemplo a 100 Hz:
> 
> $$I_R=0.6\ \mathrm A,\quad I_L\approx0.191\ \mathrm A,\quad I_C\approx0.754\ \mathrm A$$
> 
> $$I_{\mathrm{total}}=\sqrt{0.6^2+(0.754-0.191)^2}\approx0.823\ \mathrm A$$
> 
> $$Z\approx12/0.823=14.58\ \Omega$$
> 
> La corriente total adelanta aproximadamente 43.2 grados a la tensión. No es la suma $0.6+0.191+0.754$.

## RESONANCIA EN PARALELO

Para tres ramas ideales separadas, la resonancia se produce también en $X_L=X_C$. Las corrientes reactivas se compensan y la corriente suministrada por la fuente alcanza su mínimo $V_{\mathrm{ef}}/R$. La impedancia vista por la fuente alcanza su máximo $R$.

| PROPIEDAD                | SERIE                      | PARALELO (RAMAS IDEALES)   |
|:------------------------ |:-------------------------- |:-------------------------- |
| Magnitud común           | Corriente                  | Tensión                    |
| En resonancia            | Corriente de fuente máxima | Corriente de fuente mínima |
| Impedancia en resonancia | Mínima                     | Máxima                     |
| Potencia media           | $I_{\mathrm{ef}}^2R$       | $V_{\mathrm{ef}}^2/R$      |

## APLICACIONES

Los circuitos resonantes permiten seleccionar frecuencias en receptores, osciladores y filtros. La resistencia influye en la selectividad: para un RLC serie ideal, el factor de calidad es $Q_f=\omega_0 L/R$. Una resistencia pequeña da una resonancia más estrecha, pero pueden aparecer tensiones reactivas elevadas. En circuitos reales, las pérdidas y la topología alteran la respuesta respecto a este modelo.

## OSCILACIONES LIBRES DE UN CIRCUITO LC

Si un condensador inicialmente cargado se conecta a una bobina ideal sin resistencia ni fuente, ambos intercambian energía. Tomando $i=dq/dt$ con la convención pasiva del condensador, la ley de mallas conduce a:

$$L\frac{d^2q}{dt^2}+\frac qC=0$$

La carga oscila sinusoidalmente con frecuencia angular natural $\omega_0=1/\sqrt{LC}$, la misma expresión que aparece en la resonancia del modelo RLC idealizado. Si el condensador comienza con carga $Q_0$ y corriente inicial nula:

$$q(t)=Q_0\cos(\omega_0t),\qquad i(t)=-Q_0\omega_0\sin(\omega_0t)$$

Cuando la carga es máxima, la energía es eléctrica y la corriente nula. Un cuarto de periodo después, la carga es nula y la magnitud de corriente máxima: la energía es magnética. La energía total $q^2/(2C)+Li^2/2$ permanece constante en el modelo ideal. Con resistencia serie positiva, parte de esa energía se disipa y las oscilaciones se amortiguan (si la resistencia es suficientemente pequeña para que existan oscilaciones).

## CASOS PARTICULARES RL Y RC EN ALTERNA

En una asociación RL serie basta omitir $X_C$; en una RC serie, omitir $X_L$. No se debe sustituir $C=0$ en $X_C=1/(\omega C)$, pues eso representaría un condensador de capacitancia nula, no un elemento ausente.

| CIRCUITO | MAGNITUD DE IMPEDANCIA | DESFASE $\delta$ DE TENSIÓN RESPECTO A CORRIENTE |
|:-------- |:---------------------- |:------------------------------------------------ |
| RL serie | $\sqrt{R^2+X_L^2}$     | $\arctan(X_L/R)$                                 |
| RC serie | $\sqrt{R^2+X_C^2}$     | $-\arctan(X_C/R)$                                |

Para $R>0$, la corriente de un RL serie se retrasa entre 0 y 90 grados, y la de un RC serie se adelanta entre 0 y 90 grados. Si se duplica la amplitud de la fuente a frecuencia fija, la corriente se duplica en cualquier circuito RLC lineal; la impedancia no cambia. Si se duplica la frecuencia, $X_L$ se duplica y $X_C$ se reduce a la mitad, pero la corriente total no tiene por qué seguir ninguno de esos dos factores, pues depende de la impedancia completa.
