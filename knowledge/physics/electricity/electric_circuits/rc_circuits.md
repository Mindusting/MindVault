---
aliases: ["Circuitos RC"]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-01 07:19:29
rating:
tags: [Electricity]
---

# CIRCUITOS RC

> [!seealso]- MIRA TAMBIÉN
> - [Capacitancia y condensadores](capacitance.md)
> - [Resistencia eléctrica y ley de Ohm](ohms_law.md)
> - [Leyes de Kirchhoff](kirchhoff_laws.md)
> - [Circuitos RL](../electromagnetic_induction/rl_circuits.md)
> - [Memoria dinámica de acceso aleatorio (DRAM)](../../memory/dram.md)

> [!important] CONCEPTOS IMPORTANTES
> - Un circuito RC contiene resistencia y capacitancia.
> - La constante de tiempo es $\tau=RC$.
> - La tensión del condensador evoluciona exponencialmente hacia su valor final.
> - Durante la descarga, la corriente cambia de sentido respecto a la carga.

## DEFINICIÓN

Un **circuito RC** combina resistencias y condensadores. Estudiaremos primero el caso de una resistencia $R$ y un condensador $C$ en serie conectados a una fuente de tensión continua mediante un interruptor. La resistencia limita la velocidad con la que el condensador puede cargarse y descargarse.

## CARGA DEL CONDENSADOR

```text
     interruptor     R
 +------o/ o-------[   ]-----+
 |                           |
(+) Vs                      ---
(-)                         --- C
 |                           |
 +---------------------------+
```

Supongamos que inicialmente $v_C(0)=0$ y en $t=0$ se cierra el interruptor. Por la ley de mallas:

$$V_s=Ri+C^{-1}q=Ri+v_C$$

Usando $i=C\,dv_C/dt$:

$$RC\frac{dv_C}{dt}+v_C=V_s$$

La solución de esta ecuación diferencial es una exponencial. Al inicio toda la tensión cae sobre la resistencia; al final la corriente tiende a cero y el condensador alcanza la tensión de la fuente.

> [!abstract] FÓRMULAS DE CARGA
> 
> $$\tau=RC$$
> 
> $$v_C(t)=V_s(1-e^{-t/\tau})$$
> 
> $$q(t)=CV_s(1-e^{-t/\tau})$$
> 
> $$i(t)=\frac{V_s}{R}e^{-t/\tau}$$
> 
> - $\tau$: constante de tiempo (s).
> - $t$: tiempo desde la conexión (s).
> - $e$: base del logaritmo natural, aproximadamente 2.71828.
> - $R$: resistencia ($\Omega$), mayor que cero.
> - $C$: capacitancia (F), mayor que cero.

### INTERPRETACIÓN DE LA CONSTANTE DE TIEMPO

| TIEMPO  | TENSIÓN DE CARGA RESPECTO AL FINAL | CORRIENTE RESPECTO A LA INICIAL |
|:------- | ----------------------------------:| -------------------------------:|
| $0$     |                                0 % |                           100 % |
| $\tau$  |                             63.2 % |                          36.8 % |
| $2\tau$ |                             86.5 % |                          13.5 % |
| $3\tau$ |                             95.0 % |                           5.0 % |
| $5\tau$ |                             99.3 % |                           0.7 % |

```mermaid
xychart
    title "Carga y descarga normalizadas"
    x-axis "Tiempo (multiplo de tau)" [0, 1, 2, 3, 4, 5]
    y-axis "Fraccion de tension" 0 --> 1
    line [0, 0.632, 0.865, 0.950, 0.982, 0.993]
    line [1, 0.368, 0.135, 0.050, 0.018, 0.007]
```

La línea creciente es la carga y la decreciente, la descarga. El valor final se alcanza solo asintóticamente en el modelo ideal; tras cinco constantes de tiempo suele considerarse prácticamente alcanzado.

> [!example] EJEMPLO - CARGA
> $V_s=10\ \mathrm V$, $R=10\ \mathrm{k\Omega}$ y $C=100\ \mu\mathrm F$.
> 
> $$\tau=10^4\times100\times10^{-6}=1\ \mathrm s$$
> 
> Al cerrar el interruptor, $i(0)=1\ \mathrm{mA}$. Tras 1 s, $v_C=10(1-e^{-1})\approx6.32\ \mathrm V$, $i\approx0.368\ \mathrm{mA}$ y $q\approx632\ \mu\mathrm C$.

## DESCARGA DEL CONDENSADOR

Si se retira la fuente y se deja el condensador conectado a la resistencia en un lazo cerrado, el condensador suministra la energía. La tensión disminuye y la corriente circula en sentido contrario al de la carga.

> [!abstract] FÓRMULAS DE DESCARGA
> 
> $$v_C(t)=V_0 e^{-t/\tau}$$
> 
> $$q(t)=Q_0 e^{-t/\tau},\qquad Q_0=CV_0$$
> 
> $$i_C(t)=-\frac{V_0}{R}e^{-t/\tau}$$
> 
> $i_C$ conserva la referencia de la corriente de carga (entrando en la armadura positiva). Si se define la corriente de descarga saliendo de ella, su magnitud es positiva.

> [!example] EJEMPLO - DESCARGA
> Si el condensador anterior parte de 10 V y se descarga por la misma resistencia, a los 2 s:
> 
> $$v_C=10e^{-2}\approx1.35\ \mathrm V$$
> 
> $$i_C\approx-0.135\ \mathrm{mA}$$
> 
> La energía inicial era $CV_0^2/2=5\ \mathrm{mJ}$ y acaba convertida en calor.

## TIEMPO NECESARIO PARA ALCANZAR UNA TENSIÓN

Se puede despejar $t$ usando el logaritmo natural, inversa de la exponencial. En la carga desde cero:

$$t=-RC\ln\left(1-\frac{v_C}{V_s}\right)$$

En la descarga desde $V_0$:

$$t=-RC\ln\left(\frac{v_C}{V_0}\right)$$

> [!example] EJEMPLO
> La descarga hasta la mitad de la tensión inicial requiere $t=RC\ln2\approx0.693RC$. No es exactamente una constante de tiempo.

## CASO GENERAL Y COMPARACIÓN CON RL

Para una red resistiva lineal vista desde un único condensador, si puede sustituirse por una fuente equivalente de tensión final $V_f$ y una resistencia equivalente $R_{\mathrm{eq}}$:

$$v_C(t)=V_f+(V_0-V_f)e^{-t/(R_{\mathrm{eq}}C)}$$

En un RC, la tensión del condensador es la variable que no salta con una corriente finita. En un [Circuitos RL](../electromagnetic_induction/rl_circuits.md), lo que no cambia instantáneamente con una tensión finita es la corriente del inductor. Ambos modelos son esenciales para describir transitorios y almacenamiento de energía.

> [!note] APLICACIÓN
> Una celda DRAM utiliza un condensador muy pequeño para representar un estado lógico. La pérdida de carga se parece cualitativamente a una descarga RC, aunque las fugas reales no siempre pueden modelarse mediante una resistencia constante.
