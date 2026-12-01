---
aliases: [I/O controller, peripherals]
author: Mindusting
corrected: false
creationDate: 2026-12-01 10:35:01
headerFile: false
modificationDate: 2026-12-01 11:54:00
rating: 
tags: [ComputerArchitecture]
---

# DISPOSITIVOS EXTERNOS Y CONTROLADORES DE E/S

> [!seealso]- MIRA TAMBIÉN
> - [Entrada y salida](input_output.md)
> - [Buses](../buses.md)
> - [E/S por programa](programmed_io.md)

> [!important] CONCEPTOS IMPORTANTES
> - Un controlador de E/S adapta el bus del sistema a uno o más periféricos.
> - Los registros de datos, estado y control cumplen funciones diferentes.
> - Un controlador hardware no es lo mismo que un driver software.

## DEFINICIÓN

Un **periférico** es un dispositivo que se comunica con el computador para intercambiar información o realizar alguna acción externa al procesamiento central. Los dispositivos pueden estar orientados a la comunicación con personas (teclado, pantalla), con máquinas (sensores, almacenamiento) o con otros computadores (interfaces de red).

Los periféricos no se conectan directamente a las unidades de procesamiento: sus velocidades, formatos de datos, tamaños de palabra y protocolos pueden ser distintos. Un **controlador de entrada/salida** se encarga de adaptar la comunicación.

```text
CPU / Memoria <--> Bus del sistema <--> Controlador <--> Periferico
                                           |                 |
                                  Datos, estado, control     |
                                  Adaptacion de velocidad ---+
```

## ESTRUCTURA DEL CONTROLADOR

| ELEMENTO            | FUNCIÓN                                                  |
|:------------------- |:-------------------------------------------------------- |
| Registro de datos   | Almacena temporalmente la información transferida        |
| Registro de estado  | Indica listo, ocupado, error, petición de servicio, etc. |
| Registro de control | Recibe órdenes y configuración de la CPU                 |
| Lógica de dirección | Identifica el controlador y el registro solicitado       |
| Lógica de interfaz  | Genera y recibe señales del periférico                   |
| Búfer               | Compensa diferencias temporales de velocidad             |

Un dispositivo puede compartir un registro para varias funciones o disponer de colas completas. La separación de la tabla es lógica y no obliga a una implementación particular.

## FUNCIONES

- **Control y temporización:** organiza las operaciones conforme al protocolo.
- **Comunicación con CPU:** reconoce direcciones, recibe órdenes, intercambia datos y comunica estado.
- **Comunicación con dispositivo:** controla sus señales y recibe respuestas.
- **Almacenamiento intermedio:** desacopla velocidades y tamaños de transferencia.
- **Detección de errores:** indica condiciones anómalas mediante estado o interrupciones.

> [!example] EJEMPLO
> Para recibir un carácter de un teclado, el controlador detecta la llegada de datos, los guarda en su búfer y activa un indicador de disponibilidad. La CPU puede leer el estado y, si el indicador está activo, leer el registro de datos. En un dispositivo con interrupciones, el controlador puede avisar sin que se consulte continuamente el estado.

## DIRECCIONAMIENTO DE E/S

### E/S MAPEADA EN MEMORIA (MMIO)

Los registros del controlador ocupan direcciones del espacio de memoria. Una instrucción de carga o almacenamiento dirigida a esa región llega al controlador, no a una celda de RAM ordinaria.

### E/S AISLADA

El procesador dispone de un espacio de direcciones de puertos separado y de instrucciones o señales específicas de E/S. En ambos modelos hay que identificar dispositivo, registro y dirección de transferencia.

> [!note] NOTA
> Leer un registro de dispositivo puede tener efectos secundarios (por ejemplo, retirar un dato de una cola); por eso no debe tratarse necesariamente como memoria RAM cacheable. El driver software conoce el protocolo, mientras el controlador hardware lo ejecuta.

## COMPARACIÓN DE ESPACIOS DE DIRECCIONES

| ASPECTO       | MAPEADA EN MEMORIA                          | AISLADA                                     |
|:------------- |:------------------------------------------- |:------------------------------------------- |
| Instrucciones | Reutiliza cargas y almacenamientos          | Instrucciones específicas de E/S            |
| Direcciones   | Comparte el espacio con memoria             | Espacio separado para puertos               |
| Señales       | Se puede reutilizar el protocolo de memoria | Puede requerir señales diferenciadas        |
| Codificación  | Puede requerir direcciones más largas       | Puede usar direcciones de puerto más cortas |

Con MMIO se puede utilizar el repertorio de acceso a memoria, aunque las operaciones válidas sobre los registros dependen del dispositivo. En una ISA que opera directamente sobre operandos de memoria, ciertas operaciones pueden evitar una transferencia explícita previa a un registro general. El coste es reservar rangos del espacio de direcciones para E/S. En el caso de decodificación parcial, utilizar bits altos para identificar E/S también puede restringir el rango disponible para RAM. Con E/S aislada se mantiene separado ese espacio, pero se requiere soporte específico de ISA y hardware.

## MÉTODOS DE TRANSFERENCIA

La CPU puede supervisar continuamente el dispositivo, atenderlo mediante interrupciones o delegar transferencias de bloques en un controlador DMA o procesador de E/S. La elección depende del tamaño de los datos, frecuencia de eventos, latencia y coste de hardware.
