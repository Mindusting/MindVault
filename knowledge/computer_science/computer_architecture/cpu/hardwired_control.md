---
aliases: [Hardwired control unit]
author: Mindusting
corrected: false
creationDate: 2026-12-01 10:35:01
headerFile: false
modificationDate: 2026-12-01 11:58:38
rating: 
tags: [ComputerArchitecture]
---

# UNIDAD DE CONTROL CABLEADA

> [!seealso]- MIRA TAMBIÉN
> - [Ruta de datos](datapath.md)
> - [Diseño del procesador](processor_design.md)
> - [Microprogramación](microprogramming/microprogramming.md)
> - [Máquinas de estados](../../binary/components/finite_state_machines.md)

> [!important] CONCEPTOS IMPORTANTES
> - La unidad de control puede representarse como una máquina de estados.
> - El opcode, el estado actual y las condiciones determinan señales y estado siguiente.
> - La realización cableada usa lógica combinacional y secuencial; la microprogramada almacena palabras de control.

## DEFINICIÓN

Una **unidad de control** coordina la búsqueda, decodificación y ejecución de instrucciones. En una realización cableada, las señales se obtienen mediante circuitos lógicos construidos para el repertorio, en lugar de leer una secuencia de microinstrucciones de una memoria de control.

## ESTRUCTURA

Se puede describir con tres bloques: registro de estado actual, lógica de cálculo de salidas y lógica de estado siguiente.

```mermaid
flowchart TD
    I[Opcode y condiciones] --> N[Logica de estado siguiente]
    I --> O[Logica de salidas]
    Q[Registro de estado] --> N
    Q --> O
    N --> Q
    O --> D[Ruta de datos]
    D --> I
```

El estado siguiente se calcula con el estado presente y las entradas; el registro de estado lo captura con el reloj. En una máquina de Moore las salidas dependen del estado; en una de Mealy pueden depender también de entradas. El diseño debe evitar que señales transitorias provoquen escrituras incorrectas.

## EJEMPLO DE ESTADOS

Procesador ficticio de una palabra por instrucción, memoria de lectura en un ciclo, registros MAR, MDR, IR, PC y acumulador ACC. Se dispone de una ALU para incrementar PC y sumar al acumulador. Instrucciones LOAD, ADD y HALT con dirección directa.

| ESTADO | MICROOPERACIÓN                | SIGUIENTE                     |
|:------ |:----------------------------- |:----------------------------- |
| F0     | `MAR <- PC`                   | F1                            |
| F1     | `MDR <- M[MAR]`, `PC <- PC+1` | F2                            |
| F2     | `IR <- MDR`                   | D                             |
| D      | Decodificar opcode            | L0 para LOAD/ADD, H para HALT |
| L0     | `MAR <- IR.direccion`         | L1                            |
| L1     | `MDR <- M[MAR]`               | L2 para LOAD, A2 para ADD     |
| L2     | `ACC <- MDR`                  | F0                            |
| A2     | `ACC <- ACC+MDR`              | F0                            |
| H      | Sin escrituras, parada        | H                             |

En F1 la lectura de memoria y el incremento de PC son independientes en este modelo. Si la implementación comparte un recurso necesario entre ambas, se deben separar. Si la memoria requiere espera variable, F1 y L1 necesitan contemplar una señal de disponibilidad.

## ECUACIONES DE CONTROL

Si los estados se codifican con señales de una sola activación (*one-hot*), la habilitación de escritura del acumulador podría ser:

$$ACC_{we}=L2\lor A2$$

La selección de función de ALU en A2 será suma y en F1 será incremento de PC. Las señales restantes se obtienen a partir de las microoperaciones de cada estado. La unidad de control no necesita conocer el valor numérico de los datos, salvo las condiciones que afectan al flujo (cero, error, etc.).

## COMPARACIÓN CON CONTROL MICROPROGRAMADO

El control cableado puede generar las señales con pocos niveles lógicos y no requiere una lectura de memoria de control por cada paso. Para repertorios complejos, diseñar, verificar o modificar las ecuaciones puede ser difícil. El control microprogramado organiza las secuencias como palabras almacenadas y facilita estructurarlas; añade memoria y lógica de secuenciamiento. Las CPU reales pueden combinar ambos enfoques.
