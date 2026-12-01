---
aliases: ["Luz láser y emisión estimulada"]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-01 07:03:23
rating:
tags: [Optics]
---

# LUZ LÁSER Y EMISIÓN ESTIMULADA

> [!seealso]- MIRA TAMBIÉN
> - [Fotones y efecto fotoeléctrico](photoelectric_effect.md)
> - [Propiedades de las ondas electromagnéticas](../electricity/electromagnetic_waves/wave_properties.md)
> - [Polarización y birrefringencia](birefringence.md)
> - [Fibra óptica](optical_fiber.md)
> - [Grabación magneto-óptica](../memory/magneto_optical_recording.md)

> [!important] CONCEPTOS IMPORTANTES
> - Los sistemas cuánticos presentan niveles de energía discretos.
> - La emisión estimulada amplifica la luz en un modo óptico.
> - Un láser requiere un medio activo, un mecanismo de bombeo y, habitualmente, un resonador.
> - Coherencia y monocromaticidad están relacionadas, pero no son lo mismo.

## DEFINICIÓN

Un **láser** (*Light Amplification by Stimulated Emission of Radiation*) es un dispositivo que produce radiación mediante amplificación por emisión estimulada. Se distingue de una fuente de luz ordinaria por su gran coherencia, espectro relativamente estrecho y, en muchos diseños, baja divergencia del haz.

## NIVELES DE ENERGÍA

Un átomo, molécula o sistema semiconductor puede presentar diferentes estados energéticos. En un modelo de dos niveles, sean $E_1$ la energía del nivel inferior y $E_2$ la del superior. La energía de un fotón asociado a la transición es:

> [!abstract] FÓRMULA
> 
> $$\Delta E=E_2-E_1=hf=\frac{hc}{\lambda_0}$$

### ABSORCIÓN

Un fotón de energía adecuada puede ser absorbido y llevar el sistema desde $E_1$ hasta $E_2$.

### EMISIÓN ESPONTÁNEA

Un sistema excitado puede decaer al estado inferior emitiendo un fotón sin que otro fotón provoque la transición. En general, el instante de emisión, la dirección y la fase no están coordinados con las emisiones de otros átomos.

### EMISIÓN ESTIMULADA

Un campo electromagnético de frecuencia adecuada puede provocar la transición descendente y aumentar el número de fotones del modo que la estimula. La radiación añadida conserva las propiedades de ese modo, como frecuencia, fase, polarización y dirección de propagación.

```text
Absorcion             Espontanea           Estimulada
 E2 ---o              E2 ---o              E2 ---o
       ^                    |                    |
       | hf                 v  -> hf        hf ->v -> hf + hf
 E1 ---               E1 ---               E1 ---
```

> [!example] EJEMPLO
> Una transición de energía 1.96 eV puede emitir fotones de longitud de onda aproximada $1240/1.96\approx633\ \mathrm{nm}$, correspondiente a luz roja.

## INVERSIÓN DE POBLACIÓN Y BOMBEO

La absorción compite con la emisión estimulada. Para conseguir ganancia en el modelo usual es necesario mantener una **inversión de población**, es decir, una población suficientemente grande de sistemas en los estados superiores de la transición láser respecto a los inferiores. En un sistema ideal de dos niveles con igual degeneración esto significa $N_2>N_1$; los láseres reales emplean sistemas de niveles más complejos.

El **bombeo** suministra energía al medio activo. Puede ser óptico (mediante otra fuente luminosa) o eléctrico (como en muchos láseres de semiconductor). La energía de la luz emitida procede del bombeo, no se crea durante la amplificación.

## RESONADOR ÓPTICO

Un resonador típico tiene dos espejos a ambos lados del medio activo. Uno refleja casi toda la luz y el otro deja salir una fracción. La luz recorre varias veces el medio, aumentando la probabilidad de emisión estimulada y favoreciendo determinados modos resonantes.

```text
 espejo       medio activo        espejo parcial
   |<------------->|                    |
   |     [ ganancia optica ]            | ---> salida
   |<---------------------------------->| 
                ^ bombeo
```

La emisión láser se mantiene cuando la ganancia de una vuelta completa compensa las pérdidas de absorción, dispersión y salida. En una cavidad lineal ideal de longitud óptica $nL$, una aproximación para los modos longitudinales es $2nL=m\lambda_0$, con $m$ entero. La separación aproximada entre sus frecuencias es $\Delta f=c/(2nL)$ si la dispersión es despreciable.

## PROPIEDADES DE LA LUZ LÁSER

| PROPIEDAD | SIGNIFICADO |
|:--|:--|
| Monocromaticidad | Espectro concentrado en una banda estrecha de frecuencias. |
| Coherencia temporal | La fase mantiene correlación durante cierto intervalo. |
| Coherencia espacial | La fase mantiene correlación entre distintas posiciones del frente de onda. |
| Direccionalidad | La potencia se concentra en un haz con divergencia relativamente pequeña. |

Ningún haz real es perfectamente monocromático ni tiene divergencia exactamente cero. Un láser puede emitir en varios modos, y la coherencia depende de su diseño. El término **máser** se emplea para la amplificación por emisión estimulada de microondas; **ráser** es una denominación menos habitual para dispositivos análogos en radiofrecuencia.

## APLICACIONES INFORMÁTICAS

- Lectura y escritura de soportes ópticos: un haz enfocado interroga regiones pequeñas del disco.
- Fibra óptica: un láser semiconductor puede modularse para transportar información.
- Impresoras láser: el haz modifica el estado eléctrico de un tambor fotosensible.
- Grabación magneto-óptica: el calentamiento local facilita la escritura magnética.

> [!note] NOTA
> Un láser no tiene que ser visible para ser peligroso. La radiación infrarroja puede dañar la vista sin provocar una respuesta visual. Esta nota describe el principio físico, no la construcción ni el ajuste de equipos láser.
