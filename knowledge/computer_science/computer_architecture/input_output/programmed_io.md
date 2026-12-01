---
aliases: [Programmed I/O, polling]
author: Mindusting
corrected: false
creationDate: 2026-12-01 10:35:01
headerFile: false
modificationDate: 2026-12-01 11:55:47
rating: 
tags: [ComputerArchitecture]
---

# E/S CONTROLADA POR PROGRAMA

> [!seealso]- MIRA TAMBIÉN
> - [Controlador de E/S](io_controllers.md)
> - [Interrupciones de E/S](interrupt_driven_io.md)
> - [DMA](dma.md)

> [!important] CONCEPTOS IMPORTANTES
> - La CPU emite las órdenes, consulta el estado y transfiere los datos.
> - El polling puede hacerse de forma periódica o mediante espera activa.
> - Es sencillo, pero puede desperdiciar tiempo de CPU.

## DEFINICIÓN

En la **E/S controlada por programa**, las instrucciones ejecutadas por la CPU dirigen las operaciones del periférico. El procesador pregunta al controlador si el dispositivo está preparado y realiza la transferencia cuando puede completarse. Los datos pasan por la CPU en el modelo básico.

## TIPOS DE ÓRDENES

| ORDEN     | ACCIÓN                                    |
|:--------- |:----------------------------------------- |
| Control   | Configura o inicia una operación          |
| Prueba    | Consulta el estado del dispositivo        |
| Lectura   | Transfiere datos del controlador a la CPU |
| Escritura | Transfiere datos de la CPU al controlador |

## ESPERA ACTIVA

```mermaid
flowchart TD
    A[Iniciar operacion] --> B[Leer estado]
    B --> C{Listo?}
    C -->|No| B
    C -->|Si| D[Transferir dato]
    D --> E{Quedan datos?}
    E -->|Si| B
    E -->|No| F[Fin]
```

> [!example] PSEUDOCÓDIGO
> 
> ```c
> iniciar_lectura();
> while (!(leer_estado() & LISTO)) {
>     // Espera activa.
> }
> dato = leer_datos();
> ```
> Las funciones representan accesos al controlador. No son funciones de una biblioteca de C. Un controlador real también necesita comprobación de errores y un criterio de tiempo de espera.

## CONSULTA PERIÓDICA

El polling no exige permanecer en un bucle continuo. La CPU puede consultar el estado cada cierto intervalo y ejecutar otras tareas entre consultas. Si el período es $T$, y un evento llega en un instante uniformemente distribuido, la latencia media hasta la siguiente consulta es aproximadamente $T/2$, sin contar ejecución o colas. El peor caso ideal es cercano a $T$.

> [!example] EJEMPLO
> Si cada consulta tarda 2 us y se realizan 1000 consultas por segundo, el coste de consultar es 2 ms/s, es decir, un 0.2 % del tiempo disponible. Si se consulta sin parar mientras se espera, el coste puede acercarse al 100 % del intervalo de espera.

## VENTAJAS E INCONVENIENTES

Es fácil de implementar y puede resultar útil en dispositivos rápidos o sencillos, o cuando el coste de generar y atender interrupciones supera al de consultar. En periféricos lentos, una espera activa prolongada puede impedir atender otros dispositivos o ejecutar tareas periódicas. Una consulta demasiado espaciada puede causar retraso o pérdida de datos si se llena un búfer.

> [!note] NOTA
> E/S por programa y E/S por interrupciones pueden utilizar los mismos registros de dispositivo. Cambia la manera de determinar cuándo se debe prestar servicio, no necesariamente la interfaz eléctrica.
