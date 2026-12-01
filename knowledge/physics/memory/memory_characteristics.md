---
aliases: ["Características de los dispositivos de memoria"]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-01 07:07:12
rating:
tags: [Memory]
---

# CARACTERÍSTICAS DE LOS DISPOSITIVOS DE MEMORIA

> [!seealso]- MIRA TAMBIÉN
> - [Fundamentos físicos de las memorias](memory.md)
> - [Bits y bytes](../../computer_science/binary/fundamentals/bits_and_bytes.md)
> - [Lógica secuencial](../../computer_science/binary/components/sequential_logic.md)
> - [Memoria dinámica de acceso aleatorio (DRAM)](dram.md)
> - [Memoria flash](flash_memory.md)
> - [Discos duros magnéticos (HDD)](hard_disk_drives.md)
> - [Memoria de núcleos de ferrita](magnetic_core_memory.md)

> [!important] CONCEPTOS IMPORTANTES
> - Un bit es una unidad de información; una celda es su soporte físico.
> - Un medio de almacenamiento necesita estados distinguibles, escritura y lectura.
> - Volatilidad, acceso aleatorio, refresco y lectura destructiva son propiedades diferentes.
> - No volátil no significa que la información dure para siempre.

## DEFINICIÓN

Un **dispositivo de memoria** almacena información de modo que pueda recuperarse posteriormente. En los sistemas digitales, la información se representa mediante bits. El **punto de memoria** o **celda** es la unidad física que permite representar un estado, por ejemplo, mediante una tensión, una carga eléctrica o una orientación de magnetización.

La información abstracta `0` o `1` no posee una forma física universal. Se asigna un valor lógico a cada estado medible de un soporte, según la codificación utilizada.

## REQUISITOS DE UN MEDIO DE ALMACENAMIENTO

Para que un sistema sirva como memoria es necesario disponer de:

- **Medio de soporte:** elemento físico con al menos dos estados distinguibles y suficientemente estables durante el intervalo de uso.
- **Transductor o circuito de escritura:** transforma una señal de control en energía capaz de modificar el estado de la celda.
- **Circuito de lectura:** detecta el estado físico y lo convierte en una señal interpretable.
- **Mecanismo de direccionamiento:** permite seleccionar la celda o conjunto de celdas que se desea consultar o modificar.

```mermaid
flowchart LR
    A[Dato y direccion] --> B[Escritura]
    B --> C[Estado fisico de la celda]
    C --> D[Lectura y deteccion]
    D --> E[Dato recuperado]
```

La escritura requiere energía. La lectura necesita una señal con contraste suficiente para distinguir los estados aun en presencia de ruido. Una celda real no tiene que permanecer exactamente en dos valores físicos: basta con que sus estados se agrupen en regiones distinguibles mediante umbrales de lectura.

## CAPACIDAD DE INFORMACIÓN

Si un elemento posee $M$ estados distinguibles y equiparables, su capacidad máxima de representación es $\log_2 M$ bits por símbolo. Para almacenar exactamente $b$ bits por celda mediante una codificación fija se requieren al menos $2^b$ estados.

> [!example] EJEMPLO
> Una celda de dos estados representa un bit. Una celda con cuatro niveles de tensión distinguibles puede representar dos bits (`00`, `01`, `10`, `11`). Ocho estados permiten representar tres bits. Al aumentar el número de estados dentro de un mismo intervalo de tensión, disminuye generalmente el margen disponible para distinguir niveles vecinos.

## CLASIFICACIÓN SEGÚN RETENCIÓN

### MEMORIA VOLÁTIL

Necesita alimentación para conservar los datos. Cuando se corta la alimentación durante un tiempo suficiente, los estados que representan la información se pierden. La DRAM y la SRAM convencionales son volátiles.

### MEMORIA NO VOLÁTIL

Conserva datos sin alimentación durante un periodo de retención especificado. Los discos magnéticos, la memoria flash y la MRAM son ejemplos. El tiempo de retención no es infinito: puede estar limitado por fugas, degradación, temperatura o estabilidad magnética.

### MEMORIA CON REFRESCO

Sus estados se deterioran progresivamente durante el funcionamiento, por lo que se requiere restaurarlos de forma periódica. Una celda DRAM pierde carga incluso si el chip sigue alimentado; el controlador ejecuta operaciones de refresco.

### MEMORIA DE LECTURA DESTRUCTIVA

La propia operación de lectura puede modificar o destruir el estado almacenado. Se restaura el valor después de detectarlo. La DRAM convencional y la memoria de núcleos de ferrita son ejemplos. Una memoria puede ser no volátil y tener lectura destructiva, como la de ferrita. Son propiedades independientes.

## ACCESO A LA INFORMACIÓN

- **Secuencial:** los datos se recorren en un orden; para acceder a una posición lejana puede ser necesario desplazar el soporte a través de posiciones intermedias. Una cinta magnética es un ejemplo.
- **Directo:** se puede llegar a un bloque sin recorrer lógicamente todos los anteriores, aunque el tiempo dependa de la posición física. Un HDD permite este tipo de acceso.
- **Aleatorio:** se puede seleccionar una dirección sin leer previamente las demás. En una RAM electrónica, filas y columnas se seleccionan eléctricamente; el tiempo real también depende del estado de bancos y circuitos.

En almacenamiento magnético móvil, el transductor o el medio se desplaza para alcanzar el dato. Esto no es lo mismo que una **memoria dinámica** en el sentido de DRAM (que requiere refresco).

## JERARQUÍA DE MEMORIA

En la arquitectura de programa almacenado, los datos e instrucciones residen en memoria accesible por el procesador. Los sistemas reales combinan tecnologías para equilibrar latencia, capacidad, coste y consumo.

| NIVEL | EJEMPLO | FINALIDAD |
|:--|:--|:--|
| Registros | Circuitos secuenciales | Datos de uso inmediato de la CPU |
| Caché | SRAM | Acceso rápido a datos e instrucciones frecuentes |
| Memoria principal | DRAM | Datos e instrucciones de trabajo |
| Almacenamiento secundario | SSD, HDD | Persistencia de archivos y programas |
| Archivo | Cinta magnética | Retención de grandes conjuntos de datos |

Un SSD puede contener DRAM como memoria auxiliar y flash como almacenamiento persistente. El término RAM describe principalmente una forma de acceso, no garantiza volatilidad.

## MAGNITUDES DE COMPARACIÓN

- **Capacidad:** cantidad de bits o bytes que se pueden almacenar.
- **Latencia:** tiempo entre solicitar una operación y comenzar a obtener su resultado.
- **Tasa de transferencia:** cantidad de información transferida por unidad de tiempo.
- **Retención:** tiempo durante el cual se conserva la información en condiciones dadas.
- **Resistencia a ciclos:** número de operaciones de escritura o borrado que soporta el medio según sus condiciones de uso.
- **Densidad:** cantidad de información por área o volumen.

> [!example] EJEMPLO
> Una memoria de $2^{20}$ celdas de un bit almacena 1048576 bits, equivalentes a 131072 bytes o 128 KiB. No se debe confundir un megabit con un megabyte ni los prefijos decimales (MB) con los binarios (MiB).

## TABLA COMPARATIVA DE MECANISMOS FÍSICOS

| TECNOLOGÍA | ESTADO ALMACENADO | VOLÁTIL | REFRESCO PERIÓDICO | LECTURA DESTRUCTIVA |
|:--|:--|:--:|:--:|:--:|
| HDD | Magnetización del medio | No | No | No |
| Núcleo de ferrita clásico | Magnetización del núcleo | No | No | Sí |
| DRAM | Carga de condensador | Sí | Sí | Sí (restauración interna) |
| SRAM | Estado de circuito biestable | Sí | No | Normalmente no |
| Flash | Carga atrapada y tensión umbral | No | No en el sentido de DRAM | Normalmente no |
| MRAM | Magnetización relativa | No | No | Normalmente no |

La clasificación se refiere a celdas típicas, no a todas las arquitecturas posibles. Los controladores pueden realizar operaciones internas de restauración, corrección de errores o mantenimiento que no son visibles para el programa que lee los datos.
