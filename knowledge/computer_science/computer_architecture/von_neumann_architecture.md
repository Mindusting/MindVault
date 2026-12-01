---
aliases: [Von Neumann architecture]
author: Mindusting
corrected: false
creationDate: 2026-12-01 08:38:10
headerFile: false
modificationDate: 2026-12-01 09:00:50
rating: 
tags: [ComputerArchitecture]
---

# ARQUITECTURA DE VON NEUMANN

> [!seealso]- MIRA TAMBIÉN
> - [Componentes de la CPU](cpu_components.md)
> - [Ciclo de instrucción](instruction_cycle.md)
> - [Buses](buses.md)

> [!important] CONCEPTOS IMPORTANTES
> - Las instrucciones y los datos comparten un espacio de memoria en el modelo clásico.
> - Las posiciones de memoria se identifican mediante direcciones.
> - La ejecución es normalmente secuencial, pero las instrucciones de salto pueden modificarla.

## DEFINICIÓN

La **arquitectura de Von Neumann** es un modelo de computador de programa almacenado en el que las instrucciones y los datos residen en una memoria común. La CPU obtiene instrucciones de esa memoria, las interpreta y genera señales de control para operar con los datos.

```text
+-----------------+        +------------------+
| CPU             |<------>| Memoria principal|
| Control         |        | Instrucciones    |
| ALU / registros |        | Datos            |
+--------+--------+        +------------------+
         |
         v
+-----------------+
| Módulos de E/S  |
+-----------------+
```

## PROGRAMA CABLEADO Y PROGRAMA ALMACENADO

Un **programa cableado** implementa directamente una secuencia o función mediante conexiones físicas. Cambiar la tarea puede exigir modificar el circuito. Una unidad aritmético-lógica de propósito general, en cambio, puede realizar distintas operaciones según las señales de control que recibe.

Si se guardan instrucciones codificadas en memoria, la unidad de control puede interpretar cada código y generar las señales correspondientes. Cambiar el programa significa sustituir los códigos de instrucciones, no necesariamente reconstruir el circuito.

## PRINCIPIOS FUNDAMENTALES

- La memoria almacena patrones de bits; su interpretación como dato o instrucción depende del uso que se haga de ellos.
- Cada posición direccionable tiene una dirección. La CPU utiliza esa dirección para acceder a la información.
- El contador de programa indica dónde se obtiene la próxima instrucción en el modelo de ejecución secuencial.
- Los saltos condicionales e incondicionales permiten cambiar el flujo.

> [!example] EJEMPLO
> Una memoria contiene `00000101`. Ese patrón puede representar el entero 5 o un código de instrucción, dependiendo del contexto y del repertorio de instrucciones. La memoria no tiene por qué distinguirlos.

## CUELLO DE BOTELLA

La CPU necesita intercambiar información con la memoria tanto para obtener instrucciones como para leer y escribir datos. Cuando esas transferencias comparten un recurso de capacidad limitada, pueden competir entre sí. Este límite se denomina **cuello de botella de Von Neumann**.

La arquitectura Harvard clásica utiliza memorias y caminos separados para instrucciones y datos. Muchos computadores modernos conservan un espacio de memoria común visible para el programa, pero emplean cachés de instrucciones y datos separadas para mejorar el rendimiento. No debe confundirse la arquitectura visible con todos los detalles de su organización interna.

## EJERCICIOS

1. ¿Por qué una máquina de programa almacenado puede cambiar de tarea sin modificar sus conexiones físicas?
2. ¿Qué ocurre con la ejecución secuencial al ejecutar un salto?
