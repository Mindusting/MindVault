---
aliases: [Computer architecture exercises]
author: Mindusting
corrected: false
creationDate: 2026-12-01 08:38:10
headerFile: false
modificationDate: 2026-12-01 08:41:17
rating: 
tags: [ComputerArchitecture]
---

# EJERCICIOS Y SOLUCIONES DE ARQUITECTURA

> [!seealso]- MIRA TAMBIÉN
> - [Arquitectura de computadores](computer_architecture.md)
> - [Ejercicios de diseño digital](../binary/digital_logic_exercises.md)

> [!important] CONCEPTOS IMPORTANTES
> - Distingue ancho de datos y de direcciones.
> - Expresa todas las tasas y tiempos en unidades compatibles.
> - En los ejercicios de CPU se supone un modelo sencillo de programa almacenado.

## FUNCIONES DEL COMPUTADOR

> [!example] EJERCICIO 1
> Clasifica las operaciones siguientes: copiar un archivo de un disco a otro, calcular una media, escribir el resultado en memoria y seleccionar la siguiente instrucción.

> [!success]- SOLUCIÓN
> Copiar implica transferencia y almacenamiento; calcular la media es procesamiento; escribir en memoria es almacenamiento (mediante una transferencia); seleccionar la siguiente instrucción es control. Una operación compleja puede realizar varias funciones.

## REGISTROS Y CICLO DE INSTRUCCIÓN

> [!example] EJERCICIO 2
> Una CPU ficticia tiene `PC=20`. En `Memoria[20]` se encuentra `LOAD R2, [100]`, en `Memoria[21]` se encuentra `JMP 40` y en `Memoria[100]` hay un 7. Las instrucciones ocupan una palabra. Determina PC, IR, MAR, MBR y R2 durante la primera instrucción y el PC después de la segunda.

> [!success]- SOLUCIÓN
> Durante la búsqueda: MAR=20, MBR=Memoria[20], IR=MBR y PC=21. Durante la ejecución: MAR=100, MBR=7 y R2=7. La búsqueda siguiente carga el salto en IR y avanza PC a 22. Su ejecución sustituye PC por 40. El próximo fetch se realiza en la dirección 40, no en la 22.

## CAPACIDAD DIRECCIONABLE

> [!example] EJERCICIO 3
> Un bus de direcciones tiene 20 bits. Calcula la capacidad máxima con direccionamiento por bytes y con direccionamiento por palabras de 32 bits.

> [!success]- SOLUCIÓN
> Hay $2^{20}=1048576$ direcciones. Si cada una identifica un byte, son $2^{20}$ bytes (1 MiB). Si cada una identifica una palabra de 4 bytes, son $4\cdot2^{20}=2^{22}$ bytes (4 MiB). La capacidad es del espacio direccionable; no indica cuánta memoria está físicamente instalada.

## CAUDAL Y CUELLO DE BOTELLA

> [!example] EJERCICIO 4
> Un bus de 48 bits realiza una transferencia cada 100 ns. Un dispositivo produce 10 millones de bits por segundo. Suponiendo que se acumulan 48 bits antes de cada transferencia, calcula el tiempo de acumulación, el caudal ideal del bus y la fracción de tiempo que ocupa el dispositivo si se ignora toda sobrecarga.

> [!success]- SOLUCIÓN
> Tiempo de acumulación: $48/10^7=4.8\times10^{-6}$ s = 4800 ns.
> 
> Caudal del bus: $48/(100\times10^{-9})=480\times10^6$ bits/s = 60 MB/s.
> 
> Ocupación ideal en régimen sostenido: $100/4800\approx0.02083$, es decir, 2.08 %. La transmisión es mucho más rápida que la producción de datos. No hay que sumar necesariamente ambos tiempos a cada período si la preparación y la transmisión pueden solaparse.

> [!example] EJERCICIO 5
> Un bus de 16 bits funciona a 25 MHz. Cada transacción de una palabra tarda 4 ciclos. ¿Cuál es la tasa efectiva ideal sin esperas adicionales?

> [!success]- SOLUCIÓN
> Cada ciclo dura $1/(25\times10^6)=40$ ns. Una transacción dura 160 ns y transporta 2 bytes. La tasa es $2/(160\times10^{-9})=12.5\times10^6$ bytes/s (12.5 MB/s).

## ARBITRAJE Y TRIESTADO

> [!example] EJERCICIO 6
> Tres dispositivos A, B y C comparten un bus con arbitraje en cadena en ese orden. B y C solicitan acceso a la vez. A no solicita acceso. ¿Quién transmite? ¿Qué deben hacer los otros buffers?

> [!success]- SOLUCIÓN
> A deja pasar la autorización. B la acepta y bloquea su paso hacia C. B transmite; las salidas de A y C hacia las líneas de datos deben permanecer deshabilitadas (alta impedancia) mientras B las controla.

## INTERRUPCIONES

> [!example] EJERCICIO 7
> Una CPU trabaja durante 8 ms en una tarea independiente mientras un periférico tarda 10 ms en preparar un dato. La rutina de servicio tarda 0.1 ms. ¿Qué ventaja ofrece utilizar interrupciones frente a esperar activamente durante los 10 ms?

> [!success]- SOLUCIÓN
> Con interrupciones la CPU puede realizar esos 8 ms de trabajo antes de atender el dispositivo. Si espera activamente durante 10 ms, ese trabajo se retrasa. Hay un coste de servicio de 0.1 ms; el ahorro exacto depende de si existe trabajo adicional disponible y de cómo se organiza el sistema.
