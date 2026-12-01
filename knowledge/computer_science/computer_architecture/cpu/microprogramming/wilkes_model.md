---
aliases: [Wilkes microprogrammed control model]
author: Mindusting
corrected: false
creationDate: 2026-12-01 10:35:01
headerFile: false
modificationDate: 2026-12-02 12:05:16
rating: 
tags: [ComputerArchitecture]
---

# MODELO DE WILKES

> [!seealso]- MIRA TAMBIÉN
> - [Microprogramación](microprogramming.md)
> - [Microinstrucciones](microinstructions.md)
> - [Memoria de núcleos de ferrita](../../../../physics/memory/magnetic_core_memory.md)

> [!important] CONCEPTOS IMPORTANTES
> - El modelo de Wilkes representa las secuencias de control mediante matrices.
> - La matriz C genera microórdenes y la matriz S determina la secuencia siguiente.
> - La decodificación de dirección selecciona una fila de microinstrucción.

## DEFINICIÓN

El **modelo de Wilkes** es un modelo histórico de unidad de control microprogramada. Su idea central consiste en representar cada instrucción máquina como una sucesión de microórdenes que controlan transferencias y operaciones dentro de la ruta de datos. En lugar de construir una lógica cableada completamente distinta para cada secuencia, se selecciona una fila que contiene información de control y de secuenciamiento.

En la descripción clásica se utilizan matrices cableadas basadas en elementos de ferrita y conexiones de selección. Se trata de un modelo de organización histórica; una implementación actual puede utilizar circuitos integrados para reproducir la misma idea lógica.

## ELEMENTOS DEL MODELO

- **MAR de microcontrol:** registro de n bits que selecciona la dirección de la microinstrucción.
- **Decodificador:** convierte la microdirección en la selección de una de hasta $2^n$ filas.
- **Matriz C:** cada columna corresponde a una microorden de la ruta de datos.
- **Matriz S:** columnas que representan la información de la microdirección siguiente.
- **Señales de condición:** permiten alterar el camino de secuencia en función del estado de la unidad de procesamiento.

```text
                  matriz C           matriz S
MAR -> DEC ---> +-----------+----------------+
        fila 0  | 0 1 0 1   | siguiente      |
        fila 1  | 1 0 0 0   | siguiente      |
        ...     +-----------+----------------+
                      |              |
                 microordenes    condiciones / retorno
                      v              v
                 ruta de datos      MAR
```

El diagrama es una representación funcional, no un esquema eléctrico de la matriz original. Las condiciones intervienen en el camino de selección de la secuencia.

## DIMENSIONAMIENTO

Si existen n bits de microdirección, la capacidad máxima de selección es $2^n$ microinstrucciones. Si la matriz C tiene c columnas y S tiene s columnas, cada fila contiene conceptualmente $c+s$ bits de información.

> [!example] EJEMPLO
> Con 5 bits de dirección, 12 microórdenes directas y un campo siguiente de 5 bits:
> - Hasta 32 microinstrucciones.
> - Ancho por fila: 17 bits.
> - Capacidad de la matriz completa: $32\times17=544$ bits, sin contar lógica de condición adicional.

## GENERACIÓN DE CONTROL

Cada columna de C puede activar directamente un punto de control, con correspondencia uno a uno. Por eso esta organización se relaciona con la microprogramación horizontal. Una fila puede activar varias microórdenes simultáneas; deben ser compatibles con los caminos y recursos de datos.

La matriz S permite que dos filas consecutivas en ejecución no sean consecutivas físicamente en la memoria. Una condición puede seleccionar otra microdirección. Esta flexibilidad tiene como contrapartida almacenar información de secuencia.

## IMPORTANCIA

El modelo separa el significado arquitectónico de la instrucción y la implementación de sus pasos internos. Los materiales y circuitos utilizados han cambiado, pero las ideas de memoria de control, generación de señales y cálculo del siguiente estado siguen siendo útiles para entender las unidades microprogramadas.

## TECNOLOGÍA Y CONDICIONES

Los elementos de ferrita se utilizaron como parte de las técnicas de almacenamiento y selección disponibles en la época, que permitían construir matrices de palabras de control. En la organización descrita, las señales de condición intervienen entre la generación de control C y la selección de secuencia S. No es necesario decodificar las columnas de C cuando existe correspondencia directa con las microórdenes. Las filas representan microinstrucciones, no necesariamente instrucciones máquina completas.
