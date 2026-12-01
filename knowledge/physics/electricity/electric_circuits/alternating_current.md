---
aliases: ["Corriente alterna y valores eficaces"]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-01 07:18:44
rating:
tags: [Electricity]
---

# CORRIENTE ALTERNA Y VALORES EFICACES

> [!seealso]- MIRA TAMBIÉN
> - [Corriente eléctrica y circuitos de corriente continua](electric_current.md)
> - [Resistencia eléctrica y ley de Ohm](ohms_law.md)
> - [Reactancia y fase en circuitos de corriente alterna](reactance.md)
> - [Fasores, impedancia y potencia en corriente alterna](phasors_and_impedance.md)
> - [Circuitos RLC en serie y en paralelo](rlc_circuits.md)

> [!important] CONCEPTOS IMPORTANTES
> - En corriente alterna el sentido de la corriente cambia periódicamente.
> - El valor de pico no es lo mismo que el valor eficaz ni que el promedio.
> - Para una sinusoide sin componente continua, el valor eficaz es el pico dividido entre $\sqrt2$.
> - En una resistencia ideal la tensión y la corriente están en fase.

## DEFINICIÓN

La **corriente alterna** (*alternating current*, AC) cambia de sentido con el tiempo. Una señal alterna puede tener distintas formas de onda; aquí estudiaremos principalmente señales sinusoidales, porque permiten describir los circuitos lineales en régimen permanente de forma sencilla.

> [!abstract] FÓRMULA
> 
> $$v(t)=V_m\cos(\omega t+\varphi)$$
> 
> - $v(t)$: tensión instantánea (V).
> - $V_m$: amplitud o valor de pico (V), no negativo.
> - $t$: tiempo (s).
> - $\omega$: frecuencia angular (rad/s).
> - $\varphi$: fase inicial (rad).
> 
> $$\omega=2\pi f,\qquad T=\frac1f$$
> 
> $f$ es la frecuencia en hercios (Hz) y $T$ el periodo en segundos.

La diferencia entre el máximo y el mínimo de una sinusoide centrada en cero es $V_{pp}=2V_m$ (valor pico a pico). La fase determina en qué parte de la oscilación comienza la señal en $t=0$.

```mermaid
xychart
    title "Tension sinusoidal normalizada"
    x-axis "Fraccion del periodo" [0, 0.125, 0.25, 0.375, 0.5, 0.625, 0.75, 0.875, 1]
    y-axis "Tension / pico" -1 --> 1
    line [1, 0.707, 0, -0.707, -1, -0.707, 0, 0.707, 1]
```

> [!example] EJEMPLO
> Para $f=50\ \mathrm{Hz}$, el periodo es 0.02 s (20 ms) y $\omega=100\pi\approx314.16\ \mathrm{rad/s}$. Una tensión $v(t)=10\cos(100\pi t)$ pasa por cero a los 5 ms, alcanza -10 V a los 10 ms y vuelve a 10 V a los 20 ms.

## VALOR MEDIO Y VALOR EFICAZ

El promedio de una sinusoide sin componente continua durante un periodo completo es cero. Sin embargo, puede producir calor en una resistencia durante ambos semiciclos, porque la potencia depende del cuadrado de la corriente.

El **valor eficaz** o RMS (*root mean square*) se define de forma que una corriente continua de ese valor genere la misma potencia media en una resistencia que la corriente periódica original.

> [!abstract] FÓRMULA GENERAL
> 
> $$I_{\mathrm{ef}}=\sqrt{\frac1T\int_0^T i^2(t)\,dt}$$
> 
> $$V_{\mathrm{ef}}=\sqrt{\frac1T\int_0^T v^2(t)\,dt}$$

Para una señal sinusoidal, el promedio de $\cos^2$ sobre un periodo es $1/2$. Por tanto:

> [!abstract] FÓRMULA PARA SINUSOIDES
> 
> $$I_{\mathrm{ef}}=\frac{I_m}{\sqrt2},\qquad V_{\mathrm{ef}}=\frac{V_m}{\sqrt2}$$
> 
> Estas relaciones no son universales para otras formas de onda.

> [!example] EJEMPLO
> Una tensión sinusoidal de 12 V eficaces tiene un pico de $12\sqrt2\approx16.97\ \mathrm V$ y un valor pico a pico de unos 33.94 V. Un valor nominal de AC suele indicar el eficaz, no el pico, pero se debe comprobar la especificación del equipo.

## CORRIENTE ALTERNA EN UNA RESISTENCIA

Si $v(t)=V_m\cos(\omega t)$, la ley de Ohm puede aplicarse en cada instante:

$$i(t)=\frac{V_m}{R}\cos(\omega t)=I_m\cos(\omega t)$$

La corriente tiene máximos, mínimos y cruces por cero en los mismos instantes que la tensión. Se dice que están **en fase**. Su valor eficaz es $I_{\mathrm{ef}}=V_{\mathrm{ef}}/R$.

## POTENCIA INSTANTÁNEA Y MEDIA

> [!abstract] FÓRMULA
> 
> $$p(t)=v(t)i(t)=RI_m^2\cos^2(\omega t)$$
> 
> $$P_m=RI_m^2,\qquad P_{\mathrm{media}}=\frac12 RI_m^2=RI_{\mathrm{ef}}^2$$
> 
> $$P_{\mathrm{media}}=V_{\mathrm{ef}}I_{\mathrm{ef}}=\frac{V_{\mathrm{ef}}^2}{R}$$

$P_m$ es el máximo instantáneo de potencia, mientras que $P_{\mathrm{media}}$ es su promedio. En una resistencia, la potencia nunca es negativa con la convención pasiva: siempre absorbe energía incluso cuando tensión y corriente son negativas.

> [!example] EJEMPLO
> Una resistencia de 10 ohmios recibe una tensión de 10 V de pico. Entonces $I_m=1\ \mathrm A$, $I_{\mathrm{ef}}\approx0.707\ \mathrm A$, $P_m=10\ \mathrm W$ y $P_{\mathrm{media}}=5\ \mathrm W$. Una tensión continua de 7.071 V produciría la misma potencia media.

## MEDIDA

Un instrumento de verdadero valor eficaz (*true RMS*) calcula una magnitud equivalente al valor RMS dentro de sus límites de frecuencia, amplitud y forma de onda. Otros instrumentos estiman el eficaz a partir del promedio rectificado suponiendo una sinusoide. No debe suponerse que todo amperímetro o voltímetro mide correctamente cualquier forma de onda.
