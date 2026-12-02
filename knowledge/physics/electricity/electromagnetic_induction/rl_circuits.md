---
aliases: [Circuitos RL (LR)]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-01 06:24:09
rating:
tags: [Electricity]
---

# CIRCUITOS RL (LR)

> [!seealso]- MIRA TAMBIÉN
> - [Inductancia y energía magnética](inductance.md)
> - [Ley de Faraday](faradays_law.md)
> - [Herramientas matemáticas para el electromagnetismo](../mathematical_tools.md)

> [!important] CONCEPTOS IMPORTANTES
> - Un circuito RL contiene una resistencia y un inductor.
> - La corriente de un inductor ideal no cambia de forma instantánea si su tensión permanece finita.
> - La constante de tiempo de un circuito RL serie es $\tau=L/R$.
> - En régimen permanente de corriente continua el inductor ideal tiene caída de tensión cero.

## DEFINICIÓN

Un **circuito RL** (también denominado LR) está formado por una resistencia $R$ y una inductancia $L$. Estudiamos el caso serie con una fuente ideal de tensión continua $V_s$ y un interruptor. La resistencia representa también cualquier resistencia interna relevante del circuito.

```text
   interruptor   R        L
 +----o/ o----[ R ]----))))))--+
 |                             |
 +                             |
[Vs]                           |
 -                             |
 +-----------------------------+
```

La resistencia disipa energía y la bobina almacena energía magnética. En una resistencia óhmica, $v_R=RI$, con $R$ en ohmios ($\Omega$). En una bobina ideal, $v_L=L\,dI/dt$.

## CONEXIÓN A UNA FUENTE CONTINUA

Al cerrar el interruptor, la suma de las caídas de tensión es igual a la tensión de la fuente (ley de tensiones de Kirchhoff):

$$V_s=RI+L\frac{dI}{dt}$$

Al principio, si la corriente era cero, la tensión recae completamente en el inductor. A medida que aumenta la corriente, aumenta la caída en la resistencia y disminuye la del inductor.

> [!abstract] FÓRMULA
> 
> $$I(t)=\frac{V_s}{R}\left(1-e^{-t/\tau}\right)$$
> 
> $$\tau=\frac LR$$
> 
> - $I(t)$: corriente en el instante $t$ (A).
> - $V_s$: tensión de la fuente (V).
> - $R$: resistencia total ($\Omega$), mayor que cero.
> - $L$: inductancia (H).
> - $\tau$: constante de tiempo (s).
> - $e$: base del logaritmo natural, aproximadamente 2.71828.
> 
> La expresión supone $I(0)=0$ y parámetros constantes.

### EVOLUCIÓN DE LA CORRIENTE

| TIEMPO  | FRACCIÓN DE LA CORRIENTE FINAL |
|:------- | ------------------------------:|
| $0$     |                            0 % |
| $\tau$  |                         63.2 % |
| $2\tau$ |                         86.5 % |
| $3\tau$ |                         95.0 % |
| $5\tau$ |                         99.3 % |

```mermaid
xychart
    title "Aumento de corriente en un circuito RL"
    x-axis "Tiempo (multiplo de tau)" [0, 1, 2, 3, 4, 5]
    y-axis "Fraccion de corriente final" 0 --> 1
    line [0, 0.632, 0.865, 0.950, 0.982, 0.993]
```

Tras mucho tiempo, $dI/dt=0$, por lo que $v_L=0$ e $I=V_s/R$. Una bobina real también puede presentar resistencia eléctrica.

## DESCARGA DEL INDUCTOR

Si se desconecta la fuente dejando un camino cerrado que contenga la resistencia y el inductor, la energía magnética se disipa como calor. La corriente disminuye sin invertir instantáneamente su sentido:

$$0=RI+L\frac{dI}{dt}$$

> [!abstract] FÓRMULA
> 
> $$I(t)=I_0e^{-t/\tau}$$
> 
> $I_0$ es la corriente inicial. Después de una constante de tiempo queda el 36.8 % de ella. La tensión del inductor cambia de signo respecto al periodo de conexión.

Si se abre bruscamente el único camino de la corriente, la bobina puede producir una tensión muy elevada. En circuitos electrónicos con bobinas y corriente continua suele emplearse un diodo de rueda libre para proporcionar un camino de descarga adecuado al desconectar la alimentación.

## EJEMPLOS

> [!example] EJEMPLO 1 - CONEXIÓN
> $V_s=12\ \mathrm V$, $R=6\ \Omega$ y $L=0.3\ \mathrm H$.
> 
> $$I_{\mathrm{final}}=12/6=2\ \mathrm A$$
> 
> $$\tau=0.3/6=0.05\ \mathrm s$$
> 
> Para $t=0.05\ \mathrm s$:
> 
> $$I=2(1-e^{-1})\approx1.264\ \mathrm A$$
> 
> El voltaje resistivo es $6\times1.264\approx7.58\ \mathrm V$ y el inductivo $12-7.58\approx4.42\ \mathrm V$.

> [!example] EJEMPLO 2 - DESCARGA
> Se desconecta la fuente una vez establecida la corriente de 2 A, conservando el circuito RL cerrado. A los $0.1\ \mathrm s$ (dos constantes de tiempo):
> 
> $$I=2e^{-2}\approx0.271\ \mathrm A$$
> 
> La energía magnética inicial era $U_B=LI_0^2/2=0.6\ \mathrm J$; a largo plazo se disipa en la resistencia.
