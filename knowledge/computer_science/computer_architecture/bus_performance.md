---
aliases: [Rendimiento de buses, Bus bandwidth]
author: Mindusting
corrected: false
creationDate: 2026-12-02 04:27:00
headerFile: false
modificationDate: 2026-12-02 01:06:58
rating:
tags: [ComputerArchitecture]
---

# RENDIMIENTO DE LOS BUSES

> [!seealso]- MIRA TAMBIÉN
> - [Buses](buses.md)
> - [Arbitraje y temporización](bus_arbitration_and_timing.md)
> - [Memoria](memory/memory_organization.md)
> - [DMA](input_output/dma.md)

> [!important] CONCEPTOS IMPORTANTES
> - El ancho de banda teórico no incluye necesariamente la dirección, el arbitraje o la espera del dispositivo.
> - La tasa de operaciones y la tasa de bytes transferidos son magnitudes diferentes.
> - Los recursos pueden trabajar en paralelo; no se deben sumar tiempos que se solapan.

## DEFINICIÓN

El **ancho de banda** expresa la cantidad de información que puede transferirse por unidad de tiempo. Un bus puede tener una gran anchura de datos y, aun así, ofrecer poco caudal efectivo si cada transferencia requiere muchas fases de control o de espera.

La **latencia** es el tiempo necesario para completar una petición individual. El **caudal** es la cantidad de datos completados por unidad de tiempo durante un intervalo. Si se solapan peticiones, el caudal puede aumentar sin reducir la latencia de cada una.

## ANCHO DE BANDA TEÓRICO

> [!abstract] FÓRMULA
> 
> $$R_{max}=\frac{w}{8}\cdot f\cdot k$$
> 
> - $w$: anchura del bus de datos en bits.
> - $f$: frecuencia de reloj en Hz.
> - $k$: transferencias de datos por ciclo.
> - $R_{max}$: caudal en bytes por segundo, suponiendo que todos los ciclos transportan datos útiles.

> [!example] EJEMPLO
> Un bus de 64 bits a 50 MHz realiza una transferencia por ciclo. Cada transferencia mueve 8 bytes, por lo que su caudal máximo es $8\times50\times10^6=400\ \mathrm{MB/s}$ (MB decimal).

## TIEMPO DE TRANSACCIÓN Y CAUDAL EFECTIVO

Si no se solapan las fases de petición, arbitraje, dirección, espera y datos, se suman sus duraciones. Para una transacción que entrega $d$ bytes útiles:

$$R_{ef}=\frac{d}{t_{transaccion}}$$

> [!example] EJEMPLO
> En un bus se necesitan 12 ns para solicitar acceso, 18 ns para arbitrar y 30 ns para completar una operación de 4 bytes.
> 
> $$t=12+18+30=60\ \mathrm{ns}$$
> 
> $$f_{op}=\frac1{60\times10^{-9}}\approx16.67\times10^6\ \mathrm{op/s}$$
> 
> $$R_{ef}=4f_{op}\approx66.67\ \mathrm{MB/s}$$

### TRANSFERENCIAS EN RÁFAGA

Una ráfaga transporta varias palabras tras una sola fase de dirección, reduciendo el coste de control por palabra. En el bus de 64 bits a 50 MHz anterior, supongamos esta transacción de cuatro palabras:

```text
Ciclo: 1         2       3    4    5    6
Fase:  direccion espera  D0   D1   D2   D3
```

Cada ciclo dura 20 ns. El bus entrega 32 bytes en 120 ns. Su caudal es $32/(120\times10^{-9})\approx266.67\ \mathrm{MB/s}$. La eficiencia con respecto a su máximo teórico es $4/6=66.67\%$.

No se debe contar como datos útiles la dirección de la transacción ni los ciclos de espera. Si la fase de dirección de otra petición puede solaparse con los datos anteriores, este cálculo se debe adaptar al protocolo.

## REPARTO DEL ANCHO DE BANDA

El arbitraje puede afectar al caudal que recibe cada dispositivo, incluso si el caudal total no cambia.

> [!example] EJEMPLO
> Cuatro dispositivos A, B, C y D solicitan 24 MB/s cada uno. El bus admite 60 MB/s. Con prioridad fija D > C > B > A, D y C reciben 24 MB/s cada uno, B recibe los 12 MB/s restantes y A recibe 0. Con reparto equitativo y demanda constante, cada uno recibe 15 MB/s. Este modelo supone que los costes de arbitraje ya están descontados del caudal disponible.

## OCUPACIÓN DEL BUS

Para un dispositivo que produce $r$ bits/s y realiza transferencias de $w$ bits, sin relleno ni pérdidas, se necesitan $r/w$ transacciones por segundo. Si cada una ocupa el bus durante $t_b$ segundos:

$$U_b=\frac r w\cdot t_b$$

$U_b$ es una fracción entre 0 y 1 si el bus puede atender la demanda. Multiplicar por 100 da el porcentaje de ocupación.

> [!example] EJEMPLO
> Un periférico produce 8 Mbit/s y envía palabras de 32 bits. Cada transferencia ocupa 800 ns. Se realizan 250000 transferencias/s, por lo que $U_b=250000\times800\times10^{-9}=0.20$. Ocupa el 20 % del tiempo del bus.
> 
> Si la memoria requiere 1000 ns por palabra, la fracción de capacidad de esa memoria consumida por el periférico es 25 %, suponiendo un único puerto y ciclos sin solapamiento. No tiene por qué coincidir con la ocupación del bus.

## MÓDULOS DE MEMORIA CON OPERACIONES SOLAPADAS

Un módulo puede aceptar una petición de escritura y continuar trabajando internamente mientras el bus atiende a otro módulo. Supongamos que el bus se ocupa durante 100 ns y cada módulo tarda en total 600 ns en aceptar y completar una escritura.

| RECURSO   | LÍMITE IDEAL                                             |
|:--------- |:-------------------------------------------------------- |
| Bus       | $1/(100\ \mathrm{ns})=10\times10^6$ peticiones/s         |
| Un módulo | $1/(600\ \mathrm{ns})\approx1.67\times10^6$ peticiones/s |

Con seis módulos independientes y peticiones distribuidas uniformemente, se puede iniciar una petición cada 100 ns sin volver a un módulo antes de que haya terminado. Con menos módulos o con todas las direcciones dirigidas al mismo módulo, el sistema estará limitado por la memoria.

## EJERCICIOS

> [!question] EJERCICIO 1
> Un bus de 32 bits a 25 MHz necesita dos ciclos de dirección y espera y tres ciclos de datos para una ráfaga. Calcula el caudal máximo y el efectivo.

> [!success]- SOLUCIÓN
> Máximo: $4\times25\times10^6=100$ MB/s. Efectivo: 12 bytes en $5\times40=200$ ns, es decir, 60 MB/s.

> [!question] EJERCICIO 2
> Un dispositivo solicita 400000 transferencias/s y cada una ocupa 2.5 us de bus. ¿Queda tiempo para otros dispositivos?

> [!success]- SOLUCIÓN
> $400000\times2.5\times10^{-6}=1$. Consume el 100 % del recurso en el modelo ideal. Cualquier sobrecoste o demanda adicional supera su capacidad.
