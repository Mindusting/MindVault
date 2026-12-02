---
aliases: [Digital counters, Ripple counter, Synchronous counter]
author: Mindusting
corrected: false
creationDate: 2026-12-01 08:38:08
headerFile: false
modificationDate: 2026-12-02 04:27:00
rating: 
tags: [Binary, DigitalLogic]
---

# CONTADORES DIGITALES

> [!seealso]- MIRA TAMBIÉN
> - [Biestables](flip_flops.md)
> - [Máquinas de estados finitos](finite_state_machines.md)
> - [Diseño y cronogramas de contadores](counter_timing.md)

> [!important] CONCEPTOS IMPORTANTES
> - Un contador recorre una secuencia de estados con cada evento de reloj.
> - El módulo es el número de estados de su secuencia de cuenta.
> - Los contadores síncronos comparten reloj; en los asíncronos los cambios se propagan entre etapas.

## DEFINICIÓN

Un **contador** es un circuito secuencial que recorre una secuencia de estados predeterminada. Se utiliza para contar eventos, dividir frecuencias, generar direcciones o controlar otras operaciones digitales.

- **Ascendente:** incrementa su valor.
- **Descendente:** decrementa su valor.
- **Reversible:** permite seleccionar el sentido de cuenta.

> [!abstract] CONTADOR BINARIO NATURAL
> 
> $$Q_{t+1}=(Q_t+1)\bmod 2^n$$
> 
> Un contador de $n$ bits dispone de $2^n$ estados y vuelve a cero después del máximo si recorre todo el rango.

## CONTADOR ASÍNCRONO

En un contador asíncrono (*ripple counter*), solo el primer biestable recibe el reloj externo. Los siguientes reciben como reloj una salida de la etapa anterior. Se pueden usar biestables T con T=1 o JK con J=K=1.

Para un contador ascendente de dos bits con biestables de flanco descendente y Q0 conectado al reloj de la segunda etapa:

```text
CLK --> [T=1, FF0] --Q0--> [T=1, FF1] --Q1
```

| FLANCOS EXTERNOS | Q1 Q0 (ESTABLE) |
| ----------------:|:---------------:|
|                0 |       00        |
|                1 |       01        |
|                2 |       10        |
|                3 |       11        |
|                4 |       00        |

El bit Q0 alterna en cada flanco y Q1 en cada flanco descendente de Q0. Los cambios no llegan a la vez: al pasar de `01` a `10` puede aparecer temporalmente `00`. El retardo acumulado limita la frecuencia y puede afectar a los circuitos que decodifican las salidas.

## CONTADOR SÍNCRONO

En un contador síncrono todos los biestables reciben el mismo reloj. La lógica combinacional decide qué bits deben alternar. Para un contador ascendente de tres bits, implementado con T:

$$T_0=1$$

$$T_1=Q_0$$

$$T_2=Q_1Q_0$$

Un bit alterna si todos los bits menos significativos son 1 antes del flanco. En general $T_i=\prod_{j=0}^{i-1}Q_j$ para $i>0$ (producto lógico).

> [!example] EJEMPLO
> Estado anterior `011`. T0, T1 y T2 valen 1, por lo que los tres bits alternan en el flanco y el siguiente estado es `100`.

## MÓDULO Y CONTADORES DECIMALES

Un contador de módulo $M$ recorre $M$ estados. La cantidad mínima de biestables para codificación binaria es:

$$n=\lceil\log_2 M\rceil$$

Un contador decimal o BCD de módulo 10 utiliza cuatro biestables y recorre `0000` hasta `1001`. Después vuelve a `0000`. Los códigos 10 a 15 no forman parte de la secuencia normal. Se puede diseñar una transición síncrona de 9 a 0 o detectar 10 y aplicar un borrado asíncrono, respetando los requisitos temporales.

## DIVISIÓN DE FRECUENCIA

En un contador binario de módulo $2^n$, cada bit divide la frecuencia a la mitad con respecto al anterior:

$$f_{Q_i}=\frac{f_{CLK}}{2^{i+1}}$$

Si el reloj es de 1 MHz, Q0 oscila a 500 kHz, Q1 a 250 kHz y Q2 a 125 kHz, en régimen normal. En un contador de módulo arbitrario puede generarse un pulso cada M eventos, pero no necesariamente una onda cuadrada de ciclo de trabajo del 50 %.

## EJERCICIOS

1. ¿Cuántos biestables necesita un contador de módulo 12?
2. ¿Cuál es la frecuencia de Q3 si el reloj de un contador binario natural es de 16 MHz?
3. Escribe la secuencia de un contador descendente de 3 bits desde `010`, incluyendo el retorno desde cero.
