---
aliases: [CAM, shared memory, stack memory]
author: Mindusting
corrected: false
creationDate: 2026-12-01 10:35:01
headerFile: false
modificationDate: 2026-12-01 11:44:13
rating: 
tags: [ComputerArchitecture]
---

# MEMORIAS ASOCIATIVAS, COMPARTIDAS Y PILAS

> [!seealso]- MIRA TAMBIÉN
> - [Unidad de memoria](memory.md)
> - [Arbitraje de bus](../bus_arbitration_and_timing.md)
> - [Registros de desplazamiento](../../binary/components/shift_registers.md)

> [!important] CONCEPTOS IMPORTANTES
> - Una CAM selecciona posiciones por contenido.
> - La memoria compartida requiere coordinar el acceso de varios agentes.
> - Una pila utiliza un orden LIFO.

## MEMORIA ASOCIATIVA (CAM)

Una **Content Addressable Memory** permite buscar una palabra por su contenido o una parte de él. Se carga una clave en un registro argumento, se compara con las palabras almacenadas y se activa un bit de marca por cada coincidencia. Una máscara puede indicar qué bits participan en la comparación.

> [!example] EJEMPLO
> 
> ```text
> Direccion | Contenido | Coincide con 1010
>     0     |   1010    | 1
>     1     |   0110    | 0
>     2     |   1010    | 1
>     3     |   1111    | 0
> ```
> El vector de marcas es `1010` en orden de filas 0 a 3. Un codificador de prioridad puede seleccionar una coincidencia, o se pueden recorrer todas las marcas. El coste aumenta por la lógica de comparación paralela.

## MEMORIA COMPARTIDA

Varios componentes (por ejemplo, dos procesadores) utilizan un mismo espacio de memoria. Si las peticiones requieren un recurso que solo admite un acceso a la vez, un árbitro selecciona cuál se atiende.

- **Rotación de prioridades:** se rota el orden de prioridad después de una concesión según el algoritmo.
- **Menor prioridad al último servido:** el agente atendido pasa al final del orden.

> [!example] EJEMPLO
> Con tres agentes A, B y C que solicitan continuamente acceso, un arbitraje circular puede conceder A, B, C, A, B, C. Se evita que un solicitante de prioridad fija monopolice la memoria. La sincronización de operaciones sobre datos compartidos es un problema adicional al arbitraje físico.

## MEMORIA TIPO PILA

Una **pila** (LIFO, *last in, first out*) entrega primero el último dato introducido. `PUSH` inserta un elemento y `POP` extrae el de la cima. Puede implementarse mediante registros de desplazamiento o mediante una memoria ordinaria y un puntero de pila.

```text
PUSH 3      PUSH 7      POP -> 7
            +---+
+---+       | 7 | cima  +---+
| 3 |       | 3 |       | 3 | cima
+---+       +---+       +---+
```

En una pila de registros con desplazamiento físico, cada inserción mueve los elementos hacia el fondo y cada extracción los acerca a la cima. Esta estructura se vuelve costosa al aumentar la profundidad. Con un puntero, los datos pueden permanecer en su dirección y solo cambia el índice de la cima.

> [!note] NOTA
> En procesadores con pila descendente, el puntero puede disminuir al insertar datos. LIFO define el orden lógico, no la dirección física de crecimiento.
