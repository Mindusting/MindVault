---
aliases: ["Efecto túnel cuántico"]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-01 07:16:17
rating:
tags: [Electronics]
---

# EFECTO TÚNEL CUÁNTICO

> [!seealso]- MIRA TAMBIÉN
> - [Fotones y efecto fotoeléctrico](../optics/photoelectric_effect.md)
> - [Semiconductores y uniones PN](semiconductors.md)
> - [Transistores MOSFET](mosfets.md)
> - [Memoria flash](../memory/flash_memory.md)
> - [Memoria magnetorresistiva (MRAM)](../memory/mram.md)
> - [Magnetorresistencia gigante (GMR) y de túnel (TMR)](../memory/giant_magnetoresistance.md)

> [!important] CONCEPTOS IMPORTANTES
> - El efecto túnel permite una transmisión cuántica no nula a través de una barrera de potencial que sería infranqueable clásicamente.
> - La función de onda es una amplitud; $|\psi|^2$ representa densidad de probabilidad en el caso usual.
> - La transmisión disminuye fuertemente al aumentar el grosor o la altura de una barrera.
> - El efecto túnel es esencial en muchas memorias flash y uniones magnéticas de túnel.

## DEFINICIÓN

El **efecto túnel cuántico** consiste en que una partícula tiene una probabilidad distinta de cero de ser transmitida a través de una barrera de energía potencial aunque su energía sea menor que la altura de la barrera. Este resultado no es posible en el modelo clásico de una partícula con energía insuficiente para superar dicha barrera.

En mecánica cuántica, una partícula se describe mediante un estado al que se puede asociar una **función de onda** $\psi(x,t)$. Para una partícula en una dimensión, la densidad de probabilidad de encontrarla en una región espacial es $|\psi(x,t)|^2$. La probabilidad en un intervalo se obtiene integrando:

$$P(a\le x\le b)=\int_a^b |\psi(x,t)|^2\,dx$$

La función de onda no es por sí misma una probabilidad; puede ser compleja. La ecuación de Schrödinger describe cómo evoluciona el estado en el potencial considerado.

## BARRERA DE POTENCIAL RECTANGULAR

Considérese una partícula de masa $m$ y energía $E$ que se aproxima a una región de anchura $a$ y energía potencial $V_0>E$. A ambos lados de la barrera se toma el potencial como cero.

```text
 Energia
    ^
 V0 |          +---------+
    |          | barrera |
  E | - - - - -|- - - - -|- - - - - -
    |          |         |
  0 +----------+---------+------------> x
               0         a
        incidente       transmitida (posible)
```

Clásicamente, la partícula se reflejaría. Cuánticamente, la función de onda penetra en la barrera y decrece en su interior. Si la barrera tiene anchura finita, puede existir una onda transmitida al otro lado. No hace falta que la partícula adquiera energía adicional; en una barrera estática se conserva la energía total.

## COEFICIENTE DE TRANSMISIÓN

El coeficiente $T$ expresa la fracción de flujo de partículas incidente que se transmite en el problema de dispersión. Para una barrera rectangular unidimensional con iguales potenciales a ambos lados y $0<E<V_0$:

> [!abstract] FÓRMULA
> 
> $$\kappa=\frac{\sqrt{2m(V_0-E)}}{\hbar}$$
> 
> $$T=\left[1+\frac{V_0^2\sinh^2(\kappa a)}{4E(V_0-E)}\right]^{-1}$$
> 
> - $m$: masa (kg).
> - $V_0$, $E$: energías (J si se usan unidades SI).
> - $a$: ancho de la barrera (m).
> - $\hbar=h/(2\pi)\approx1.055\times10^{-34}\ \mathrm{J\cdot s}$.
> - $\kappa$: constante de decaimiento ($\mathrm{m^{-1}}$).
> - $T$: coeficiente de transmisión, entre 0 y 1.

La función hiperbólica $\sinh x=(e^x-e^{-x})/2$. Cuando $\kappa a$ es grande, $\sinh(\kappa a)\approx e^{\kappa a}/2$. Por tanto, en ese régimen:

$$T\approx\frac{16E(V_0-E)}{V_0^2}e^{-2\kappa a}$$

Lo esencial es la dependencia exponencial con la anchura. Para una barrera suave no rectangular se utiliza, bajo las condiciones de la aproximación semiclásica WKB, una dependencia dominante del tipo:

$$T\sim\exp\left(-2\int_{x_1}^{x_2}\frac{\sqrt{2m(V(x)-E)}}{\hbar}\,dx\right)$$

$x_1$ y $x_2$ delimitan la región clásicamente prohibida. El símbolo $\sim$ indica aquí la dependencia dominante, no una igualdad exacta universal.

> [!example] EJEMPLO
> Para un electrón de masa $9.109\times10^{-31}\ \mathrm{kg}$, energía $E=1\ \mathrm{eV}$ y barrera de $V_0=2\ \mathrm{eV}$, se tiene $V_0-E=1\ \mathrm{eV}=1.602\times10^{-19}\ \mathrm J$.
> 
> $$\kappa\approx5.12\times10^9\ \mathrm{m^{-1}}$$
> 
> Si $a=1\ \mathrm{nm}$, entonces $\kappa a\approx5.12$ y la fórmula exacta da $T\approx1.4\times10^{-4}$. Si el grosor pasa a 2 nm, $\kappa a\approx10.24$ y $T\approx5.1\times10^{-9}$.
> 
> Estos números ilustran un modelo de barrera ideal. Una estructura real puede tener masas efectivas, campos y perfiles de potencial diferentes.

## APLICACIONES EN INFORMÁTICA

### MEMORIA FLASH

En una celda de puerta flotante o de trampa de carga, el dieléctrico dificulta la salida espontánea de electrones. Un campo eléctrico aplicado durante programación o borrado puede modificar el perfil de la barrera y aumentar la transmisión cuántica. En el régimen Fowler-Nordheim se produce túnel a través de una barrera de forma aproximadamente triangular bajo campo intenso. Al retirar ese campo, la transmisión se reduce mucho y la carga puede permanecer almacenada durante un periodo largo.

### UNIÓN MAGNÉTICA DE TÚNEL

Dos capas ferromagnéticas separadas por un aislante extremadamente delgado pueden permitir corriente por túnel. La transmisión depende del estado magnético relativo de las capas y de las propiedades electrónicas de la unión. Se utiliza para leer estados de MRAM y en sensores magnetorresistivos.

### FUGAS EN TRANSISTORES

Al reducir el grosor de una barrera aislante, aumenta la posibilidad de túnel y aparecen corrientes no deseadas. Este es uno de los motivos por los que los dieléctricos y sus dimensiones son importantes en la fabricación de transistores muy pequeños.

> [!note] ERRORES FRECUENTES
> - No se trata de atravesar necesariamente el núcleo de un átomo: la barrera es una región de energía potencial.
> - No implica violar la conservación de la energía ni hacer desaparecer temporalmente la partícula.
> - El túnel directo y el túnel asistido por campos intensos tienen modelos diferentes. No debe aplicarse la expresión rectangular indiscriminadamente a una estructura real.
