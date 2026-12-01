---
aliases: [Shift register, SISO, SIPO, PISO, PIPO]
author: Mindusting
corrected: false
creationDate: 2026-12-01 08:38:08
headerFile: false
modificationDate: 2026-12-01 09:20:40
rating: 
tags: [Binary, DigitalLogic]
---

# REGISTROS Y REGISTROS DE DESPLAZAMIENTO

> [!seealso]- MIRA TAMBIÉN
> - [Biestables](flip_flops.md)
> - [Desplazadores](shifters.md)
> - [Circuitos secuenciales](sequential_logic.md)

> [!important] CONCEPTOS IMPORTANTES
> - Un registro de n bits almacena una palabra de n bits.
> - Un registro de desplazamiento transfiere bits entre etapas en cada flanco.
> - La entrada y salida de datos pueden ser en serie o en paralelo.

## DEFINICIÓN

Un **registro** es un conjunto de biestables que almacena una palabra binaria. Un **registro de desplazamiento** permite que el dato almacenado en cada etapa se transfiera a la siguiente al recibir un evento de reloj. Todos los biestables pueden compartir el reloj, pero cada uno captura el estado anterior de su vecino.

## DESPLAZAMIENTO A LA DERECHA

Para un registro de cuatro bits con entrada serie SI, el bit más significativo recibe SI, el bit menos significativo sale por SO y los demás capturan el valor anterior del vecino de la izquierda.

```text
SI --> [D Q3] --> [D Q2] --> [D Q1] --> [D Q0] --> SO
          ^          ^          ^          ^
CLK ------+----------+----------+----------+
```

> [!abstract] ESTADO SIGUIENTE
> 
> $$Q_3'=SI$$
> 
> $$Q_2'=Q_3$$
> 
> $$Q_1'=Q_2$$
> 
> $$Q_0'=Q_1$$

La prima indica el estado después del flanco; las variables sin prima corresponden a los estados anteriores.

> [!example] EJEMPLO
> Registro inicial `0000`. Entran en serie los bits `1, 0, 1, 1`.
> 
> | FLANCO | SI  | Q3 Q2 Q1 Q0 |
> | ------:|:---:|:-----------:|
> |      0 |  -  |    0000     |
> |      1 |  1  |    1000     |
> |      2 |  0  |    0100     |
> |      3 |  1  |    1010     |
> |      4 |  1  |    1101     |
> 
> El primer bit introducido termina en Q0; por eso el orden de llegada importa.

## FORMAS DE ENTRADA Y SALIDA

| TIPO | ENTRADA  | SALIDA   | UTILIDAD                                  |
|:---- |:-------- |:-------- |:----------------------------------------- |
| SISO | Serie    | Serie    | Retardar secuencias de bits               |
| SIPO | Serie    | Paralelo | Convertir un flujo en una palabra         |
| PISO | Paralelo | Serie    | Serializar una palabra                    |
| PIPO | Paralelo | Paralelo | Almacenar o transferir palabras completas |

Un registro SIPO de ocho bits puede formar una palabra a partir de ocho flancos. Uno PISO carga una palabra en paralelo y la entrega bit a bit. Un PIPO básico puede limitarse a almacenamiento paralelo sin capacidad de desplazamiento.

## REGISTRO UNIVERSAL

Un registro universal puede mantener, desplazar a izquierda, desplazar a derecha y cargar en paralelo. Los multiplexores delante de cada entrada D seleccionan cuál de estos valores capturar.

| SELECTOR (EJEMPLO) | OPERACIÓN                |
|:------------------:|:------------------------ |
|         00         | Mantener                 |
|         01         | Desplazar a la derecha   |
|         10         | Desplazar a la izquierda |
|         11         | Cargar en paralelo       |

## OPERACIONES ARITMÉTICAS

Un desplazamiento lógico a la izquierda con entrada de ceros multiplica un entero sin signo por 2 si el resultado cabe en el registro; si se descartan bits, se conserva el resultado módulo $2^n$. Un desplazamiento lógico a la derecha divide un entero sin signo entre 2 descartando el resto. Para enteros con signo hay que distinguir el desplazamiento lógico del aritmético.

> [!note] NOTA
> Un desplazador combinacional calcula el resultado a partir de sus entradas sin conservar estado. Un registro de desplazamiento guarda el valor y lo actualiza en cada flanco.

## EJERCICIOS

1. Un SIPO de 8 bits recibe un bit por ciclo. ¿Cuántos ciclos requiere para cargar una palabra?
2. Desplaza `1010` a la derecha dos veces, introduciendo ceros.
3. Explica cómo un MUX puede permitir la carga paralela de un registro que normalmente desplaza sus bits.
