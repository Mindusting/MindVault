---
aliases: ["Efecto magnetorresistivo (MR)"]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-01 07:07:04
rating:
tags: [Memory]
---

# EFECTO MAGNETORRESISTIVO (MR)

> [!seealso]- MIRA TAMBIÉN
> - [Escritura y lectura magnética](magnetic_recording.md)
> - [Resistencia eléctrica y ley de Ohm](../electricity/electric_circuits/ohms_law.md)
> - [Materiales magnéticos e histéresis](magnetic_materials.md)
> - [Magnetorresistencia gigante (GMR) y de túnel (TMR)](giant_magnetoresistance.md)

> [!important] CONCEPTOS IMPORTANTES
> - La magnetorresistencia es una variación de resistencia eléctrica asociada a un campo o estado magnético.
> - La magnetorresistencia anisótropa depende del ángulo entre corriente y magnetización.
> - Una corriente de polarización permite detectar la variación de resistencia como tensión.
> - El lector MR no requiere una variación temporal de flujo para que exista señal.

## DEFINICIÓN

La **magnetorresistencia** (MR, *magnetoresistance*) es el cambio de resistencia eléctrica de un material o estructura al cambiar un campo magnético o su estado de magnetización. No debe confundirse con la resistencia mecánica a mover un imán ni con la reluctancia de un circuito magnético.

Hay varios mecanismos de magnetorresistencia. En los primeros cabezales magnetorresistivos de disco se utilizó especialmente la **magnetorresistencia anisótropa** (AMR) de películas ferromagnéticas, por ejemplo aleaciones de níquel y hierro (NiFe, como permalloy).

## MAGNETORRESISTENCIA ANISÓTROPA

En el modelo de una película ferromagnética con magnetización uniforme, la resistividad puede depender del ángulo $\theta$ entre la dirección de la corriente y la magnetización:

> [!abstract] FÓRMULA
> 
> $$\rho(\theta)=\rho_\perp+(\rho_\parallel-\rho_\perp)\cos^2\theta$$
> 
> Para una geometría fija se puede escribir:
> 
> $$R(\theta)=R_\perp+(R_\parallel-R_\perp)\cos^2\theta$$
> 
> - $R_\parallel$: resistencia con magnetización paralela a la corriente.
> - $R_\perp$: resistencia con magnetización perpendicular a la corriente.
> - $\theta$: ángulo entre corriente y magnetización.

En materiales como el permalloy suele cumplirse $R_\parallel>R_\perp$. La diferencia se debe a que los mecanismos de dispersión electrónica dependen de la orientación de la magnetización respecto al transporte, en relación con el acoplamiento espín-órbita.

La dependencia con $\cos^2\theta$ implica que las orientaciones a 0 y 180 grados producen el mismo valor. Por ello no basta medir directamente dos orientaciones opuestas sin un diseño de polarización que haga distinguibles los cambios de campo.

> [!example] EJEMPLO
> Si $R_\parallel=102\ \Omega$ y $R_\perp=100\ \Omega$, a $45^\circ$:
> 
> $$R=100+2\cos^2(45^\circ)=101\ \Omega$$
> 
> En este modelo, el cambio máximo es 2 ohmios, equivalente a un 2 % respecto a $R_\perp$.

## CABEZA LECTORA MR

Una cabeza de lectura MR contiene una película sensible, contactos eléctricos y capas de protección o apantallamiento magnético. Los apantallamientos reducen la influencia de campos de regiones cercanas y ayudan a delimitar la región leída. En cabezas combinadas se disponen elementos de lectura y escritura separados que pueden compartir parte de su estructura.

Una corriente de polarización $I_b$ atraviesa continuamente el sensor. Si el campo del soporte modifica la resistencia en $\Delta R$, el cambio de tensión medido con corriente constante es:

> [!abstract] FÓRMULA
> 
> $$\Delta V=I_b\Delta R$$

> [!example] EJEMPLO
> Una corriente de polarización de 2 mA circula por un sensor cuya resistencia varía en 0.5 ohmios.
> 
> $$\Delta V=0.002\times0.5=0.001\ \mathrm V=1\ \mathrm{mV}$$
> 
> Un amplificador y un circuito de detección recuperan esa variación respecto al nivel de referencia.

## POLARIZACIÓN Y LINEALIZACIÓN

La respuesta AMR no es lineal en todo su rango. Para utilizarla como detector de pequeñas variaciones de campo, se puede establecer un punto de funcionamiento en una región de pendiente elevada. Por ejemplo, alrededor de un ángulo de 45 grados la variación de $\cos^2\theta$ frente al ángulo es grande y cambia de signo según el sentido de la rotación.

Una técnica utilizada en cabezales AMR clásicos es **SAL** (*Soft Adjacent Layer*), que utiliza una capa magnéticamente blanda cercana a la película MR, separada por una capa apropiada. La corriente de polarización y el acoplamiento magnético ayudan a establecer la orientación de trabajo y mejorar la linealidad de la respuesta.

## COMPARACIÓN CON LA LECTURA INDUCTIVA

| PROPIEDAD | INDUCTIVA | MAGNETORRESISTIVA |
|:--|:--|:--|
| Magnitud detectada | Variación temporal de flujo | Cambio de resistencia |
| Principio | Ley de Faraday | Transporte eléctrico dependiente del magnetismo |
| Campo estático | Sin fem si el flujo es constante | Puede producir cambio de resistencia |
| Dependencia directa de velocidad | La fem depende de $d\Phi/dt$ | La resistencia puede responder sin movimiento |

La separación de cabezas de lectura y escritura permite optimizar la geometría y sensibilidad del lector sin exigir que también genere un campo de escritura intenso. La mayor sensibilidad permite reducir el tamaño de las regiones magnetizadas, aunque la densidad total depende de muchos otros factores del soporte y del procesamiento.

## EVOLUCIÓN DEL PRINCIPIO

IBM introdujo cabezales de lectura magnetorresistivos en sus discos en 1991, y posteriormente desarrolló cabezas basadas en GMR. Este cambio histórico permitió separar las funciones de escritura inductiva y lectura de alta sensibilidad.

La AMR utiliza la relación entre dirección de corriente y magnetización de una película. La [Magnetorresistencia gigante (GMR) y de túnel (TMR)](giant_magnetoresistance.md) utiliza estructuras de capas y el transporte dependiente del espín. La TMR añade una barrera aislante delgada para aprovechar el túnel cuántico. No son exactamente el mismo efecto, aunque todos conviertan un estado magnético en una señal de resistencia.
