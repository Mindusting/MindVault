---
aliases: ["Polarización y birrefringencia"]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-01 07:00:54
rating:
tags: [Optics]
---

# POLARIZACIÓN Y BIRREFRINGENCIA

> [!seealso]- MIRA TAMBIÉN
> - [Propiedades de las ondas electromagnéticas](../electricity/electromagnetic_waves/wave_properties.md)
> - [Luz láser y emisión estimulada](laser.md)
> - [Reflexión y refracción de la luz](reflection_and_refraction.md)
> - [Grabación magneto-óptica](../memory/magneto_optical_recording.md)

> [!important] CONCEPTOS IMPORTANTES
> - La polarización describe la orientación de la oscilación del campo eléctrico.
> - Un medio anisótropo puede tener distintos índices de refracción para diferentes polarizaciones.
> - En un cristal uniaxial se distinguen modos ordinario y extraordinario.
> - Una lámina birrefringente puede introducir un retardo de fase controlado.

## POLARIZACIÓN DE LA LUZ

En una onda electromagnética transversal, el campo eléctrico oscila en un plano perpendicular a la dirección de propagación. La **polarización** describe cómo cambia su dirección en ese plano a medida que transcurre el tiempo.

- **Lineal:** el campo oscila sobre una dirección fija.
- **Circular:** dos componentes perpendiculares de igual amplitud están desfasadas un cuarto de periodo y el campo gira describiendo una circunferencia.
- **Elíptica:** caso general en el que el extremo del vector describe una elipse.

La luz no polarizada contiene orientaciones que no mantienen una relación de fase fija durante el tiempo de medida. Un polarizador transmite preferentemente un modo de polarización determinado.

> [!abstract] LEY DE MALUS
> 
> $$I=I_0\cos^2\theta$$
> 
> Válida para luz linealmente polarizada que atraviesa un polarizador lineal ideal. $\theta$ es el ángulo entre la polarización incidente y el eje de transmisión, e $I_0$ la intensidad antes del polarizador.

> [!example] EJEMPLO
> Si el ángulo es 60 grados, se transmite $\cos^2(60\ \text{grados})=0.25$, es decir, un cuarto de la intensidad incidente.

## DEFINICIÓN DE BIRREFRINGENCIA

La **birrefringencia** o doble refracción es una propiedad de materiales ópticamente anisótropos: sus propiedades ópticas dependen de la dirección y de la polarización de la onda. En un cristal uniaxial, la luz puede descomponerse en dos modos con distintas velocidades de fase.

- **Rayo ordinario:** presenta un índice ordinario $n_o$ que no depende de la dirección de propagación en el cristal uniaxial.
- **Rayo extraordinario:** su índice efectivo depende del ángulo respecto al eje óptico. El índice principal extraordinario se denomina $n_e$.

En una dirección adecuada los dos modos pueden seguir trayectorias diferentes, produciendo una imagen doble. A lo largo del eje óptico de un cristal uniaxial se igualan los índices efectivos de ambos modos y desaparece la doble refracción.

> [!abstract] BIRREFRINGENCIA PRINCIPAL
> 
> $$\Delta n=n_e-n_o$$
> 
> El signo indica qué índice principal es mayor; su magnitud mide la diferencia. Para una geometría concreta se utilizan los índices efectivos de los dos modos.

## RETARDO DE FASE

Si una lámina de grosor $d$ se orienta para que las dos polarizaciones principales experimenten índices $n_1$ y $n_2$, ambas conservan la frecuencia, pero acumulan distinta fase. Para incidencia normal y despreciando reflexiones:

> [!abstract] FÓRMULA
> 
> $$\Delta\varphi=\frac{2\pi d}{\lambda_0}(n_2-n_1)$$
> 
> - $d$: grosor (m).
> - $\lambda_0$: longitud de onda en el vacío (m).
> - $\Delta\varphi$: diferencia de fase (rad).

Una **lámina de cuarto de onda** introduce un retardo de magnitud $\pi/2$ módulo $2\pi$. Si recibe luz lineal a 45 grados de sus ejes, las dos componentes tienen igual amplitud y la salida puede ser circular. Una **lámina de media onda** introduce $\pi$ y puede rotar la polarización lineal.

> [!example] EJEMPLO
> Una lámina con $|\Delta n|=0.01$ se utiliza con luz de 600 nm. Para obtener un retardo de cuarto de onda de primer orden:
> 
> $$d=\frac{\lambda_0}{4|\Delta n|}=\frac{600\times10^{-9}}{4\times0.01}=15\ \mu\mathrm m$$

## APLICACIONES

Los sistemas ópticos pueden usar divisores de haz polarizantes y láminas birrefringentes para separar la luz de ida y la luz reflejada. En algunos lectores de disco, un recorrido de ida y vuelta por una lámina de cuarto de onda con la orientación apropiada permite que el haz reflejado llegue a un fotodetector separado de la fuente.

La birrefringencia también permite estudiar tensiones mecánicas en ciertos plásticos y controlar la luz en pantallas y comunicaciones. En otros casos es un efecto no deseado: puede alterar la polarización y reducir el rendimiento de un sistema óptico.

> [!note] NOTA
> La birrefringencia no es lo mismo que el efecto Kerr magneto-óptico. La primera procede de una diferencia de índices entre polarizaciones; el segundo relaciona el estado de polarización de la luz reflejada con la magnetización del material. Ambos pueden utilizarse en sistemas de almacenamiento.
