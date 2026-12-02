---
aliases: [Espectro electromagnético]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-01 06:24:19
rating:
tags: [Electricity]
---

# ESPECTRO ELECTROMAGNÉTICO

> [!seealso]- MIRA TAMBIÉN
> - [Propiedades de las ondas electromagnéticas](wave_properties.md)
> - [Energía electromagnética y vector de Poynting](electromagnetic_energy.md)

> [!important] CONCEPTOS IMPORTANTES
> - El espectro electromagnético ordena la radiación por frecuencia o longitud de onda.
> - En el vacío, a mayor frecuencia corresponde menor longitud de onda.
> - La luz visible es una pequeña parte del espectro electromagnético.
> - La energía de un fotón es proporcional a su frecuencia.

## DEFINICIÓN

El **espectro electromagnético** es el conjunto de todas las frecuencias de radiación electromagnética. Las ondas de radio, la luz visible y los rayos X no son fenómenos electromagnéticos distintos en su naturaleza básica: se distinguen principalmente por sus frecuencias, longitudes de onda y formas de interacción con la materia.

> [!abstract] FÓRMULA
> 
> $$f=\frac{c}{\lambda},\qquad \lambda=\frac{c}{f}$$
> 
> Se utiliza $c$ para el vacío; en otro medio se emplea su velocidad de propagación.

## REGIONES DEL ESPECTRO

Los límites son aproximados y pueden variar según la convención o la aplicación. Algunas regiones se solapan (las microondas forman parte de las ondas de radio; los rayos X y gamma también se pueden distinguir por su origen).

| REGIÓN                 | LONGITUD DE ONDA APROXIMADA EN EL VACÍO | APLICACIONES                          |
|:---------------------- |:--------------------------------------- |:------------------------------------- |
| Radio (sin microondas) | Mayor que 1 m                           | Radiodifusión y comunicaciones        |
| Microondas             | 1 m a 1 mm                              | Wi-Fi, radar                          |
| Infrarrojo             | 1 mm a 700 nm                           | Mandos a distancia, sensores térmicos |
| Visible                | 700 a 380 nm                            | Visión, pantallas y cámaras           |
| Ultravioleta           | 380 a 10 nm                             | Fotolitografía, fluorescencia         |
| Rayos X                | 10 a 0.01 nm                            | Imagen radiográfica                   |
| Rayos gamma            | Menor que 0.01 nm                       | Procesos nucleares, astronomía        |

```text
 Menor frecuencia                         Mayor frecuencia
 Radio -> Microondas -> IR -> Visible -> UV -> X -> Gamma
 Mayor longitud de onda              Menor longitud de onda
```

## LUZ VISIBLE

De mayor a menor longitud de onda (y de menor a mayor frecuencia), los colores espectrales son aproximadamente:

| COLOR    | LONGITUD DE ONDA |
|:-------- |:---------------- |
| Rojo     | 620 a 700 nm     |
| Naranja  | 590 a 620 nm     |
| Amarillo | 570 a 590 nm     |
| Verde    | 495 a 570 nm     |
| Azul     | 450 a 495 nm     |
| Violeta  | 380 a 450 nm     |

El espectro visible es continuo; no tiene fronteras rígidas entre colores. La percepción de color depende también de la respuesta del sistema visual y de la combinación de distintas longitudes de onda.

## FRECUENCIA Y ENERGÍA DEL FOTÓN

En la descripción cuántica, la radiación electromagnética intercambia energía en cuantos llamados fotones.

$$E_{\mathrm{foton}}=hf=\frac{hc}{\lambda}$$

$h=6.62607015\times10^{-34}\ \mathrm{J\cdot s}$ es la constante de Planck. Un fotón de radiación violeta tiene más energía que uno rojo. Esto no significa que una onda violeta cualquiera transporte necesariamente más potencia que una onda roja: la intensidad depende también de su amplitud o del número de fotones transportados por unidad de tiempo y área.

## EJEMPLOS

> [!example] EJEMPLO 1 - WI-FI
> Una señal de frecuencia $2.4\ \mathrm{GHz}=2.4\times10^9\ \mathrm{Hz}$ tiene en el vacío:
> 
> $$\lambda=\frac{3\times10^8}{2.4\times10^9}=0.125\ \mathrm m$$
> 
> **Resultado:** 12.5 cm, dentro de la región de microondas.

> [!example] EJEMPLO 2 - LUZ VERDE
> Para una luz de longitud de onda de $550\ \mathrm{nm}$:
> 
> $$f=\frac{3\times10^8}{550\times10^{-9}}\approx5.45\times10^{14}\ \mathrm{Hz}$$
> 
> $$E_{\mathrm{foton}}=hf\approx3.61\times10^{-19}\ \mathrm J$$
> 
> Es una frecuencia mucho mayor que la de una señal de radio.
