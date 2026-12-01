---
aliases: [I/O processor, channel]
author: Mindusting
corrected: false
creationDate: 2026-12-01 10:35:01
headerFile: false
modificationDate: 2026-12-01 11:54:47
rating: 
tags: [ComputerArchitecture]
---

# PROCESADOR DE ENTRADA/SALIDA

> [!seealso]- MIRA TAMBIÉN
> - [DMA](dma.md)
> - [Controladores](io_controllers.md)

> [!important] CONCEPTOS IMPORTANTES
> - Un procesador de E/S puede interpretar un programa de órdenes propio.
> - El DMA básico mueve bloques; un PE/S puede coordinar secuencias más complejas.
> - Los canales pueden seleccionar un periférico o multiplexar varios.

## DEFINICIÓN

Un **procesador de E/S (PE/S)** es una unidad especializada que ejecuta órdenes de entrada/salida de forma relativamente autónoma. Es una extensión del principio DMA: además de mover datos, puede seleccionar dispositivos, interpretar secuencias, comprobar estados y reaccionar a errores.

La CPU prepara un programa de E/S en memoria y entrega al PE/S la dirección de comienzo. El PE/S obtiene sus órdenes, realiza operaciones con los controladores y accede directamente a memoria. Al finalizar comunica una palabra de estado o una interrupción a la CPU.

```text
CPU ---- inicio ----> PE/S <----> Controlador A
 |                      |  <----> Controlador B
 |                      |
 +---- Memoria ---------+
       programa de E/S
       datos y estado
```

## FUNCIONES

- Interpretar órdenes específicas de E/S.
- Administrar varios dispositivos y prioridades.
- Agrupar datos de diferentes tamaños de palabra y adaptar ritmos.
- Transferir datos a memoria y comunicar estados.
- Ejecutar acciones previstas frente a errores.

## CANALES DE E/S

| ORGANIZACIÓN                 | FUNCIONAMIENTO                                                                                  |
|:---------------------------- |:----------------------------------------------------------------------------------------------- |
| Canal selector               | Atiende una transferencia de un dispositivo durante un intervalo; apropiado para flujos rápidos |
| Canal multiplexor de bytes   | Intercala unidades pequeñas de varios dispositivos lentos                                       |
| Canal multiplexor de bloques | Intercala bloques de distintos dispositivos                                                     |

Los canales multiplexores conservan el estado de cada operación para continuarla cuando corresponda. Multiplexar permite aprovechar huecos de servicio, pero exige administrar múltiples transferencias.

> [!example] EJEMPLO
> Un programa de E/S puede ordenar leer un bloque del dispositivo A a un búfer, comprobar el estado, repetir ante un error recuperable y notificar al procesador al completar varios bloques. Un DMA elemental solo conoce dirección, longitud y modo; la CPU tendría que coordinar el resto.

## COMPARACIÓN DE MÉTODOS

| MÉTODO             | DETECCIÓN DE DISPONIBILIDAD | QUIÉN TRANSFIERE DATOS            |
|:------------------ |:--------------------------- |:--------------------------------- |
| Por programa       | CPU consulta                | CPU                               |
| Por interrupciones | Controlador avisa           | CPU en ISR                        |
| DMA                | Controlador gestiona        | DMA                               |
| PE/S               | Programa de E/S             | Procesador de E/S y controladores |

La complejidad aumenta al delegar más funciones, pero se reduce el trabajo repetitivo de la CPU. Los sistemas reales combinan mecanismos; por ejemplo, DMA para datos y una interrupción para indicar finalización.
