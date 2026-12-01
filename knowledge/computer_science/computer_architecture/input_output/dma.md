---
aliases: [Direct memory access]
author: Mindusting
corrected: false
creationDate: 2026-12-01 10:35:01
headerFile: false
modificationDate: 2026-12-01 11:51:37
rating: 
tags: [ComputerArchitecture]
---

# ACCESO DIRECTO A MEMORIA (DMA)

> [!seealso]- MIRA TAMBIÉN
> - [E/S por programa](programmed_io.md)
> - [E/S por interrupciones](interrupt_driven_io.md)
> - [Arbitraje](../bus_arbitration_and_timing.md)
> - [Procesador de E/S](io_processor.md)

> [!important] CONCEPTOS IMPORTANTES
> - DMA transfiere datos entre memoria y periférico sin que la CPU copie cada palabra.
> - La CPU configura la operación y el controlador solicita el bus cuando lo necesita.
> - El robo de ciclos no es una interrupción de programa.

## DEFINICIÓN

El **acceso directo a memoria** (*Direct Memory Access*, DMA) permite delegar una transferencia a un controlador hardware. La CPU inicia la operación especificando qué transferir; el controlador se encarga de las direcciones, el ritmo y el intercambio. Al finalizar puede generar una interrupción para notificar el resultado.

```text
     configuracion / IRQ
CPU <-------------------> DMA
 |                         |
 +------- Bus -------------+------ Memoria
                           |
                       Periferico
```

## REGISTROS BÁSICOS

- Registro de dirección: ubicación de memoria que se utilizará en la siguiente transferencia.
- Contador de palabras: cantidad pendiente de transferir.
- Registro de control: modo, dirección de transferencia y canal o dispositivo.
- Registro de estado: indica terminación, actividad y errores.

## FUNCIONAMIENTO

1. La CPU indica al DMA el periférico, la dirección inicial, el número de unidades y el sentido de transferencia.
2. El periférico y el DMA coordinan disponibilidad de datos.
3. El DMA solicita permiso para utilizar el bus, por ejemplo mediante BR/BG (*bus request/grant*).
4. Efectúa una transferencia entre periférico y memoria según la organización del sistema.
5. Actualiza la dirección y decrementa el contador; repite hasta terminar.
6. Libera el recurso y comunica la finalización o error a la CPU.

> [!example] EJEMPLO
> DMA configurado para escribir cuatro palabras de 32 bits desde un periférico, empezando en la dirección de byte `0x1000`:
> 
> | TRANSFERENCIA | DIRECCIÓN | CONTADOR DESPUÉS |
> |:------------- |:--------- |:---------------- |
> | 1             | `0x1000`  | 3                |
> | 2             | `0x1004`  | 2                |
> | 3             | `0x1008`  | 1                |
> | 4             | `0x100C`  | 0                |
> 
> El incremento es 4 porque las direcciones identifican bytes. En una memoria direccionada por palabras sería 1. Al llegar a cero se señala la finalización.

## MODOS DE OPERACIÓN

| MODO           | FUNCIONAMIENTO                                           | EFECTO                                                        |
|:-------------- |:-------------------------------------------------------- |:------------------------------------------------------------- |
| Ráfaga         | Mantiene el bus durante un bloque                        | Alto rendimiento del DMA; puede retrasar accesos de CPU       |
| Robo de ciclos | Obtiene el bus para una unidad o ciclo y lo libera       | Intercala accesos de CPU y DMA                                |
| Transparente   | Solo utiliza ciclos en que la CPU no necesita el recurso | Menor interferencia, rendimiento dependiente de ciclos libres |

```text
Rafaga:       CPU CPU DMA DMA DMA DMA CPU CPU
Robo ciclos:  CPU DMA CPU DMA CPU DMA CPU DMA
Transparente: CPU DMA CPU CPU DMA CPU CPU DMA (huecos libres)
```

En el modelo de bus único la CPU puede tener que esperar si necesita el bus ocupado. Eso no implica guardar su contexto ni ejecutar una ISR: es una espera de hardware. Si la CPU puede trabajar con registros o caché mientras el bus está ocupado, no necesariamente se detiene por completo.

## CÁLCULO DE RENDIMIENTO

> [!example] EJEMPLO
> Se transfieren 4096 bytes mediante un bus de 32 bits, una palabra cada 100 ns, sin sobrecoste.
> - Palabras: $4096/4=1024$.
> - Tiempo de ocupación: $1024\times100\ \mathrm{ns}=102.4\ \mathrm{us}$.
> - Ancho de banda ideal: 40 MB/s.
> 
> En ráfaga se pueden ocupar los 102.4 us de forma continua. En robo de ciclos la ocupación acumulada ideal es la misma, pero la transferencia total puede tardar más porque intercala accesos de CPU.

## NOTAS

DMA no elimina completamente la participación de CPU: hay configuración, sincronización y tratamiento de errores. Si la caché contiene copias de las zonas modificadas, el sistema debe garantizar coherencia mediante hardware o mantenimiento de caché. Los dispositivos no deben acceder fuera de los búferes autorizados; los sistemas que disponen de IOMMU pueden aplicar traducción y protección de direcciones de E/S.
