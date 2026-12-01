---
aliases: [Microinstruction, control store]
author: Mindusting
corrected: false
creationDate: 2026-12-01 10:35:01
headerFile: false
modificationDate: 2026-12-02 12:01:23
rating: 
tags: [ComputerArchitecture]
---

# MICROINSTRUCCIONES Y UNIDAD DE CONTROL MICROPROGRAMADA

> [!seealso]- MIRA TAMBIÉN
> - [Microprogramación](microprogramming.md)
> - [Secuenciamiento](microsequencing.md)
> - [Ruta de datos](../datapath.md)

> [!important] CONCEPTOS IMPORTANTES
> - Una microorden es una señal lógica de control; una microoperación es la acción que produce.
> - Una microinstrucción reúne microórdenes compatibles y, según el formato, información de secuencia.
> - La memoria de control almacena microprogramas, no los programas de usuario.

## CONCEPTOS BÁSICOS

| TÉRMINO             | DEFINICIÓN                                                                                    |
|:------------------- |:--------------------------------------------------------------------------------------------- |
| Instrucción máquina | Operación definida por la ISA y visible al programa                                           |
| Microoperación      | Acción elemental de la ruta de datos, como una transferencia o suma                           |
| Microorden          | Señal que selecciona o habilita una acción en el hardware                                     |
| Microinstrucción    | Palabra de control que especifica una o varias microórdenes y, si procede, el secuenciamiento |
| Microprograma       | Secuencia de microinstrucciones que implementa una tarea de control                           |
| Microcódigo         | Contenido codificado de los microprogramas                                                    |

> [!example] EJEMPLO
> Una instrucción `LOAD R0,[20]` puede requerir `MAR <- 20`, `MDR <- M[MAR]` y `R0 <- MDR`. Cada paso activa señales distintas. Una microinstrucción puede agrupar varias acciones si el hardware permite realizarlas en paralelo.

## ESTRUCTURA DE LA UNIDAD DE CONTROL

```mermaid
flowchart TD
    OP[Opcode de IR] --> S[Secuenciador]
    F[Condiciones de ruta de datos] --> S
    S --> RDC[Registro de direccion RDC]
    RDC --> MC[Memoria de control]
    MC --> RMC[Registro de microinstruccion RMC]
    RMC --> D[Decodificacion de control]
    D --> R[Ruta de datos]
    RMC --> S
    R --> F
```

- **Memoria de control (MC):** almacena las palabras del microprograma. Puede ser ROM o una memoria de control reprogramable, dependiendo del diseño.
- **Registro de dirección de control (RDC, CAR):** contiene la dirección de la microinstrucción que debe leerse. Se parece a un microcontador de programa.
- **Registro de datos de control (RMC, CDR o MIR):** mantiene la microinstrucción leída y proporciona los campos necesarios para generar señales de control y calcular el siguiente paso.
- **Secuenciador:** selecciona la próxima microdirección a partir de la actual, el opcode, el campo de secuencia y las condiciones.

Las denominaciones concretas de los registros pueden variar. El RDC y el RMC no son el PC y el IR de las instrucciones máquina; trabajan en el nivel de microcódigo.

## CICLO DE MICROINSTRUCCIÓN

1. Buscar la palabra de control indicada por RDC.
2. Cargarla en RMC y decodificar los campos que lo requieran.
3. Activar las microórdenes y ejecutar las microoperaciones correspondientes.
4. Calcular la dirección siguiente y actualizar RDC.

Estas fases describen la dependencia lógica; pueden solaparse o distribuirse en subciclos según el diseño. Leer una palabra de control no basta por sí solo si las señales necesitan decodificación, tiempo de estabilización y captura de resultados.

## RELACIÓN CON EL CICLO DE INSTRUCCIÓN

El secuenciador puede iniciar una rutina de búsqueda común, consultar el opcode de IR y seleccionar la dirección inicial del microprograma correspondiente. Al terminar la rutina, retorna a la búsqueda de una nueva instrucción máquina o a otra rutina de control, como atención de una excepción.

## VENTAJAS Y LIMITACIONES

Almacenar las secuencias facilita organizar repertorios complejos y reutilizar rutinas. Si la memoria es reprogramable, puede permitir modificar el microcódigo sin reconstruir todas las puertas de control. Sin embargo, la memoria de control introduce coste de almacenamiento y tiempo de acceso. La posibilidad de cambiar instrucciones sigue limitada por el hardware y la ISA que las decodifica.
