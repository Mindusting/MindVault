---
aliases: [Cronogramas de contadores, Ripple counter timing]
author: Mindusting
corrected: false
creationDate: 2026-12-02 04:27:00
headerFile: false
modificationDate: 2026-12-02 01:14:02
rating:
tags: [Binary, DigitalLogic]
---

# DISEÑO Y CRONOGRAMAS DE CONTADORES

> [!seealso]- MIRA TAMBIÉN
> - [Contadores](counters.md)
> - [Biestables](flip_flops.md)
> - [Circuitos secuenciales](sequential_logic.md)

> [!important] CONCEPTOS IMPORTANTES
> - El flanco activo determina el instante en que cambia el estado de un biestable.
> - En un contador asíncrono, el sentido de cuenta depende de la salida utilizada como reloj de la etapa siguiente.
> - Un cronograma debe distinguir los estados estables de los cambios transitorios.

## DEFINICIÓN

Un **cronograma** representa la evolución temporal de las señales de un circuito. Para analizar un contador no basta con conocer sus tablas de verdad: hay que identificar cuándo se produce cada flanco de reloj y qué señales lo generan.

## CONTADOR ASÍNCRONO DE CUATRO BITS

Se utilizan cuatro biestables T de flanco descendente, todos con $T=1$. También se pueden utilizar JK con $J=K=1$. Suponemos que un reset inicial pone las cuatro salidas a 0.

### CONTADOR ASCENDENTE

El reloj externo controla la primera etapa. La salida Q de cada etapa se conecta al reloj de la siguiente:

```text
CLK --> [FF0] --Q0--> [FF1] --Q1--> [FF2] --Q2--> [FF3]
          |             |             |             |
         Q0            Q1            Q2            Q3
```

Cuando Q0 pasa de 1 a 0, se produce un flanco descendente en FF1; este alterna Q1. Así se reproduce el acarreo de la suma binaria. Los estados que se leen una vez estabilizadas las salidas son:

| FLANCOS | Q3 Q2 Q1 Q0 | DECIMAL |
| -------:|:-----------:| -------:|
|       0 |    0000     |       0 |
|       1 |    0001     |       1 |
|       2 |    0010     |       2 |
|       3 |    0011     |       3 |
|       4 |    0100     |       4 |
|       5 |    0101     |       5 |
|       6 |    0110     |       6 |
|       7 |    0111     |       7 |
|       8 |    1000     |       8 |
|       9 |    1001     |       9 |
|      10 |    1010     |      10 |
|      11 |    1011     |      11 |
|      12 |    1100     |      12 |
|      13 |    1101     |      13 |
|      14 |    1110     |      14 |
|      15 |    1111     |      15 |
|      16 |    0000     |       0 |

### CONTADOR DESCENDENTE

Con los mismos biestables de flanco descendente, conectamos ahora la salida negada $\overline Q$ de cada etapa al reloj de la siguiente. Cuando Q pasa de 0 a 1, su negación pasa de 1 a 0. Se propaga así el préstamo de la resta.

```text
CLK --> [FF0] --not Q0--> [FF1] --not Q1--> [FF2] --not Q2--> [FF3]
```

Partiendo de cero, los primeros estados son `0000 -> 1111 -> 1110 -> 1101 -> 1100`. Si se emplean biestables de flanco ascendente, las conexiones para ambos sentidos se intercambian.

## DIVISOR DE FRECUENCIA ENTRE CUATRO

Dos etapas ascendentes producen la secuencia `00 -> 01 -> 10 -> 11 -> 00`. Q0 completa una oscilación cada dos períodos de entrada; Q1 completa una cada cuatro.

```text
Flanco CLK:   0 1 2 3 4 5 6 7 8
Q0 estable:   0 1 0 1 0 1 0 1 0
Q1 estable:   0 0 1 1 0 0 1 1 0
```

> [!abstract] FRECUENCIA Y PERÍODO
> 
> $$f_{Q_0}=\frac{f_{CLK}}2,\qquad f_{Q_1}=\frac{f_{CLK}}4$$
> 
> $$T_{Q_0}=2T_{CLK},\qquad T_{Q_1}=4T_{CLK}$$

> [!example] EJEMPLO
> Con reloj de 8 MHz, Q0 genera 4 MHz y Q1 genera 2 MHz. Su período es $1/(2\times10^6)=500\ \mathrm{ns}$. En régimen ideal, Q1 permanece alto durante dos períodos de entrada y bajo durante otros dos.

## RETARDOS DE PROPAGACIÓN

En el contador ascendente, la transición `0111 -> 1000` no se produce simultáneamente. Con un retardo simplificado $t_p$ por etapa:

| INSTANTE         | ESTADO |
|:---------------- |:------:|
| Antes del flanco |  0111  |
| $t_p$ después    |  0110  |
| $2t_p$ después   |  0100  |
| $3t_p$ después   |  0000  |
| $4t_p$ después   |  1000  |

Si cada etapa tarda 12 ns, el peor caso necesita aproximadamente 48 ns para estabilizarse. El límite ideal asociado a ese retardo es $1/(48\ \mathrm{ns})\approx20.83\ \mathrm{MHz}$; un circuito real necesita margen para otros requisitos temporales.

> [!note] NOTA
> Un decodificador conectado a las salidas podría interpretar temporalmente 0000 aunque la cuenta definitiva sea 1000. En un contador síncrono los cambios se inician con el mismo flanco, pero sus salidas tampoco tienen retardo exactamente nulo.

## EJERCICIOS

> [!question] EJERCICIO 1
> ¿Qué salidas de un contador de cuatro bits permiten dividir 16 MHz entre 8 y entre 16?

> [!success]- SOLUCIÓN
> Q2 proporciona 2 MHz y Q3 proporciona 1 MHz.

> [!question] EJERCICIO 2
> Un contador descendente de cuatro bits está en 0001. Indica los tres estados siguientes.

> [!success]- SOLUCIÓN
> `0000 -> 1111 -> 1110`.
