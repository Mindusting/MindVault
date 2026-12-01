---
aliases: [Semiconductor memory]
author: Mindusting
corrected: false
creationDate: 2026-12-01 10:35:01
headerFile: false
modificationDate: 2026-12-01 11:42:25
rating: 
tags: [ComputerArchitecture]
---

# MEMORIAS DE SEMICONDUCTOR

> [!seealso]- MIRA TAMBIÉN
> - [Unidad de memoria](memory.md)
> - [Bloques de memoria](memory_modules.md)
> - [SRAM](../../../physics/memory/sram.md)
> - [DRAM](../../../physics/memory/dram.md)
> - [Flash](../../../physics/memory/flash_memory.md)

> [!important] CONCEPTOS IMPORTANTES
> - Un circuito integrado de memoria (CIM) contiene celdas, selección y lógica de lectura/escritura.
> - La dirección se puede decodificar como una palabra completa o como fila y columna.
> - ROM, PROM, EPROM, EEPROM y flash se distinguen por cómo se programan y borran.

## DEFINICIÓN

Las memorias de semiconductor almacenan información mediante circuitos integrados. La unidad elemental es una **celda**, que representa normalmente un bit. Un conjunto de celdas seleccionado conjuntamente constituye una palabra. El circuito incluye decodificadores, amplificadores de lectura, líneas de datos y lógica de control.

## INTERFAZ DE UN CIM

```text
 A[n-1:0] ---> +----------------+
 CS ---------> | decodificador  |
 R/W --------> | matriz N x m   | <--> D[m-1:0]
               +----------------+
```

| SEÑAL   | FUNCIÓN                                         |
|:------- |:----------------------------------------------- |
| A       | Dirección de la palabra                         |
| D       | Datos leídos o escritos                         |
| CS o SC | Selección/habilitación del chip                 |
| R/W     | Selección de lectura o escritura                |
| OE / WE | Habilitación de salida / escritura (si existen) |

> [!note] NOTA
> La polaridad depende del circuito. Un nombre como `/CS` indica normalmente señal activa a nivel bajo. En el modelo siguiente se supone CS activo alto y R/W=0 para lectura; no se debe aplicar esta convención a un chip real sin comprobar su documentación.

| CS  | R/W | OPERACIÓN                                  |
|:--- |:--- |:------------------------------------------ |
| 0   | X   | No seleccionado; salida en alta impedancia |
| 1   | 0   | Lectura                                    |
| 1   | 1   | Escritura                                  |

En una lectura se estabiliza la dirección, se habilita el chip y se espera el tiempo de acceso antes de capturar los datos. En escritura se respetan los tiempos de establecimiento y mantenimiento de dirección y datos respecto a la señal de escritura.

## ORGANIZACIÓN INTERNA

### ORGANIZACIÓN 2D (LINEAL O DE PALABRA)

Un decodificador de $n$ entradas activa una de $2^n$ líneas de palabra. Todas las celdas de la palabra seleccionada se conectan a sus correspondientes líneas de bit.

### ORGANIZACIÓN POR COINCIDENCIA (2 1/2 D)

La dirección se divide en campos de fila y columna. Un decodificador selecciona la fila y otro selecciona la columna o grupo de columnas. La matriz puede ser más compacta que una selección lineal con muchas salidas.

> [!example] EJEMPLO
> Para 1024 celdas de un bit, una matriz de 32 filas y 32 columnas utiliza cinco bits para cada campo. Dos decodificadores de 5 a 32 sustituyen, conceptualmente, a uno de 10 a 1024. La selección final se realiza en la intersección correspondiente.

### MULTIPLEXACIÓN DE DIRECCIONES

En algunas DRAM se reutilizan los mismos terminales para presentar primero la dirección de fila y después la de columna. Las señales RAS y CAS identifican las fases en el modelo clásico. Se reduce el número de pines, no la cantidad de información de dirección necesaria.

## TIPOS DE MEMORIAS

| TIPO           | CELDA O MÉTODO                                                       | CONSERVACIÓN          |
|:-------------- |:-------------------------------------------------------------------- |:--------------------- |
| SRAM           | Circuito biestable, típicamente 6 transistores                       | Volátil, sin refresco |
| DRAM           | Condensador y transistor en la celda clásica                         | Volátil, con refresco |
| ROM de máscara | Conexiones definidas en fabricación                                  | No volátil            |
| PROM           | Programable una vez mediante enlaces programables                    | No volátil            |
| EPROM          | Borrable mediante luz ultravioleta                                   | No volátil            |
| EEPROM         | Borrable/programable eléctricamente                                  | No volátil            |
| Flash          | Familia de memoria eléctricamente reprogramable, borrado por bloques | No volátil            |

En la SRAM el estado se mantiene mediante realimentación. En la DRAM la carga eléctrica se pierde gradualmente; la lectura clásica también requiere restaurar la carga. En ROM no se necesita una celda capaz de aceptar una escritura ordinaria en cada ciclo. Los detalles físicos se desarrollan en los enlaces anteriores.

## NOTAS

La palabra RAM significa acceso aleatorio; no significa necesariamente volatilidad. El uso habitual de RAM para designar memorias de lectura-escritura volátiles es una convención de uso, no una definición universal.
