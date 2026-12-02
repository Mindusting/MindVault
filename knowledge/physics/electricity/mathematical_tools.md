---
aliases: [Herramientas matemáticas para el electromagnetismo]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-01 06:23:23
rating:
tags: [Electricity]
---

# HERRAMIENTAS MATEMÁTICAS PARA EL ELECTROMAGNETISMO

> [!seealso]- MIRA TAMBIÉN
> - [Campo eléctrico](electrostatics/electric_field.md)
> - [Campo eléctrico de cargas continuas](electrostatics/electric_field_continuous_charges.md)
> - [Ley de Faraday](electromagnetic_induction/faradays_law.md)

> [!important] CONCEPTOS IMPORTANTES
> - Un escalar tiene un valor; un vector tiene componentes, magnitud, dirección y sentido.
> - El producto escalar sirve para calcular proyecciones; el vectorial produce un vector perpendicular.
> - Una integral suma contribuciones muy pequeñas; una derivada mide cómo cambia una magnitud.
> - Los ángulos de las fórmulas deben interpretarse según los vectores que intervienen.

## ESCALARES Y VECTORES

Una **magnitud escalar** se expresa con un número y su unidad (por ejemplo, la carga o el potencial). Puede tener signo. Una **magnitud vectorial** necesita además dirección y sentido (por ejemplo, el campo eléctrico o la fuerza).

En coordenadas cartesianas, $\vec{a}=(a_x,a_y,a_z)$. Su módulo es $|\vec{a}|=\sqrt{a_x^2+a_y^2+a_z^2}$ y, si no es nulo, su vector unitario es $\hat{a}=\vec{a}/|\vec{a}|$. Un vector unitario tiene módulo 1 y no tiene unidades.

## PRODUCTO ESCALAR

> [!abstract] FÓRMULA
> 
> $$\vec{a}\cdot\vec{b}=|\vec{a}||\vec{b}|\cos\theta=a_xb_x+a_yb_y+a_zb_z$$
> 
> - $\theta$: ángulo entre ambos vectores.
> - El resultado es un escalar, positivo, negativo o nulo.

Sirve, por ejemplo, para calcular qué parte de un campo atraviesa perpendicularmente una superficie. Si los vectores son perpendiculares, el producto es cero.

## PRODUCTO VECTORIAL

> [!abstract] FÓRMULA
> 
> $$|\vec{a}\times\vec{b}|=|\vec{a}||\vec{b}|\sin\theta$$
> 
> $$\vec{a}\times\vec{b}=(a_yb_z-a_zb_y,\ a_zb_x-a_xb_z,\ a_xb_y-a_yb_x)$$

Su sentido se obtiene con la regla de la mano derecha: se giran los dedos desde el primer vector hacia el segundo; el pulgar indica el sentido del resultado. Invertir el orden invierte el signo. Si los vectores son paralelos, el producto es cero.

> [!example] EJEMPLO
> Si $\vec{a}=(2,0,0)$ y $\vec{b}=(0,3,0)$:
> 
> $$\vec{a}\cdot\vec{b}=0$$
> 
> $$\vec{a}\times\vec{b}=(0,0,6)$$
> 
> El segundo resultado apunta hacia el eje $z$ positivo.

## DERIVADA

Una derivada mide la variación instantánea de una magnitud con respecto a otra. Si $x$ representa posición, $dV/dx$ mide cuánto cambia el potencial por unidad de distancia. Si $t$ representa tiempo, $d\Phi/dt$ mide cuánto cambia el flujo por unidad de tiempo.

> [!abstract] REGLAS ÚTILES
> 
> $$\frac{d}{dx}c=0,\qquad \frac{d}{dx}x^n=nx^{n-1}$$
> 
> $$\frac{d}{dt}e^{-t/\tau}=-\frac{1}{\tau}e^{-t/\tau}$$
> 
> $c$ y $\tau$ son constantes en estas expresiones. La derivada parcial $\partial f/\partial x$ cambia $x$ manteniendo las otras variables fijas.

> [!example] EJEMPLO
> Si $V(x)=12-3x$, entonces $dV/dx=-3\ \mathrm{V/m}$: el potencial disminuye 3 voltios por cada metro que avanzamos en $x$.

## INTEGRAL

Cuando se conoce la aportación de cada parte de un objeto, una integral permite reunir todas las aportaciones. Por ejemplo, si un hilo tiene carga uniforme por unidad de longitud $\lambda$, un tramo pequeño de longitud $dx$ contiene $dq=\lambda\,dx$.

> [!abstract] FÓRMULA
> 
> $$Q=\int_a^b\lambda\,dx=\lambda(b-a)$$
> 
> La segunda igualdad solo es válida si $\lambda$ es constante.

> [!note] NOTA (para programadores)
> Una integral definida se puede aproximar dividiendo un intervalo en muchos trozos, evaluando la función en cada trozo y acumulando sus aportaciones. Para una función continua, al hacer los trozos cada vez más pequeños, la suma converge a la integral.
> 
> ```python
> def integrate(f, a, b, steps=10000):
>     dx = (b - a) / steps
>     return sum(f(a + (i + 0.5) * dx) * dx
>                for i in range(steps))
>
> print(integrate(lambda x: x, 0, 2)) # Aproximadamente 2
> ```

### TIPOS DE INTEGRACIÓN

| NOTACIÓN                           | QUÉ SE RECORRE                             |
|:---------------------------------- |:------------------------------------------ |
| $\int_C f\,dl$                     | Una línea o trayectoria                    |
| $\int_S f\,dA$                     | Una superficie                             |
| $\int_{\mathcal V} f\,d\mathcal V$ | Un volumen                                 |
| $\oint_C$                          | Una trayectoria cerrada                    |
| $\oint_S$                          | Una superficie cerrada (según el contexto) |

En una superficie, $d\vec{A}=\hat{n}\,dA$ representa un trozo de área con una normal perpendicular. En una superficie cerrada se elige la normal hacia fuera. En una curva, $d\vec{l}$ es un desplazamiento tangente a ella.

## UNIDADES Y CONVERSIONES

| PREFIJO | SÍMBOLO |     FACTOR |
|:------- |:-------:| ----------:|
| Pico    |    p    | $10^{-12}$ |
| Nano    |    n    |  $10^{-9}$ |
| Micro   |  $\mu$  |  $10^{-6}$ |
| Mili    |    m    |  $10^{-3}$ |
| Kilo    |    k    |     $10^3$ |
| Mega    |    M    |     $10^6$ |
| Giga    |    G    |     $10^9$ |

La intensidad de corriente $I$ es la carga que atraviesa una sección por unidad de tiempo: $I=dQ/dt$. Si es constante, $Q=I\Delta t$. Por tanto, $1\ \mathrm{C}=1\ \mathrm{A\cdot s}$.

> [!example] EJEMPLO
> $2\ \mathrm{cm}=0.02\ \mathrm{m}$, pero $2\ \mathrm{cm^2}=2\times10^{-4}\ \mathrm{m^2}$. La conversión de unidades de área eleva al cuadrado el factor de longitud, no el número de la medida.
