---
aliases: ["Transformadores"]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-01 07:19:55
rating:
tags: [Electricity]
---

# TRANSFORMADORES

> [!seealso]- MIRA TAMBIÉN
> - [Ley de Faraday](../electromagnetic_induction/faradays_law.md)
> - [Inductancia](../electromagnetic_induction/inductance.md)
> - [Corriente alterna y valores eficaces](alternating_current.md)
> - [Fasores, impedancia y potencia en corriente alterna](phasors_and_impedance.md)

> [!important] CONCEPTOS IMPORTANTES
> - Un transformador utiliza la inducción mutua para cambiar tensiones alternas.
> - La relación de tensiones ideal coincide con la relación de espiras.
> - La relación de corrientes ideal es inversa a la de tensiones.
> - Un transformador convencional necesita flujo magnético variable; una tensión continua permanente no produce una tensión secundaria sostenida.

## DEFINICIÓN

Un **transformador** es un dispositivo que transfiere energía eléctrica entre circuitos por inducción electromagnética. Habitualmente consta de dos bobinas acopladas mediante un núcleo magnético. La bobina conectada a la fuente es el **primario** y la que alimenta la carga es el **secundario**.

```text
      primario       nucleo       secundario
        Np        +==========+        Ns
    o---)))       |          |       (((---o
    o---)))       |          |       (((---o
                  +==========+
```

Al circular corriente alterna por el primario, aparece un flujo magnético variable que atraviesa las espiras del secundario. Según Faraday, se induce en ellas una fuerza electromotriz. El núcleo ayuda a guiar el flujo y a que una gran parte sea común a ambos devanados.

## RELACIÓN ENTRE TENSIONES

En un transformador ideal, todas las espiras enlazan el mismo flujo $\Phi(t)$. Por la ley de Faraday:

$$\mathcal E_p=-N_p\frac{d\Phi}{dt},\qquad\mathcal E_s=-N_s\frac{d\Phi}{dt}$$

> [!abstract] FÓRMULA
> 
> $$\frac{V_s}{V_p}=\frac{N_s}{N_p}$$
> 
> - $V_p$, $V_s$: magnitudes de tensión (ambas eficaces o ambas de pico).
> - $N_p$, $N_s$: números de espiras de primario y secundario.
> 
> La polaridad instantánea depende del sentido de arrollamiento y de la convención de terminales.

Si $N_s>N_p$, el transformador es elevador; si $N_s<N_p$, reductor; si son iguales, mantiene la magnitud de tensión y puede proporcionar aislamiento galvánico si los devanados están separados.

> [!example] EJEMPLO
> Un primario de 600 espiras recibe 24 V eficaces. El secundario de 150 espiras tiene:
> 
> $$V_s=24\frac{150}{600}=6\ \mathrm V$$
> 
> La frecuencia de la salida es igual a la de la entrada, no se divide entre cuatro.

## RELACIÓN ENTRE CORRIENTES Y POTENCIA

En un transformador ideal no hay pérdidas ni corriente de magnetización apreciable. La potencia instantánea de entrada coincide con la de salida (con referencias de corriente adecuadas) y la potencia aparente se conserva en régimen sinusoidal:

> [!abstract] FÓRMULA
> 
> $$V_pI_p=V_sI_s,\qquad\frac{I_s}{I_p}=\frac{N_p}{N_s}$$
> 
> Las magnitudes son eficaces y las corrientes corresponden a la operación bajo carga.

Reducir la tensión permite entregar una corriente mayor, pero no crea energía. El secundario solo toma la corriente exigida por su carga. Si se encuentra en circuito abierto, el transformador real aún absorbe una corriente de magnetización y tiene pérdidas.

> [!example] EJEMPLO
> En el transformador anterior se conecta al secundario una resistencia de 3 ohmios. Su corriente es $6/3=2\ \mathrm A$ y su potencia 12 W. El primario ideal absorbe $I_p=12/24=0.5\ \mathrm A$. La potencia entregada es la misma que la absorbida.

## IMPEDANCIA REFLEJADA

Una carga $\underline Z_s$ conectada al secundario se comporta, vista desde el primario de un transformador ideal, como:

$$\underline Z_{\mathrm{entrada}}=\left(\frac{N_p}{N_s}\right)^2\underline Z_s$$

En el ejemplo, la entrada equivale a $4^2\times3=48\ \Omega$ y por ello $24/48=0.5\ \mathrm A$. Esta propiedad permite adaptar impedancias entre etapas de un circuito.

## TRANSFORMADORES REALES

- Los conductores presentan resistencia y pérdidas por efecto Joule.
- El núcleo presenta pérdidas por histéresis y corrientes inducidas (corrientes de Foucault); la laminación del núcleo o determinados materiales ayudan a reducirlas.
- No todo el flujo enlaza los dos devanados: existe flujo de dispersión.
- El núcleo puede saturarse si se exceden las condiciones previstas de tensión y frecuencia.

El rendimiento es $\eta=P_{\mathrm{salida}}/P_{\mathrm{entrada}}$. Por ejemplo, si entran 100 W y se entregan 94 W, el rendimiento es del 94 % y se disipan 6 W.

> [!note] NOTA SOBRE DC
> Un transformador convencional no transforma una tensión continua constante. Puede aparecer una fem secundaria durante la conexión o desconexión, pero no se mantiene cuando deja de variar el flujo. Además, aplicar DC a un devanado diseñado para AC puede saturar el núcleo y producir sobrecalentamiento. Los convertidores electrónicos usan conmutación para producir un flujo variable, no una transformación directa de DC constante.
