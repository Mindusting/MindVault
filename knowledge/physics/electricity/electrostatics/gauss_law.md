---
aliases: [Ley de Gauss]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-02 03:57:42
rating:
tags: [Electricity]
---

# LEY DE GAUSS

> [!seealso]- MIRA TAMBIÉN
> - [Flujo eléctrico](electric_flux.md)
> - [Campo eléctrico de cargas continuas](electric_field_continuous_charges.md)
> - [Conductores y aislantes](conductors_and_insulators.md)
> - [Ecuaciones de Maxwell](../electromagnetic_waves/maxwell_equations.md)

> [!important] CONCEPTOS IMPORTANTES
> - El flujo eléctrico neto por una superficie cerrada depende de la carga neta encerrada.
> - La ley de Gauss siempre es válida, pero para calcular el campo directamente se necesita simetría suficiente.
> - Las cargas exteriores pueden producir campo en la superficie, pero su contribución al flujo neto es cero.
> - El flujo positivo indica carga neta positiva, no necesariamente más partículas positivas.

## DEFINICIÓN

La **ley de Gauss** relaciona el flujo eléctrico a través de cualquier superficie cerrada con la carga eléctrica total encerrada por ella. La superficie es imaginaria y se denomina superficie gaussiana.

> [!abstract] FÓRMULA
> 
> $$\oint_S\vec E\cdot d\vec A=\frac{Q_{\mathrm{int}}}{\varepsilon_0}$$
> 
> - $Q_{\mathrm{int}}$: carga neta encerrada (C).
> - $\varepsilon_0\approx8.854\times10^{-12}\ \mathrm{F/m}$: permitividad eléctrica del vacío.
> - $d\vec A$: elemento de superficie orientado hacia fuera.
> 
> Si hay una densidad volumétrica, $Q_{\mathrm{int}}=\int_{\mathcal V}\rho\,d\mathcal V$ (también se incluyen las cargas puntuales o superficiales que haya dentro).

La constante de Coulomb se relaciona con la permitividad mediante $k=1/(4\pi\varepsilon_0)$.

## APLICACIÓN CON SIMETRÍA

1. Identificar la simetría de la distribución de carga.
2. Elegir una superficie gaussiana en la que el campo sea tangente o normal y su módulo sea constante en las zonas útiles.
3. Calcular el flujo de esas zonas y la carga que queda dentro de la superficie.
4. Igualar los dos términos y despejar $E$.

### SIMETRÍA ESFÉRICA

Una carga puntual $Q$ o una distribución esféricamente simétrica genera un campo radial. Elegimos una esfera imaginaria de radio $r$ concéntrica; su área es $4\pi r^2$.

$$E_r4\pi r^2=\frac{Q_{\mathrm{int}}}{\varepsilon_0}$$

$$E_r=\frac{Q_{\mathrm{int}}}{4\pi\varepsilon_0 r^2}$$

El signo de $E_r$ indica si el campo sale ($+$) o entra ($-$). Fuera de una esfera cargada uniformemente, se comporta como si toda su carga estuviera en el centro.

Si es una esfera maciza aislante de radio $a$ con densidad uniforme y carga total $Q$, para $r<a$ la fracción de carga encerrada es $Q_{\mathrm{int}}=Q(r/a)^3$. Entonces $E_r=kQr/a^3$. Dentro de una corteza esférica uniformemente cargada, el campo es cero.

### SIMETRÍA CILÍNDRICA

Un hilo recto infinito de densidad $\lambda$ produce un campo radial respecto a su eje. Un cilindro imaginario de radio $r$ y longitud $l$ recibe flujo solo por su superficie lateral ($2\pi rl$). Las tapas son paralelas al campo.

$$E_r(2\pi rl)=\frac{\lambda l}{\varepsilon_0}$$

$$E_r=\frac{\lambda}{2\pi\varepsilon_0r}$$

El módulo disminuye con $1/r$, no con $1/r^2$ como el de una carga puntual.

### SIMETRÍA PLANA

Para una lámina infinita no conductora con densidad superficial uniforme $\sigma$, usamos un cilindro corto que atraviesa el plano. Hay flujo por las dos tapas, de área $A$ cada una.

$$2EA=\frac{|\sigma|A}{\varepsilon_0}$$

$$E=\frac{|\sigma|}{2\varepsilon_0}$$

El campo es perpendicular al plano, sale si $\sigma>0$ y entra si $\sigma<0$. En el exterior inmediato de una superficie conductora en equilibrio, el campo normal es $E_n=\sigma/\varepsilon_0$, porque en el lado interior el campo es cero.

## EJEMPLOS

> [!example] EJEMPLO 1 - FLUJO NETO
> Una superficie cerrada encierra $+3\ \mu\mathrm C$ y $-1\ \mu\mathrm C$. Fuera de ella hay una tercera carga.
> 
> $$Q_{\mathrm{int}}=2\times10^{-6}\ \mathrm C$$
> 
> $$\Phi_E=\frac{2\times10^{-6}}{8.854\times10^{-12}}\approx2.26\times10^5\ \mathrm{N\cdot m^2/C}$$
> 
> El flujo neto es saliente. La carga exterior no cambia este resultado.

> [!example] EJEMPLO 2 - CAMPO DE UNA CARGA PUNTUAL
> $Q=2\ \mu\mathrm C$ en el centro de una esfera gaussiana de radio $0.5\ \mathrm m$.
> 
> $$E_r=k\frac{Q}{r^2}=8.99\times10^9\frac{2\times10^{-6}}{0.5^2}=71920\ \mathrm{N/C}$$
> 
> Se obtiene el mismo campo que con la ley de Coulomb.

> [!warning] IMPORTANTE
> Conocer $Q_{\mathrm{int}}$ permite conocer el flujo neto, pero no el campo en cada punto de una superficie arbitraria. Si hay varias cargas sin simetría, es mejor usar superposición para calcular el campo local.
