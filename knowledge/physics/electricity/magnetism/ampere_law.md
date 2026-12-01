---
aliases: [Ley de Ampère]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-01 06:24:37
rating:
tags: [Electricity]
---

# LEY DE AMPÈRE

> [!seealso]- MIRA TAMBIÉN
> - [Ley de Biot-Savart](biot_savart_law.md)
> - [Espiras, imanes y solenoides](current_loops_and_solenoids.md)
> - [Campo magnético](magnetic_field.md)
> - [Ecuaciones de Maxwell](../electromagnetic_waves/maxwell_equations.md)

> [!important] CONCEPTOS IMPORTANTES
> - La ley de Ampère relaciona la circulación del campo magnético con la corriente que atraviesa una superficie.
> - En magnetostática, la circulación depende de la corriente neta enlazada por el camino.
> - Permite calcular campos fácilmente cuando existe simetría suficiente.
> - Para campos variables en el tiempo se necesita la generalización de Maxwell.

## DEFINICIÓN

La **ley de Ampère** en magnetostática relaciona una integral del campo magnético a lo largo de una curva cerrada con la corriente total que atraviesa una superficie delimitada por esa curva.

> [!abstract] FÓRMULA
> 
> $$\oint_C\vec B\cdot d\vec l=\mu_0I_{\mathrm{enc}}$$
> 
> - $C$: camino cerrado amperiano, orientado.
> - $d\vec l$: elemento de desplazamiento tangente al camino (m).
> - $I_{\mathrm{enc}}$: corriente neta que atraviesa una superficie limitada por $C$ (A).
> 
> La orientación positiva de la superficie y el sentido de recorrido están relacionados mediante la regla de la mano derecha.

La integral de línea se denomina **circulación**. No es lo mismo que el flujo magnético, que integra el campo a través de una superficie. La ley de Ampère permite conocer la circulación incluso sin simetría, pero no siempre el valor local de $B$.

## APLICACIONES

### CABLE RECTO INFINITO

Por simetría, el campo es tangente a las circunferencias alrededor del cable y tiene igual módulo en todos los puntos de cada circunferencia. Elegimos un camino circular de radio $r$ que enlaza el cable.

$$\oint_C\vec B\cdot d\vec l=B(2\pi r)=\mu_0I$$

$$B=\frac{\mu_0I}{2\pi r}$$

Si el cable macizo tiene radio $a$ y corriente uniformemente repartida, para $r<a$ la corriente encerrada es $I r^2/a^2$. Por tanto, dentro del cable $B=\mu_0Ir/(2\pi a^2)$.

### SOLENOIDE LARGO

Para un solenoide ideal de $n=N/l$ espiras por metro, elegimos un camino rectangular con un lado de longitud $s$ paralelo al campo dentro del solenoide y el otro fuera. El campo exterior se aproxima a cero y los lados transversales no aportan circulación. La corriente enlazada es $nsI$.

$$Bs=\mu_0nsI$$

$$B=\mu_0nI$$

### FUERZA ENTRE CABLES PARALELOS

Dos hilos largos con corrientes $I_1$ e $I_2$, separados una distancia $d$, se ejercen fuerzas magnéticas. El campo del primero en la posición del segundo es $B_1=\mu_0I_1/(2\pi d)$.

$$\frac{F}{l}=\frac{\mu_0I_1I_2}{2\pi d}$$

- Corrientes en el mismo sentido: atracción.
- Corrientes en sentidos opuestos: repulsión.

> [!example] EJEMPLO
> Dos hilos largos separados $0.05\ \mathrm m$ conducen $3\ \mathrm A$ y $4\ \mathrm A$ en el mismo sentido.
> 
> $$F/l=\frac{4\pi\times10^{-7}\times3\times4}{2\pi\times0.05}=4.8\times10^{-5}\ \mathrm{N/m}$$
> 
> Cada hilo es atraído hacia el otro. Si duplicamos ambas corrientes, la fuerza por unidad de longitud se multiplica por cuatro.

> [!example] EJEMPLO - SUPERPOSICIÓN DE CAMPOS
> Dos hilos largos y paralelos conducen la misma corriente en el mismo sentido. En el punto medio entre ellos, los campos tienen el mismo módulo y sentidos opuestos: el campo total es nulo. Si las corrientes tienen sentidos opuestos, sus campos se refuerzan en ese punto.

## GENERALIZACIÓN DE MAXWELL

Si el campo eléctrico varía en el tiempo, puede existir circulación magnética incluso donde no pasa corriente de conducción. La ley de Ampère-Maxwell añade el término de variación del flujo eléctrico. Se desarrolla junto con las ecuaciones de Maxwell.
