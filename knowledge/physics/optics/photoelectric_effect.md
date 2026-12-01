---
aliases: ["Fotones y efecto fotoeléctrico"]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-01 07:03:45
rating:
tags: [Optics]
---

# FOTONES Y EFECTO FOTOELÉCTRICO

> [!seealso]- MIRA TAMBIÉN
> - [Óptica](optics.md)
> - [Propiedades de las ondas electromagnéticas](../electricity/electromagnetic_waves/wave_properties.md)
> - [Energía electromagnética](../electricity/electromagnetic_waves/electromagnetic_energy.md)
> - [Luz láser y emisión estimulada](laser.md)
> - [Fotodetectores y sensores CCD y CMOS](image_sensors.md)

> [!important] CONCEPTOS IMPORTANTES
> - La luz intercambia energía con la materia en cuantos denominados fotones.
> - La energía de un fotón es $E=hf$.
> - La emisión fotoeléctrica externa exige superar la función de trabajo del material.
> - A frecuencia fija por encima del umbral, aumentar la intensidad aumenta normalmente el número de fotoelectrones, no su energía cinética máxima.

## DEFINICIÓN

Un **fotón** es un cuanto de radiación electromagnética. Aunque la luz se propaga mostrando propiedades de onda, su absorción y emisión por la materia se producen en intercambios discretos de energía. La energía de cada fotón depende de la frecuencia, no de la intensidad del haz.

> [!abstract] ENERGÍA DEL FOTÓN
> 
> $$E=hf=\frac{hc}{\lambda_0}$$
> 
> - $h=6.62607015\times10^{-34}\ \mathrm{J\cdot s}$: constante de Planck.
> - $f$: frecuencia (Hz), también representada por $\nu$.
> - $c=299792458\ \mathrm{m/s}$: velocidad de la luz en el vacío.
> - $\lambda_0$: longitud de onda en el vacío (m).
> 
> La constante reducida es $\hbar=h/(2\pi)$; por ello $E=hf=\hbar\omega$, no $\hbar f$.

### ELECTRONVOLTIO

Un **electronvoltio** (eV) es la energía que adquiere una partícula de carga de magnitud $e$ al atravesar una diferencia de potencial de 1 V. No es una unidad de tensión.

$$1\ \mathrm{eV}=1.602176634\times10^{-19}\ \mathrm J$$

Para fotones resulta útil $hc\approx1240\ \mathrm{eV\cdot nm}$, de modo que $E[\mathrm{eV}]\approx1240/\lambda_0[\mathrm{nm}]$.

> [!example] EJEMPLO
> Un fotón de luz verde de 500 nm posee energía $1240/500\approx2.48\ \mathrm{eV}$, equivalente a $3.97\times10^{-19}\ \mathrm J$.

## EFECTO FOTOELÉCTRICO EXTERNO

Cuando un fotón incide sobre un material, puede transferir su energía a un electrón. En el **efecto fotoeléctrico externo**, el electrón abandona la superficie si dispone de energía suficiente para vencer la atracción que lo mantiene ligado al material. La energía mínima de extracción se denomina **función de trabajo** ($W$ o $\phi$).

```text
      foton (hf)      electron emitido
           \             / ->
            v           /
  +----------------------------+ superficie
  |          electron          | metal
  +----------------------------+
```

La energía que queda tras la extracción aparece como energía cinética. Los electrones pueden perder parte de la energía antes de salir; por eso la ecuación proporciona la energía cinética máxima.

> [!abstract] ECUACIÓN DE EINSTEIN
> 
> $$K_{\max}=hf-W$$
> 
> $$f_0=\frac Wh,\qquad\lambda_{\max}=\frac{hc}{W}$$
> 
> - $K_{\max}$: energía cinética máxima (J o eV).
> - $W$: función de trabajo (misma unidad de energía).
> - $f_0$: frecuencia umbral (Hz).
> - $\lambda_{\max}$: longitud de onda umbral en el vacío (m).

Si $f<f_0$, no se produce fotoemisión por absorción de un único fotón, por intensa que sea la luz dentro de este modelo. Un resultado negativo para $K_{\max}$ indica que no se cumple la condición de emisión; no significa una energía cinética negativa.

> [!example] EJEMPLO
> Un metal con $W=2.2\ \mathrm{eV}$ recibe luz de 400 nm.
> 
> $$E\approx1240/400=3.10\ \mathrm{eV}$$
> 
> $$K_{\max}=3.10-2.2=0.90\ \mathrm{eV}$$
> 
> La longitud de onda umbral es $1240/2.2\approx564\ \mathrm{nm}$. Con luz de 700 nm no se extraerían electrones mediante este proceso, pues cada fotón solo aporta 1.77 eV.

## INTENSIDAD FRENTE A FRECUENCIA

Si un haz monocromático tiene potencia óptica $P_{\mathrm{opt}}$, el número de fotones incidentes por unidad de tiempo es aproximadamente $P_{\mathrm{opt}}/(hf)$. Aumentar la potencia a frecuencia fija aumenta el flujo de fotones. Si la frecuencia supera el umbral, en condiciones de baja intensidad y sin saturación, aumenta normalmente la corriente de fotoelectrones. La energía cinética máxima no cambia.

Aumentar la frecuencia, en cambio, aumenta la energía individual de los fotones y, una vez superado el umbral, aumenta $K_{\max}$. El efecto fotoeléctrico fue una evidencia de que no basta describir la transferencia de energía como una onda clásica continua.

### POTENCIAL DE FRENADO

Un campo eléctrico que se opone al movimiento de los electrones puede detenerlos. Si $V_f$ es la magnitud del potencial de frenado:

$$eV_f=K_{\max}$$

En el ejemplo de 0.90 eV, se necesita idealmente $V_f=0.90\ \mathrm V$. Esto permite medir experimentalmente la energía cinética máxima.

## EFECTO FOTOELÉCTRICO INTERNO

En un semiconductor, un fotón absorbido puede excitar un electrón desde la banda de valencia hasta la de conducción y generar un par electrón-hueco sin que el electrón salga del material. Este proceso se utiliza en fotodiodos, células solares y sensores de imagen. El umbral básico está relacionado con la energía de la banda prohibida $E_g$, distinta de la función de trabajo de una superficie metálica.

> [!note] NOTA
> No confundir la emisión fotoeléctrica externa con el efecto fotoeléctrico interno: ambos aprovechan la absorción de fotones, pero los portadores generados en los sensores normalmente se recogen dentro del semiconductor.

## VELOCIDAD DEL FOTOELECTRÓN Y FLUJO DE FOTONES

Si se conoce la energía cinética máxima, en el régimen no relativista se puede calcular la velocidad máxima usando $K_{\max}=m_ev_{\max}^2/2$, donde $m_e\approx9.109\times10^{-31}\ \mathrm{kg}$:

$$v_{\max}=\sqrt{\frac{2K_{\max}}{m_e}}$$

La energía debe expresarse en julios. Si el electrón atraviesa después una diferencia de potencial que lo frena, se resta la energía correspondiente $e|\Delta V|$. Si no tiene energía suficiente, no alcanza el otro electrodo.

> [!example] EJEMPLO
> Un fotón de 6 eV extrae un electrón de un metal con función de trabajo de 4 eV. El electrón más energético sale con 2 eV. Si atraviesa un potencial de frenado de 1 V, llega con 1 eV de energía cinética:
> 
> $$v\approx\sqrt{\frac{2\times1.602\times10^{-19}}{9.109\times10^{-31}}}\approx5.93\times10^5\ \mathrm{m/s}$$

Para calcular el flujo de fotones de un haz monocromático de potencia óptica $P_{\mathrm{opt}}$:

$$\dot N=\frac{P_{\mathrm{opt}}}{hf}=\frac{P_{\mathrm{opt}}\lambda_0}{hc}$$

> [!example] EJEMPLO
> Un haz de 3 mW y longitud de onda 632 nm emite aproximadamente $\dot N=0.003\times632\times10^{-9}/(hc)\approx9.54\times10^{15}$ fotones por segundo. El número de fotoelectrones recogidos por segundo puede ser menor, dependiendo del material y la eficiencia de detección.

Una unidad de longitud que puede encontrarse en problemas de óptica es el angstrom: $1\ \text{angstrom}=10^{-10}\ \mathrm m=0.1\ \mathrm{nm}$. Una longitud de 600 nm equivale a 6000 angstroms.
