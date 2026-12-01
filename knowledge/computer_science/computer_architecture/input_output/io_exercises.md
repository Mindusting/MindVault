---
aliases: [I/O exercises]
author: Mindusting
corrected: false
creationDate: 2026-12-01 10:35:01
headerFile: false
modificationDate: 2026-12-01 11:54:11
rating: 
tags: [ComputerArchitecture]
---

# EJERCICIOS DE ENTRADA Y SALIDA

> [!seealso]- MIRA TAMBIÉN
> - [Entrada y salida](input_output.md)
> - [DMA](dma.md)
> - [Interrupciones](interrupt_driven_io.md)

## POLLING E INTERRUPCIONES

> [!question] EJERCICIO 1
> Un dispositivo prepara un dato cada 20 ms. Una consulta de estado tarda 4 us y se ejecuta cada 1 ms. ¿Qué fracción de CPU consume la consulta y qué latencia media añade?

> [!success]- SOLUCIÓN
> 1000 consultas/s por 4 us = 4 ms/s = 0.4 %. Con fase de llegada uniforme, la espera media hasta la consulta es 0.5 ms. No se cuenta el tiempo de transferir el dato.

> [!question] EJERCICIO 2
> Se reciben 2000 caracteres por segundo. Cada ISR tarda 12 us. ¿Qué porcentaje de CPU requiere?

> [!success]- SOLUCIÓN
> $2000\times12\times10^{-6}=0.024$ segundos por segundo: 2.4 %. La ISR evita espera activa, pero tiene coste propio.

> [!question] EJERCICIO 3
> Tres dispositivos A, B y C están conectados en daisy chain, en ese orden desde la CPU. B y C solicitan interrupción simultáneamente. ¿Quién se atiende primero?

> [!success]- SOLUCIÓN
> B, porque A no tiene petición y deja pasar el reconocimiento; B lo captura y C no lo recibe hasta una concesión posterior. La prioridad viene determinada por la posición.

> [!question] EJERCICIO 4
> Una ISR de prioridad 3 está activa. Llegan peticiones de prioridad 1 y 5. ¿Qué ocurre si se permite anidamiento y los números mayores tienen mayor prioridad?

> [!success]- SOLUCIÓN
> Se admite la de prioridad 5, que suspende la de 3. La de 1 espera. Al terminar la de 5 se reanuda la de 3 y, cuando el nivel vuelva a permitirlo, se atiende la de 1.

## DMA

> [!question] EJERCICIO 5
> DMA recibe una petición de 256 palabras de 16 bits hacia una dirección inicial de byte 1000. ¿Qué dirección tiene la última palabra y cuál queda en el registro después?

> [!success]- SOLUCIÓN
> Cada palabra ocupa 2 bytes. Última: $1000+255\times2=1510$. Dirección siguiente: 1512. Contador: 0. Se han escrito 512 bytes (1000 a 1511).

> [!question] EJERCICIO 6
> Bus de 16 bits y ciclos de 200 ns. DMA mueve 1000 palabras. Compara tiempo de ocupación y tiempo transcurrido si roba un ciclo por cada cuatro ciclos totales.

> [!success]- SOLUCIÓN
> Ocupación DMA: $1000\times200\ \mathrm{ns}=200\ \mathrm{us}$. Con una concesión de cada cuatro, el tiempo transcurrido es aproximadamente 800 us (según alineación inicial y final). En ráfaga ideal serían 200 us, pero los accesos de CPU al bus tendrían que esperar.

> [!question] EJERCICIO 7
> ¿Por qué una transferencia DMA puede hacer que un programa lea un valor antiguo aunque la memoria principal contenga uno nuevo?

> [!success]- SOLUCIÓN
> La caché puede conservar una copia anterior. Se requiere coherencia o invalidación según la plataforma. DMA modifica memoria sin que cada escritura pase necesariamente por la caché privada de CPU.

## SELECCIÓN DE TÉCNICA

> [!question] EJERCICIO 8
> Selecciona una técnica razonable para un botón de usuario poco frecuente, una transferencia de varios MiB y una secuencia autónoma de operaciones con múltiples periféricos.

> [!success]- SOLUCIÓN
> Interrupción para el botón si se quiere evitar polling; DMA para los MiB; procesador de E/S para secuencias complejas. Son elecciones típicas, no exclusivas: la decisión depende de las restricciones de la implementación.

## DIMENSIONAMIENTO Y PENALIZACIÓN

> [!question] EJERCICIO 9
> Un DMA recibe 19200 bits/s, agrupa datos en palabras de 32 bits y roba un ciclo por palabra. La CPU ejecuta 2 millones de instrucciones/s con un CPI medio de 4. Calcula ciclos robados, instrucciones equivalentes perdidas y porcentaje de penalización.

> [!success]- SOLUCIÓN
> $19200/32=600$ ciclos/s. La CPU dispone de $2\times10^6\times4=8\times10^6$ ciclos/s en el modelo sin DMA. Los ciclos robados equivalen a $600/4=150$ instrucciones/s. Penalización $150/(2\times10^6)\times100=0.0075\%$. Se supone que cada ciclo robado desplaza un ciclo útil de CPU, sin solapamiento.

> [!question] EJERCICIO 10
> Un soporte magnético de 360 rpm tiene 2 superficies, 80 cilindros, 18 sectores por pista y 512 bytes por sector. Calcula capacidad y velocidad ideal de transferencia por una cabeza, sin huecos ni cambios de pista. ¿Cuántas unidades hacen falta para almacenar 300 MiB?

> [!success]- SOLUCIÓN
> Capacidad: $2\times80\times18\times512=1474560$ bytes = 1440 KiB (1.40625 MiB). Gira a 6 revoluciones/s, por tanto $6\times18\times512=55296$ bytes/s. Para 300 MiB hacen falta $\lceil300\times2^{20}/1474560\rceil=214$ unidades. Si el tamaño se expresa en MB decimales en lugar de MiB, el resultado cambia. La velocidad efectiva será menor al contar huecos y operaciones mecánicas.
