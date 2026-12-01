---
aliases: ["Reflexión y refracción de la luz"]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-01 07:03:51
rating:
tags: [Optics]
---

# REFLEXIÓN Y REFRACCIÓN DE LA LUZ

> [!seealso]- MIRA TAMBIÉN
> - [Óptica](optics.md)
> - [Propiedades de las ondas electromagnéticas](../electricity/electromagnetic_waves/wave_properties.md)
> - [Polarización y birrefringencia](birefringence.md)
> - [Lentes delgadas y formación de imágenes](thin_lenses.md)
> - [Fibra óptica](optical_fiber.md)

> [!important] CONCEPTOS IMPORTANTES
> - Los ángulos de incidencia, reflexión y refracción se miden desde la normal.
> - La frecuencia de la luz se conserva al cruzar una interfaz estacionaria.
> - El índice de refracción relaciona la velocidad de fase con la velocidad de la luz en el vacío.
> - La reflexión total interna requiere pasar de un medio de mayor índice a otro menor y superar el ángulo crítico.

## ÓPTICA GEOMÉTRICA

La óptica geométrica representa la propagación de luz mediante **rayos**. Es una aproximación útil cuando las dimensiones relevantes son grandes frente a la longitud de onda. Los rayos se propagan en línea recta dentro de medios homogéneos e isótropos, y cambian de dirección en las interfaces.

La **normal** es la recta perpendicular a la superficie en el punto de incidencia. Se utiliza para medir todos los ángulos de la interfaz, no la propia superficie.

## REFLEXIÓN

La **reflexión** ocurre cuando parte de la luz regresa al medio del que procedía. En una superficie lisa se produce reflexión especular; si la superficie presenta irregularidades, puede producirse reflexión difusa en numerosas direcciones.

```text
    incidente    normal     reflejado
          \        |        /
           \       |       /
            \      |      /
             \     |     /
  -----------------o---------------- superficie
```

> [!abstract] LEY DE LA REFLEXIÓN
> 
> $$\theta_i=\theta_r$$
> 
> El rayo incidente, la normal y el reflejado se encuentran en el mismo plano.

Si el rayo forma 30 grados con la superficie, forma 60 grados con la normal y se refleja a 60 grados de esta.

## ÍNDICE DE REFRACCIÓN

En un medio transparente, la velocidad de fase de la luz $v$ se relaciona con la del vacío mediante:

> [!abstract] FÓRMULA
> 
> $$n=\frac cv,\qquad v=\frac cn$$
> 
> - $n$: índice de refracción (sin unidad).
> - $c$: velocidad en el vacío (aproximadamente $3\times10^8\ \mathrm{m/s}$).
> - $v$: velocidad de fase en el medio (m/s).

En medios ópticos usuales, como agua o vidrio, $n>1$. El índice depende de la longitud de onda y del material. Al cambiar de medio a través de una interfaz estacionaria, la frecuencia se mantiene y la longitud de onda cambia: $\lambda=v/f=\lambda_0/n$.

> [!example] EJEMPLO
> Luz de 600 nm en el vacío entra en un vidrio de $n=1.5$. Su velocidad de fase pasa a aproximadamente $2\times10^8\ \mathrm{m/s}$ y su longitud de onda a 400 nm. La frecuencia sigue siendo aproximadamente $5\times10^{14}\ \mathrm{Hz}$.

## REFRACCIÓN Y LEY DE SNELL

La **refracción** es el cambio de dirección de propagación que puede acompañar el paso de luz entre medios con diferentes velocidades de fase.

```text
              \   | normal
           n1  \  |
  --------------\-o------------- interfaz
                 | \
           n2    |  \
                 |   v
```

> [!abstract] LEY DE SNELL
> 
> $$n_1\sin\theta_1=n_2\sin\theta_2$$
> 
> - $n_1$, $n_2$: índices del medio incidente y del medio transmitido.
> - $\theta_1$, $\theta_2$: ángulos medidos desde la normal.

Si $n_2>n_1$, el rayo transmitido se acerca a la normal. Si $n_2<n_1$, se aleja de ella. A incidencia normal, la dirección no cambia, aunque sí la velocidad de fase y la longitud de onda.

> [!example] EJEMPLO
> Desde aire ($n_1\approx1$) llega un rayo a un vidrio de $n_2=1.5$ con $\theta_1=30$ grados.
> 
> $$\sin\theta_2=\frac{1\times\sin30^\circ}{1.5}=\frac13$$
> 
> $$\theta_2=\arcsin(1/3)\approx19.47^\circ$$
> 
> El rayo se acerca a la normal porque el índice aumenta.

## REFLEXIÓN TOTAL INTERNA

Cuando la luz intenta pasar desde un medio de índice $n_1$ a otro de índice menor $n_2$, el ángulo transmitido crece al aumentar el incidente. El **ángulo crítico** o **ángulo límite** es aquel para el cual el rayo refractado sería tangente a la interfaz ($\theta_2=90^\circ$).

> [!abstract] FÓRMULA
> 
> $$\theta_c=\arcsin\left(\frac{n_2}{n_1}\right),\qquad n_1>n_2$$
> 
> Para $\theta_1>\theta_c$ se produce reflexión total interna en una interfaz ideal entre medios transparentes.

En ese caso no hay una onda propagante transmitida hacia el segundo medio, aunque existe un campo evanescente que decrece cerca de la interfaz. Por debajo del ángulo crítico suelen coexistir reflexión parcial y transmisión.

> [!example] EJEMPLO
> Para vidrio ($n_1=1.5$) y aire ($n_2=1$):
> 
> $$\theta_c=\arcsin(1/1.5)\approx41.81^\circ$$
> 
> Un rayo interno que incide a 50 grados respecto a la normal sufre reflexión total; a 30 grados puede transmitirse. Si el rayo viaja desde el aire hacia el vidrio, no existe este ángulo crítico porque el orden de índices se ha invertido.

## DISPERSIÓN Y LIMITACIONES

Si el índice depende de la frecuencia, los distintos colores se refractan de forma diferente. Este fenómeno se denomina **dispersión cromática** y explica que un prisma separe luz blanca. La óptica geométrica no describe por sí sola la interferencia, la difracción ni la polarización; para ello se necesitan modelos ondulatorios.
