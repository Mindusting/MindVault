---
aliases: ["Lentes delgadas y formación de imágenes"]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-01 07:03:56
rating:
tags: [Optics]
---

# LENTES DELGADAS Y FORMACIÓN DE IMÁGENES

> [!seealso]- MIRA TAMBIÉN
> - [Reflexión y refracción de la luz](reflection_and_refraction.md)
> - [Óptica](optics.md)
> - [Fotodetectores y sensores CCD y CMOS](image_sensors.md)
> - [Luz láser y emisión estimulada](laser.md)

> [!important] CONCEPTOS IMPORTANTES
> - Una lente convergente tiene distancia focal positiva en la convención adoptada.
> - Una lente puede formar una imagen real o virtual.
> - La ecuación de lente delgada relaciona posición del objeto, imagen y distancia focal.
> - El signo del aumento lateral indica si la imagen está invertida o derecha.

## DEFINICIÓN

Una **lente** es un elemento óptico transparente limitado por superficies que refractan la luz, al menos una normalmente curva. La aproximación de lente delgada permite describir una lente cuyo grosor es pequeño frente a las distancias relevantes y cuyos rayos forman ángulos pequeños con el eje óptico (aproximación paraxial).

### TIPOS DE LENTES

- **Convergente:** hace converger rayos inicialmente paralelos hacia un foco real. En aire, una lente biconvexa de índice mayor que el entorno es un ejemplo habitual.
- **Divergente:** hace que rayos inicialmente paralelos se separen como si procedieran de un foco virtual. Una lente bicóncava en aire es un ejemplo habitual.

La forma por sí sola no determina la potencia en cualquier medio: importa la diferencia de índices de refracción entre lente y entorno.

## DISTANCIA FOCAL Y POTENCIA ÓPTICA

El **eje óptico** pasa por el centro de la lente y define la dirección principal. El **foco** es el punto donde convergen rayos inicialmente paralelos al eje, o desde el cual parecen divergir. La distancia focal $f$ se mide desde el plano de la lente delgada al foco.

> [!abstract] POTENCIA ÓPTICA
> 
> $$D=\frac1f$$
> 
> $f$ debe expresarse en metros; $D$ se mide en dioptrías ($\mathrm{m^{-1}}$).
> 
> Convergente: $f>0$; divergente: $f<0$.

> [!example] EJEMPLO
> Una lente convergente de distancia focal 20 cm tiene $D=1/0.20=+5\ \mathrm{m^{-1}}$, es decir, +5 dioptrías. Una lente divergente de -0.5 m tiene -2 dioptrías.

## FORMACIÓN DE IMÁGENES

Usaremos la siguiente convención de signos para luz incidente desde la izquierda:

- $s>0$: distancia de un objeto real situado antes de la lente.
- $s'>0$: imagen real situada después de la lente (los rayos convergen físicamente).
- $s'<0$: imagen virtual situada antes de la lente (las prolongaciones de los rayos convergen, no los propios rayos).
- $f>0$ para lente convergente, $f<0$ para divergente.

> [!abstract] ECUACIÓN DE LENTE DELGADA
> 
> $$\frac1f=\frac1s+\frac1{s'}$$
> 
> $$s'=\frac{fs}{s-f}$$
> 
> Todas las distancias se expresan en las mismas unidades. Si $s=f$, la imagen ideal se encuentra en el infinito.

### AUMENTO LATERAL

> [!abstract] FÓRMULA
> 
> $$m=\frac{h'}{h}=-\frac{s'}s$$
> 
> - $h$: altura del objeto.
> - $h'$: altura con signo de la imagen.
> - $m$: aumento lateral (sin unidad).
> 
> $m<0$ indica una imagen invertida; $m>0$ indica una imagen derecha.

### TRAZADO DE RAYOS PRINCIPALES

En una lente convergente delgada, para localizar la imagen se suelen dibujar dos o tres rayos desde la parte superior del objeto:

1. Un rayo paralelo al eje que sale pasando por el foco posterior.
2. Un rayo por el centro óptico que continúa aproximadamente recto.
3. Un rayo que pasa por el foco anterior y sale paralelo al eje.

```text
   objeto                     lente
                                |
        ^.----------------------|
        | ...                   |\
        |    ...                | \
        |       ...             |  \
        |          ...          |   \
        |             ...       |    \
        |                ...    |     \
        |                   ... |      \
 -------+---------------+------+++------+---+--------------> eje
                       F1       | ...  F2\  |
                                |    ...  \ |
                                |       ...\|
                                |          .v imagen
                                |

```

Esquema conceptual para un objeto fuera del foco. La línea horizontal que se desvía al atravesar la lente representa el primer rayo; los puntos representan el rayo que pasa por el centro óptico. F1 y F2 son los focos. El punto de intersección de los rayos determina una imagen real invertida. Para una imagen virtual deben prolongarse hacia atrás los rayos emergentes.

> [!example] EJEMPLO 1 - IMAGEN REAL
> Lente convergente de $f=10\ \mathrm{cm}$, objeto de 3 cm de altura a $s=30\ \mathrm{cm}$.
> 
> $$\frac1{s'}=\frac1{10}-\frac1{30}=\frac1{15}$$
> 
> $$s'=15\ \mathrm{cm},\qquad m=-15/30=-0.5$$
> 
> La imagen es real, invertida y mide 1.5 cm de altura en magnitud. Puede proyectarse sobre un sensor situado a 15 cm de la lente ideal.

> [!example] EJEMPLO 2 - IMAGEN VIRTUAL
> Con la misma lente y un objeto a $s=5\ \mathrm{cm}$:
> 
> $$\frac1{s'}=\frac1{10}-\frac15=-\frac1{10}$$
> 
> $$s'=-10\ \mathrm{cm},\qquad m=2$$
> 
> La imagen es virtual, derecha y de doble tamaño. Es el principio de una lupa.

> [!example] EJEMPLO 3 - LENTE DIVERGENTE
> $f=-10\ \mathrm{cm}$ y $s=20\ \mathrm{cm}$.
> 
> $$s'=\frac{(-10)\times20}{20-(-10)}\approx-6.67\ \mathrm{cm}$$
> 
> $$m\approx0.333$$
> 
> La imagen es virtual, derecha y reducida.

## CASOS DE UNA LENTE CONVERGENTE

| POSICIÓN DEL OBJETO | TIPO DE IMAGEN | TAMAÑO |
|:--|:--|:--|
| $s>2f$ | Real, invertida | Menor |
| $s=2f$ | Real, invertida | Igual |
| $f<s<2f$ | Real, invertida | Mayor |
| $s=f$ | Rayos emergentes paralelos | Imagen en infinito |
| $0<s<f$ | Virtual, derecha | Mayor |

## APLICACIONES Y LIMITACIONES

En una cámara se enfoca una imagen real sobre el sensor. Para objetos muy lejanos, $s'$ tiende a $f$; para objetos próximos se ajusta la distancia efectiva entre la óptica y el sensor o la configuración interna de las lentes. En lectores ópticos se concentra un haz sobre una región muy pequeña del soporte.

Una lente real presenta aberraciones y difracción. La apertura numérica y la longitud de onda limitan el tamaño mínimo de un punto enfocado. Para una apertura circular ideal y una imagen en régimen de difracción, el radio aproximado del primer mínimo del patrón de Airy es $0.61\lambda_0/\mathrm{NA}$, donde $\mathrm{NA}$ es la apertura numérica. No basta reducir geométricamente la distancia focal para alcanzar resolución ilimitada.

## SISTEMAS DE DOS LENTES DELGADAS

La imagen producida por la primera lente actúa como objeto para la segunda. Para dos lentes separadas una distancia $d$, se calcula primero $s'_1$ con la ecuación de lente delgada. La distancia objeto de la segunda es $s_2=d-s'_1$ si la luz viaja de izquierda a derecha. Si $s_2<0$, la segunda recibe rayos convergentes que habrían formado una imagen después de ella (objeto virtual para la segunda lente). El aumento total es $m=m_1m_2$.

> [!example] EJEMPLO
> Dos lentes convergentes de distancia focal 10 cm están separadas 60 cm. Un objeto se coloca 15 cm antes de la primera.
> 
> $$s'_1=\frac{10\times15}{15-10}=30\ \mathrm{cm}$$
> 
> Para la segunda, $s_2=60-30=30\ \mathrm{cm}$.
> 
> $$s'_2=\frac{10\times30}{30-10}=15\ \mathrm{cm}$$
> 
> Los aumentos son $m_1=-30/15=-2$ y $m_2=-15/30=-0.5$. El aumento total es $+1$: la imagen final es real, derecha respecto al objeto original y del mismo tamaño. Las dos inversiones producen una orientación final derecha.
