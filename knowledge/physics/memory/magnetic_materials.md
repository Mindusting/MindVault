---
aliases: ["Materiales magnéticos e histéresis"]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-01 07:05:21
rating:
tags: [Memory]
---

# MATERIALES MAGNÉTICOS E HISTÉRESIS

> [!seealso]- MIRA TAMBIÉN
> - [Magnetismo](../electricity/magnetism/magnetism.md)
> - [Campo magnético](../electricity/magnetism/magnetic_field.md)
> - [Fundamentos físicos de las memorias](memory.md)
> - [Escritura y lectura magnética](magnetic_recording.md)
> - [Memoria de núcleos de ferrita](magnetic_core_memory.md)
> - [Grabación magneto-óptica](magneto_optical_recording.md)

> [!important] CONCEPTOS IMPORTANTES
> - En un material ferromagnético pueden existir dominios con magnetización colectiva.
> - La histéresis indica dependencia del estado magnético respecto a la historia del campo aplicado.
> - La remanencia permite conservar información después de retirar el campo.
> - La coercitividad cuantifica el campo inverso necesario para anular la magnetización en un proceso de inversión definido.

## DEFINICIÓN

Los **materiales magnéticos** responden a un campo magnético aplicado. Esa respuesta se debe a momentos magnéticos microscópicos, originados por propiedades cuánticas de los electrones, y a sus interacciones. Algunos materiales pueden mantener una magnetización apreciable incluso después de retirar el campo externo. Esta propiedad permite representar información persistente.

## CAMPO MAGNÉTICO Y MAGNETIZACIÓN

Conviene distinguir tres magnitudes:

- $\vec B$: inducción o densidad de flujo magnético, en teslas (T).
- $\vec H$: intensidad de campo magnético, en A/m.
- $\vec M$: magnetización, momento magnético por unidad de volumen, en A/m.

En SI se relacionan por:

> [!abstract] FÓRMULA
> 
> $$\vec B=\mu_0(\vec H+\vec M)$$

Para un medio lineal e isótropo, puede escribirse $\vec M=\chi_m\vec H$ y $\vec B=\mu_0(1+\chi_m)\vec H=\mu\vec H$. En un ferromagneto con histéresis, una única permeabilidad constante no suele describir adecuadamente todos sus estados.

## TIPOS DE RESPUESTA MAGNÉTICA

| MATERIAL | RESPUESTA CUALITATIVA |
|:--|:--|
| Diamagnético | Magnetización inducida débil en sentido opuesto al campo. |
| Paramagnético | Magnetización inducida débil en el sentido del campo. |
| Ferromagnético | Interacciones favorecen magnetización colectiva; puede presentar remanencia. |
| Ferrimagnético | Momentos de subredes opuestos con magnitudes distintas, produciendo magnetización neta. |

Las **ferritas** son materiales cerámicos basados en óxidos de hierro y otros elementos; muchas son ferrimagnéticas. Su resistividad eléctrica y propiedades de histéresis permiten aplicaciones en núcleos de bobinas y memorias, según el tipo de ferrita.

## DOMINIOS MAGNÉTICOS

Un **dominio magnético** es una región donde los momentos magnéticos presentan una orientación colectiva. Un material puede contener muchos dominios orientados en direcciones distintas, de forma que su magnetización macroscópica neta sea pequeña.

Al aplicar un campo, las paredes entre dominios pueden moverse y las magnetizaciones pueden rotar. Se favorecen configuraciones alineadas con el campo hasta llegar a la **saturación magnética**, situación en que aumentar el campo modifica relativamente poco la magnetización.

```text
 Desmagnetizado (ejemplo)       Magnetizado (ejemplo)
 +-------+-------+-------+      +-------+-------+-------+
 |  ->   |  <-   |  ->   |      |  ->   |  ->   |  ->   |
 +-------+-------+-------+      +-------+-------+-------+
 |  <-   |  ->   |  <-   |      |  ->   |  ->   |  ->   |
 +-------+-------+-------+      +-------+-------+-------+
```

Es un modelo conceptual: un bit de disco puede estar compuesto por muchos granos magnéticos, no necesariamente por un único dominio macroscópico. La orientación fácil de magnetización depende del material y su geometría (anisotropía magnética).

## HISTÉRESIS MAGNÉTICA

La **histéresis** significa que la magnetización no depende únicamente del campo actual, sino también de los campos aplicados anteriormente. Si se lleva un material desde saturación positiva hasta saturación negativa y se vuelve a la positiva, se obtiene un ciclo de histéresis.

- **Saturación:** magnetización cercana al máximo del material.
- **Remanencia ($M_r$):** magnetización que queda cuando se retira el campo después de magnetizar el material.
- **Coercitividad ($H_c$):** magnitud del campo inverso que lleva la magnetización a cero en una rama del ciclo $M(H)$.

```text
                           ^ M
                           |
                           |     ******************
                           | ****         ****
                           o*+Mr        **
                          *|           *
                        ** |          *
                           |         *
                       *   |        *
                      *    |       *
                     *     |       +Hc
  ------------------o------+------o-----------------> H
                 -Hc       |     *
                   *       |    *
                  *        |   *
                 *         |
                *          | **
               *           |*
             **       -Mr *o
         ****         **** |
   *******************     |
                           |

```

Esquema cualitativo, no a escala. Las dos ramas se han representado con asteriscos: la superior se recorre al disminuir el campo desde saturación positiva; la inferior, al aumentarlo desde saturación negativa. Los dos cruces en $H=0$ representan remanencias de distinto signo y los cruces en $M=0$ representan campos coercitivos. En un ciclo $B(H)$ también se habla de remanencia $B_r$ y coercitividad de $B$; no siempre coinciden los cruces de $B$ y $M$.

### MATERIALES BLANDOS Y DUROS

- **Magnéticamente blandos:** tienen coercitividad relativamente baja y se magnetizan e invierten con facilidad. Se usan en núcleos de transformadores y cabezas de escritura.
- **Magnéticamente duros:** conservan mejor su magnetización ante campos externos moderados y presentan coercitividad mayor. Son adecuados para imanes permanentes y ciertos medios de almacenamiento.

Los núcleos de memoria requieren además una histéresis suficientemente rectangular para seleccionar un núcleo con pulsos coincidentes sin alterar los vecinos.

> [!example] EJEMPLO CONCEPTUAL
> Se asigna `1` al estado de remanencia positiva y `0` a la negativa. Un pulso de campo suficientemente intenso puede llevar la celda a uno de esos estados. Tras retirar el campo, un sensor distingue la remanencia. Un material sin remanencia apreciable no conservaría el dato por este mecanismo.

## TEMPERATURA DE CURIE Y ESTABILIDAD

La **temperatura de Curie** ($T_C$) es aquella por encima de la cual desaparece el orden ferromagnético espontáneo en un material ferromagnético. La magnetización se vuelve más fácil de modificar al acercarse a esta temperatura. En materiales ferrimagnéticos existe también una temperatura de transición correspondiente.

La agitación térmica puede provocar inversiones espontáneas en regiones magnéticas muy pequeñas. Una estimación del obstáculo energético para invertir una partícula magnética uniaxial de un solo dominio es $E_b\approx KV$, donde $K$ es la densidad de energía de anisotropía y $V$ el volumen. La relación $KV/(k_B T)$ ayuda a entender la estabilidad térmica: reducir mucho el volumen puede comprometer la retención del dato.

> [!note] NOTA
> No confundir la temperatura absoluta $T$ (K) con el símbolo de tesla (T). Calentar el material para facilitar una inversión magnética no significa necesariamente fundirlo o desplazar sus cristales.

## RELACIÓN CON EL ALMACENAMIENTO

Un soporte necesita equilibrar facilidad de escritura y resistencia a inversiones involuntarias. Una alta anisotropía ayuda a retener información a densidades grandes, pero exige mayor esfuerzo para escribirla. Algunas técnicas utilizan calor localizado durante la escritura para reducir temporalmente la resistencia a la inversión magnética. La lectura debe detectar el estado con la menor perturbación posible.
