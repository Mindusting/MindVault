---
aliases: [Finite state machine, FSM, Moore, Mealy]
author: Mindusting
corrected: false
creationDate: 2026-12-01 08:38:08
headerFile: false
modificationDate: 2026-12-01 09:18:53
rating: 
tags: [Binary, DigitalLogic]
---

# MÁQUINAS DE ESTADOS FINITOS

> [!seealso]- MIRA TAMBIÉN
> - [Circuitos secuenciales](sequential_logic.md)
> - [Biestables](flip_flops.md)

> [!important] CONCEPTOS IMPORTANTES
> - Una FSM representa un conjunto finito de estados y reglas de transición.
> - El estado resume la información relevante de entradas anteriores.
> - Las máquinas de Moore y Mealy difieren en el cálculo de las salidas.

## DEFINICIÓN

Una **máquina de estados finitos** (FSM, *Finite State Machine*) describe un sistema cuyo comportamiento depende del estado actual y de sus entradas. El estado contiene la información del pasado necesaria para determinar la evolución futura; no hace falta guardar toda la secuencia de entradas.

> [!abstract] FUNCIONES
> 
> $$Q_{t+1}=f(Q_t,X_t)$$
> 
> $$Y_t=g(Q_t,X_t)\quad\text{(Mealy)}$$
> 
> $$Y_t=g(Q_t)\quad\text{(Moore)}$$
> 
> - $Q_t$: estado actual.
> - $X_t$: entradas.
> - $Y_t$: salidas.
> - $f$: función de transición.
> - $g$: función de salida.

## IMPLEMENTACIÓN SÍNCRONA

Los biestables guardan el estado. Una lógica combinacional calcula el próximo estado a partir de las entradas y el estado actual. En el flanco activo del reloj, los biestables capturan el nuevo estado. Otra lógica calcula las salidas.

```text
                 +------------------+
Entradas ------->| Logica de estado |----> D
            +--->| siguiente        |      |
            |    +------------------+      v
            |                         +---------+
            +--------- Q <------------| Registro|<-- CLK
                       |              +---------+
                       v
               Logica de salida -----> Y
```

## EJEMPLO: DETECTOR DE PARIDAD

Se desea que la salida indique si se ha recibido una cantidad impar de unos. Cada flanco procesa un bit X. Basta un estado `PAR` y otro `IMPAR`; al recibir un 1 se cambia de estado y al recibir un 0 se mantiene.

```mermaid
stateDiagram-v2
    [*] --> PAR
    PAR --> PAR: X=0
    PAR --> IMPAR: X=1
    IMPAR --> IMPAR: X=0
    IMPAR --> PAR: X=1
```

| ESTADO ACTUAL |  X  | ESTADO SIGUIENTE | Y ACTUAL |
|:------------- |:---:|:---------------- |:--------:|
| PAR           |  0  | PAR              |    0     |
| PAR           |  1  | IMPAR            |    0     |
| IMPAR         |  0  | IMPAR            |    1     |
| IMPAR         |  1  | PAR              |    1     |

Se codifica `PAR=0`, `IMPAR=1`. La función de estado siguiente es $Q_{t+1}=Q_t\oplus X_t$ y la salida Moore es $Y_t=Q_t$. Se implementa con una XOR y un biestable D inicializado a 0.

> [!example] EJEMPLO
> Con entradas `1, 0, 1, 1`, los estados después de cada flanco son `IMPAR, IMPAR, PAR, IMPAR`. El resultado final es 1 porque se recibieron tres unos.

## CODIFICACIÓN DE ESTADOS

Para representar $N$ estados con una codificación binaria compacta se necesitan al menos:

$$n=\lceil\log_2 N\rceil$$

Por ejemplo, cinco estados necesitan tres bits. Los tres códigos restantes deben tratarse según el diseño (recuperación a un estado válido, indiferentes si está justificado, etc.). También existen codificaciones con un bit por estado (*one-hot*).

## CIRCUITOS ASÍNCRONOS

Un circuito secuencial asíncrono puede evolucionar sin un reloj común, al cambiar sus entradas o propagarse sus señales internas. Las tablas de flujo permiten describir estados estables y transiciones. Los retardos distintos pueden provocar carreras o estados transitorios; por eso no basta con copiar sin modificaciones el diseño de una FSM síncrona.

## EJERCICIOS

1. ¿Cuántos biestables necesita como mínimo una FSM con 10 estados en codificación binaria?
2. Dibuja la tabla de estados de un contador de módulo 3 con habilitación.
3. Explica la diferencia entre calcular la salida a partir del estado y hacerlo a partir del estado y las entradas.
