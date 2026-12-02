---
aliases: ["Reactancia y fase en circuitos de corriente alterna"]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-01 07:19:35
rating:
tags: [Electricity]
---

# REACTANCIA Y FASE EN CIRCUITOS DE CORRIENTE ALTERNA

> [!seealso]- MIRA TAMBIÉN
> - [Corriente alterna y valores eficaces](alternating_current.md)
> - [Capacitancia y condensadores](capacitance.md)
> - [Inductancia](../electromagnetic_induction/inductance.md)
> - [Fasores, impedancia y potencia en corriente alterna](phasors_and_impedance.md)
> - [Circuitos RLC en serie y en paralelo](rlc_circuits.md)

> [!important] CONCEPTOS IMPORTANTES
> - La reactancia describe la oposición a una corriente sinusoidal debida al almacenamiento de energía.
> - La reactancia inductiva aumenta con la frecuencia.
> - La reactancia capacitiva disminuye con la frecuencia.
> - La bobina ideal retrasa la corriente y el condensador ideal la adelanta 90 grados respecto a la tensión.

## DEFINICIÓN

En régimen sinusoidal permanente, las bobinas y los condensadores relacionan tensión y corriente mediante derivadas temporales. Eso implica tanto una relación entre amplitudes como un **desfase**. La magnitud que cuantifica su oposición a la corriente se denomina **reactancia** y se mide en ohmios.

Usaremos como referencia $v(t)=V_m\cos(\omega t)$, con $\omega=2\pi f>0$. No se consideran los transitorios iniciales ni las pérdidas reales.

## BOBINA IDEAL (INDUCTOR)

La relación con la convención pasiva es $v_L=L\,di/dt$. Integrando la tensión de referencia y tomando la solución sinusoidal sin componente continua:

$$i_L(t)=\frac{V_m}{\omega L}\sin(\omega t)=\frac{V_m}{X_L}\cos(\omega t-\pi/2)$$

> [!abstract] REACTANCIA INDUCTIVA
> 
> $$X_L=\omega L=2\pi fL$$
> 
> $$I_{Lm}=\frac{V_m}{X_L},\qquad I_{L\mathrm{ef}}=\frac{V_{\mathrm{ef}}}{X_L}$$
> 
> - $X_L$: reactancia inductiva ($\Omega$).
> - $L$: inductancia (H).
> - $f$: frecuencia (Hz).

El máximo de corriente llega un cuarto de periodo después que el máximo de tensión. La bobina se opone a las variaciones de corriente; cuanto más rápida sea la variación, mayor será su reactancia. En el límite de baja frecuencia, una bobina ideal se comporta como un conductor en régimen DC permanente.

> [!example] EJEMPLO
> Una bobina de 0.1 H recibe 12 V eficaces a 50 Hz.
> 
> $$X_L=2\pi\times50\times0.1\approx31.42\ \Omega$$
> 
> $$I_{\mathrm{ef}}=12/31.42\approx0.382\ \mathrm A$$
> 
> Si se duplica la frecuencia manteniendo la tensión, se duplica $X_L$ y la corriente se reduce a la mitad.

## CONDENSADOR IDEAL

Para un condensador $q=Cv_C$ e $i_C=C\,dv_C/dt$. Derivando la tensión sinusoidal:

$$i_C(t)=-\omega CV_m\sin(\omega t)=\frac{V_m}{X_C}\cos(\omega t+\pi/2)$$

> [!abstract] REACTANCIA CAPACITIVA
> 
> $$X_C=\frac1{\omega C}=\frac1{2\pi fC}$$
> 
> $$I_{Cm}=\frac{V_m}{X_C},\qquad I_{C\mathrm{ef}}=\frac{V_{\mathrm{ef}}}{X_C}$$
> 
> - $X_C$: magnitud de la reactancia capacitiva ($\Omega$).
> - $C$: capacitancia (F).

La corriente alcanza su máximo un cuarto de periodo antes que la tensión. Cuando la tensión alcanza un extremo, su pendiente es cero y la corriente instantánea también es cero. A frecuencia mayor, la tensión varía más deprisa y la reactancia es menor. En DC permanente el condensador ideal bloquea el paso de corriente.

> [!example] EJEMPLO
> Para $C=100\ \mu\mathrm F$ y $f=50\ \mathrm{Hz}$:
> 
> $$X_C=\frac1{2\pi\times50\times100\times10^{-6}}\approx31.83\ \Omega$$
> 
> Con 12 V eficaces circulan aproximadamente 0.377 A eficaces. Si la frecuencia se duplica, $X_C$ se reduce a la mitad y la corriente se duplica.

## COMPARACIÓN DE FASES

| COMPONENTE  | CORRIENTE CON $v=V_m\cos(\omega t)$ | DESFASE DE CORRIENTE RESPECTO A TENSIÓN |
|:----------- |:----------------------------------- |:---------------------------------------:|
| Resistencia | $I_m\cos(\omega t)$                 |                   $0$                   |
| Bobina      | $I_m\cos(\omega t-\pi/2)$           |              $-90$ grados               |
| Condensador | $I_m\cos(\omega t+\pi/2)$           |              $+90$ grados               |

```mermaid
xychart
    title "Fases normalizadas: V, I_L, I_C"
    x-axis "Fraccion del periodo" [0, 0.25, 0.5, 0.75, 1]
    y-axis "Amplitud normalizada" -1 --> 1
    line [1, 0, -1, 0, 1]
    line [0, 1, 0, -1, 0]
    line [0, -1, 0, 1, 0]
```

Las tres líneas representan, en orden, la tensión, la corriente inductiva y la corriente capacitiva. La primera también representa la fase de una corriente resistiva. La gráfica usa amplitudes normalizadas, no afirma que las tres corrientes tengan igual valor.

## POTENCIA Y ENERGÍA

La bobina almacena $U_L=Li^2/2$ y el condensador $U_C=Cv^2/2$. Cuando aumenta la energía almacenada, la potencia absorbida es positiva; al disminuir, es negativa y se devuelve energía al circuito.

En ambos elementos ideales, la potencia media sobre un periodo es cero. Por ejemplo, para la bobina:

$$p_L(t)=V_m I_m\cos(\omega t)\sin(\omega t)=\frac{V_m I_m}{2}\sin(2\omega t)$$

La integral de una sinusoide sobre periodos completos es cero. No significa que la corriente o la potencia instantánea sean nulas. Las bobinas y condensadores reales también disipan una parte de energía por pérdidas.

> [!note] NOTA
> Se define $X_C$ como magnitud positiva. En el cálculo de impedancias complejas, la parte imaginaria de un condensador es $-X_C$ y la de una bobina es $+X_L$.
