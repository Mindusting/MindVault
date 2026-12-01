---
aliases: [Horizontal and vertical microprogramming]
author: Mindusting
corrected: false
creationDate: 2026-12-01 10:35:01
headerFile: false
modificationDate: 2026-12-02 12:00:59
rating: 
tags: [ComputerArchitecture]
---

# FORMATOS DE MICROINSTRUCCIÓN

> [!seealso]- MIRA TAMBIÉN
> - [Microinstrucciones](microinstructions.md)
> - [Secuenciamiento](microsequencing.md)

> [!important] CONCEPTOS IMPORTANTES
> - En formato horizontal se representan señales directamente.
> - El formato vertical codifica grupos de alternativas y necesita decodificación.
> - Una microinstrucción monofásica activa acciones compatibles a la vez; una polifásica las distribuye en subciclos.

## CAMPOS DE UNA MICROINSTRUCCIÓN

Una microinstrucción puede contener un **campo de control**, dividido en subcampos que gobiernan operandos, operadores y caminos de datos, y un **campo de secuenciamiento**, con dirección o información de salto. No todos los diseños incluyen ambos campos en todas las palabras.

## MICROPROGRAMACIÓN HORIZONTAL

Cada microorden tiene un bit propio. Activar un bit genera la señal correspondiente sin necesitar decodificar un grupo de alternativas. Se pueden activar muchas señales en paralelo, siempre que no exista incompatibilidad entre recursos.

```text
| R0out | R1out | R2in | ADD | SUB | MemRead | ... |
|   1   |   0   |  1   |  0  |  0  |    0    | ... |
```

Este ejemplo permite una transferencia de R0 a R2 si el camino existe. No sería válido activar R0out y R1out a la vez sobre un bus único, aunque el formato lo permita codificar.

Ventajas: generación directa y paralelismo flexible. Inconvenientes: palabras anchas y muchos patrones inútiles o incompatibles.

## MICROPROGRAMACIÓN VERTICAL

Las microórdenes se codifican. Un campo selecciona una opción de un grupo y un decodificador genera la señal física. Por ejemplo, tres bits pueden seleccionar una de ocho opciones. Se reduce el ancho de palabra, pero las opciones del mismo grupo no pueden seleccionarse simultáneamente.

> [!example] EJEMPLO
> Cuatro fuentes posibles para un bus único, más la opción de no habilitar ninguna, requieren cuatro bits en representación directa (todos a cero representan inactividad) o un campo de 3 bits codificado (cuatro fuentes y una opción de inactividad).
> 
> | CÓDIGO | FUENTE  |
> |:------ |:------- |
> | `000`  | Ninguna |
> | `001`  | R0      |
> | `010`  | R1      |
> | `011`  | R2      |
> | `100`  | R3      |
> 
> Los demás códigos se reservan. La salida del decodificador solo habilita la fuente seleccionada.

## FORMATOS MIXTOS

Los diseños reales pueden agrupar señales incompatibles en campos codificados y conservar independientes las señales que se requieren en paralelo. Se busca equilibrio entre ancho de palabra, cantidad de microinstrucciones, tiempo de decodificación y flexibilidad.

| PROPIEDAD                | HORIZONTAL                          | VERTICAL                 |
|:------------------------ |:----------------------------------- |:------------------------ |
| Codificación             | Directa                             | Campos codificados       |
| Palabra                  | Más ancha                           | Más estrecha             |
| Paralelismo potencial    | Alto                                | Limitado por grupos      |
| Lógica de decodificación | Menor                               | Mayor                    |
| Memoria de control       | Puede requerir más bits por palabra | Puede requerir más pasos |

Una palabra vertical más corta no garantiza que el microprograma completo ocupe menos bits: puede necesitar más microinstrucciones.

## MICROINSTRUCCIONES MONOFÁSICAS Y POLIFÁSICAS

- **Monofásicas:** las microoperaciones descritas se pueden activar simultáneamente durante un período.
- **Polifásicas:** se distribuyen en subperíodos consecutivos, utilizando un generador de subciclos o contador de fases.

> [!example] EJEMPLO
> Si primero se debe cargar MAR y luego utilizar su nueva dirección para leer memoria, dos acciones dependen temporalmente entre sí. Pueden expresarse como dos microinstrucciones o, en un diseño polifásico, como fases consecutivas de una misma microinstrucción. Activarlas sin respetar los tiempos podría leer la dirección antigua.

## CAPACIDAD DE MEMORIA DE CONTROL

> [!abstract] CAPACIDAD
> 
> $$C=N\times m\ \mathrm{bits}$$
> 
> donde N es el número de palabras de control y m su ancho total, incluyendo los campos de secuencia que se almacenan.

> [!example] EJEMPLO
> 128 palabras de 40 bits requieren 5120 bits (640 bytes). Si se reduce el ancho a 24 bits pero aumenta la profundidad a 256 palabras, se requieren 6144 bits (768 bytes). Aunque cada palabra sea más corta, el total aumenta.
