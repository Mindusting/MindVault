---
aliases: ["Fibra óptica"]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-01 07:03:29
rating:
tags: [Optics]
---

# FIBRA ÓPTICA

> [!seealso]- MIRA TAMBIÉN
> - [Reflexión y refracción de la luz](reflection_and_refraction.md)
> - [Propiedades de las ondas electromagnéticas](../electricity/electromagnetic_waves/wave_properties.md)
> - [Luz láser y emisión estimulada](laser.md)
> - [Polarización y birrefringencia](birefringence.md)

> [!important] CONCEPTOS IMPORTANTES
> - La fibra guía luz mediante un núcleo de índice mayor que el revestimiento.
> - La reflexión total interna explica de forma geométrica el confinamiento en una fibra de salto de índice.
> - Monomodo significa un modo espacial guiado fundamental, no un único fotón ni necesariamente un único color.
> - La atenuación y la dispersión limitan alcance y velocidad de transmisión.

## DEFINICIÓN

Una **fibra óptica** es una guía de onda dieléctrica, generalmente de vidrio o plástico, diseñada para transportar luz. Una fibra convencional de salto de índice consta de tres partes:

- **Núcleo** (*core*): región central que guía principalmente el campo electromagnético.
- **Revestimiento óptico** (*cladding*): rodea el núcleo y tiene menor índice de refracción.
- **Recubrimiento protector:** protege mecánicamente la fibra. No debe confundirse con el revestimiento óptico.

```text
  revestimiento (n2)
  +--------------------------------------+
  |  +--------------------------------+  |
-->  |  /\    /\    /\    /\         |  | -->
  |  | /  \  /  \  /  \  /  \        |  |
  |  +--------------------------------+  |
  +--------------------------------------+
                 nucleo (n1 > n2)
```

En el modelo de rayos, la luz que incide sobre la interfaz núcleo-revestimiento con un ángulo superior al crítico se refleja internamente. En el modelo ondulatorio, la fibra admite modos electromagnéticos guiados cuyo campo se concentra en el núcleo y penetra parcialmente en el revestimiento.

## CONFINAMIENTO Y ÁNGULO DE ACEPTACIÓN

Para índices $n_1$ (núcleo) y $n_2$ (revestimiento), con $n_1>n_2$:

$$\theta_c=\arcsin\left(\frac{n_2}{n_1}\right)$$

Este ángulo se mide desde la normal a la superficie lateral. No es el ángulo máximo de entrada de la luz respecto al eje de la fibra. Para obtener ese segundo ángulo se combina Snell en la cara de entrada con la condición de reflexión total lateral.

> [!abstract] APERTURA NUMÉRICA
> 
> $$\mathrm{NA}=\sqrt{n_1^2-n_2^2}=n_0\sin\theta_a$$
> 
> - $n_0$: índice del medio exterior en la cara de entrada.
> - $\theta_a$: semiángulo máximo de aceptación respecto al eje de la fibra.
> 
> Relación geométrica para una fibra recta de salto de índice y rayos meridionales, con $\mathrm{NA}\le n_0$.

> [!example] EJEMPLO
> Para $n_1=1.48$, $n_2=1.46$ y aire ($n_0\approx1$):
> 
> $$\theta_c=\arcsin(1.46/1.48)\approx80.57^\circ$$
> 
> $$\mathrm{NA}=\sqrt{1.48^2-1.46^2}\approx0.2425$$
> 
> $$\theta_a=\arcsin(0.2425)\approx14.03^\circ$$
> 
> El ángulo crítico es grande respecto a la normal lateral; el de aceptación es pequeño respecto al eje. Son ángulos distintos.

## FIBRAS MONOMODO Y MULTIMODO

| CARACTERÍSTICA | MONOMODO | MULTIMODO |
|:--|:--|:--|
| Modos espaciales guiados | Fundamental | Varios |
| Núcleo habitual | Aproximadamente 8-10 micrómetros (telecomunicación) | Frecuentemente 50 o 62.5 micrómetros |
| Dispersión modal | Prácticamente ausente entre modos espaciales | Puede ser importante |
| Uso típico | Enlaces largos y alta capacidad | Enlaces de menor alcance, redes locales |

En una fibra multimodo de salto de índice, modos diferentes pueden tener distintos tiempos de propagación. Una fibra de **índice gradual** modifica el índice a lo largo del radio para reducir las diferencias de tiempo entre modos. Los valores de diámetro son orientativos, no límites universales.

### CONDICIÓN DE MONOMODO

Para una fibra circular ideal de salto de índice y guía débil, el número normalizado $V$ permite estimar los modos permitidos:

$$V=\frac{2\pi a}{\lambda_0}\mathrm{NA}$$

$a$ es el radio del núcleo y $\lambda_0$ la longitud de onda en el vacío. Solo se guía el modo espacial fundamental cuando $V<2.405$ en esa aproximación (puede tener dos polarizaciones). A menor longitud de onda o mayor radio, $V$ aumenta y pueden aparecer modos adicionales.

## ATENUACIÓN

La potencia óptica disminuye por absorción, dispersión del material, curvaturas, empalmes y conectores. Una medida habitual es el decibelio (dB). Para una pérdida positiva $A$:

> [!abstract] FÓRMULA
> 
> $$A=10\log_{10}\left(\frac{P_{\mathrm{entrada}}}{P_{\mathrm{salida}}}\right)$$
> 
> Si la atenuación por longitud es $\alpha$ en dB/km y la longitud $l$ en km:
> 
> $$A=\alpha l,\qquad P_{\mathrm{salida}}=P_{\mathrm{entrada}}10^{-A/10}$$

> [!example] EJEMPLO
> Un enlace idealizado de 20 km con $\alpha=0.2\ \mathrm{dB/km}$ presenta 4 dB de pérdida en la fibra. Con 1 mW a la entrada, la potencia de salida es $1\times10^{-0.4}\approx0.398\ \mathrm{mW}$, sin incluir conectores. Si se añaden 2 dB de pérdidas adicionales, queda aproximadamente 0.251 mW.

## DISPERSIÓN Y TRANSMISIÓN DIGITAL

La dispersión ensancha temporalmente los pulsos. Si los pulsos llegan a solaparse en exceso, el receptor tiene dificultades para distinguir símbolos consecutivos. La dispersión puede ser modal o cromática, entre otras. En una fibra monomodo sigue existiendo dispersión cromática.

```mermaid
flowchart LR
    A[Datos] --> B[Modulador y laser]
    B --> C[Fibra optica]
    C --> D[Fotodetector]
    D --> E[Receptor y datos]
```

La información se codifica modificando alguna propiedad de la luz, por ejemplo su intensidad o fase. El receptor recupera la señal eléctrica. La multiplexación por longitud de onda permite utilizar varios canales espectrales en una misma fibra. El alcance real depende de la tecnología, longitud de onda, pérdidas y sensibilidad del receptor, no únicamente del número de modos.
