---
aliases: [Latch, Flip-flop, SR, JK, D, T]
author: Mindusting
corrected: false
creationDate: 2026-12-01 08:38:08
headerFile: false
modificationDate: 2026-12-01 09:19:24
rating: 
tags: [Binary, DigitalLogic]
---

# BIESTABLES

> [!seealso]- MIRA TAMBIÉN
> - [Circuitos secuenciales](sequential_logic.md)
> - [Contadores](counters.md)
> - [Registros de desplazamiento](shift_registers.md)

> [!important] CONCEPTOS IMPORTANTES
> - Un biestable conserva un bit de información.
> - Un latch es sensible a nivel y un flip-flop suele ser sensible a flanco.
> - Los tipos RS, JK, D y T tienen distintas reglas de actualización.

## DEFINICIÓN

Un **biestable** es un circuito con dos estados estables capaz de memorizar un bit mientras se mantengan las condiciones necesarias de funcionamiento. La realimentación permite que el estado se conserve aunque cambien algunas entradas. Denominamos $Q_t$ al estado actual y $Q_{t+1}$ al siguiente.

## BIESTABLE RS (SET-RESET)

Un latch RS construido con dos NOR realimentadas dispone de una entrada S (*set*) para establecer Q a 1 y una R (*reset*) para llevar Q a 0. Para entradas activas en alto:

|  S  |  R  | Q SIGUIENTE | OPERACIÓN        |
|:---:|:---:|:-----------:|:---------------- |
|  0  |  0  |  Q actual   | Mantener         |
|  0  |  1  |      0      | Reset            |
|  1  |  0  |      1      | Set              |
|  1  |  1  |  No válido  | Estado prohibido |

> [!abstract] ECUACIÓN CARACTERÍSTICA
> 
> $$Q_{t+1}=S+\overline R Q_t\qquad(SR=0)$$

En un latch NOR, si S y R valen 1, ambas salidas se fuerzan a 0 y dejan de ser complementarias. Al liberar ambas entradas simultáneamente, el estado final puede ser indeterminado. En un latch de NAND con entradas activas en bajo, las combinaciones se invierten: mantener ocurre con `11` y la prohibida es `00`.

```mermaid
flowchart LR
    R --> N1[NOR]
    S --> N2[NOR]
    N1 --> Q[Q]
    N2 --> QB[Q negada]
    Q --> N2
    QB --> N1
```

Las dos puertas se realimentan de forma cruzada: cada una recibe la salida de la otra. El esquema representa la relación funcional; las ecuaciones exactas son $Q=\overline{R+\overline Q}$ y $\overline Q=\overline{S+Q}$.

## BIESTABLE JK

El JK extiende el comportamiento RS: cuando ambas entradas valen 1, un flip-flop JK de flanco invierte el estado en lugar de tener una combinación prohibida.

|  J  |  K  | Q SIGUIENTE |
|:---:|:---:|:-----------:|
|  0  |  0  |  Q actual   |
|  0  |  1  |      0      |
|  1  |  0  |      1      |
|  1  |  1  |  Q negada   |

> [!abstract] ECUACIÓN CARACTERÍSTICA
> 
> $$Q_{t+1}=J\overline{Q_t}+\overline K Q_t$$

Si J y K permanecen a 1, Q alterna en cada flanco activo. Los diseños sensibles a nivel deben evitar cambios repetidos dentro de un pulso (*race-around*).

## BIESTABLE D (DATA)

El D almacena el valor de su entrada en el flanco activo del reloj.

> [!abstract] ECUACIÓN CARACTERÍSTICA
> 
> $$Q_{t+1}=D$$

Un latch D habilitado puede construirse a partir de RS con $S=EN\cdot D$ y $R=EN\cdot\overline D$, evitando activar ambas entradas simultáneamente. A diferencia del latch, un flip-flop D solo captura en el flanco especificado.

## BIESTABLE T (TOGGLE)

|  T  | Q SIGUIENTE |
|:---:|:-----------:|
|  0  |  Q actual   |
|  1  |  Q negada   |

> [!abstract] ECUACIÓN CARACTERÍSTICA
> 
> $$Q_{t+1}=Q_t\oplus T$$

Puede construirse conectando J y K a T en un JK, o mediante un D con entrada $D=Q\oplus T$. Si T permanece a 1, Q cambia en cada flanco y completa un período cada dos períodos de reloj: divide la frecuencia entre 2.

## TABLA DE EXCITACIÓN

La tabla de excitación indica qué entradas se requieren para producir una transición deseada. `X` significa que cualquiera de los dos valores es válido.

| Q ACTUAL | Q SIGUIENTE |  S  |  R  |  J  |  K  |  D  |  T  |
|:--------:|:-----------:|:---:|:---:|:---:|:---:|:---:|:---:|
|    0     |      0      |  0  |  X  |  0  |  X  |  0  |  0  |
|    0     |      1      |  1  |  0  |  1  |  X  |  1  |  1  |
|    1     |      0      |  0  |  1  |  X  |  1  |  0  |  1  |
|    1     |      1      |  X  |  0  |  X  |  0  |  1  |  0  |

## CRONOGRAMAS Y TEMPORIZACIÓN

> [!example] EJEMPLO
> Un flip-flop D de flanco ascendente parte de Q=0. Si en cinco flancos los valores estables de D son `1, 1, 0, 1, 0`, las salidas después de los flancos serán `1, 1, 0, 1, 0`.
> 
> ```text
> Flanco        1  2  3  4  5
> D capturado   1  1  0  1  0
> Q posterior   1  1  0  1  0
> ```

La entrada debe ser estable un tiempo antes del flanco (*setup*) y después (*hold*). La salida cambia después de un retardo de propagación. Las entradas asíncronas de preset y clear, cuando existen, pueden modificar el estado sin esperar al reloj.

## EJERCICIOS

1. Calcula la secuencia de Q de un JK con J=K=1 durante seis flancos, partiendo de Q=0.
2. ¿Qué entradas del RS activo en alto provocan la condición prohibida?
3. ¿Qué ecuación debe recibir un D para comportarse como un T?
