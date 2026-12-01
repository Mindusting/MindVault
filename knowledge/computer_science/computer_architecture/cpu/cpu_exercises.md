---
aliases: [CPU organization exercises]
author: Mindusting
corrected: false
creationDate: 2026-12-01 10:35:01
headerFile: false
modificationDate: 2026-12-01 11:57:17
rating: 
tags: [ComputerArchitecture]
---

# EJERCICIOS DE ORGANIZACIÓN DE CPU

> [!seealso]- MIRA TAMBIÉN
> - [Organización de CPU](cpu.md)
> - [Repertorio](instruction_set.md)
> - [Diseño de procesador](processor_design.md)

## FORMATOS Y DIRECCIONAMIENTO

> [!question] EJERCICIO 1
> Un procesador dispone de 240 instrucciones distintas con código de operación de longitud fija. ¿Cuántos bits necesita como mínimo?

> [!success]- SOLUCIÓN
> $2^7=128$ no es suficiente; $2^8=256$. Se necesitan 8 bits. Quedan 16 patrones sin utilizar si cada operación ocupa un patrón.

> [!question] EJERCICIO 2
> Una instrucción de 32 bits distingue 1100 operaciones, utiliza dos registros de entre 32 y un campo restante. Calcula el ancho de los campos.

> [!success]- SOLUCIÓN
> Opcode 11 bits; cada registro 5 bits; restante 11 bits. Total 32. Si se añaden tres campos de registro quedarían solo 6 bits adicionales.

> [!question] EJERCICIO 3
> R1=50, M\[50\]=100, M\[100\]=9. ¿Qué valor se obtiene con inmediato 50, memoria directa 50, indirecto por R1 e indirecto por memoria 50?

> [!success]- SOLUCIÓN
> Inmediato: 50. Directo: 100. Indirecto por R1: M\[50\]=100. Indirecto por memoria: M\[M\[50\]\]=M\[100\]=9.

## RUTA DE DATOS Y CONTROL

> [!question] EJERCICIO 4
> Explica las funciones de IR, PC, MAR y del registro de estado.

> [!success]- SOLUCIÓN
> IR guarda la instrucción para decodificarla; PC identifica la siguiente instrucción según el momento del ciclo; MAR identifica la dirección de memoria seleccionada; el registro de estado contiene condiciones o información de control. No confundir el registro de estado arquitectónico con el registro de estados de la máquina de control.

> [!question] EJERCICIO 5
> ¿Pueden realizarse `R0 <- R1` y `R2 <- R3` en el mismo ciclo en un diseño con bus único y un solo emisor permitido?

> [!success]- SOLUCIÓN
> No, si R1 y R3 son fuentes diferentes y ambas necesitan conducir ese bus. Se deben separar o utilizar caminos independientes. Una misma fuente sí podría alimentar varios destinos si el diseño permite habilitarlos.

> [!question] EJERCICIO 6
> En el procesador de acumulador de [Diseño de un procesador](processor_design.md), al ejecutar `JZ 5` situado en la dirección 2, ¿cuál queda en PC si ACC=0? ¿Y si ACC=4?

> [!success]- SOLUCIÓN
> Durante fetch PC pasa a 3. Con ACC=0, el estado J cambia PC a 5. Con ACC=4, se conserva 3. En ambos casos la próxima búsqueda empieza en F0.

> [!question] EJERCICIO 7
> Para el mismo procesador, cuenta los ciclos de LDA, ADD y STA a partir de la tabla, sin esperas adicionales.

> [!success]- SOLUCIÓN
> LDA: F0,F1,F2,D,M0,M1,L = 7 ciclos. ADD termina en A en vez de L: 7 ciclos. STA: F0,F1,F2,D,M0,S0,S1 = 7 ciclos. El siguiente F0 ya pertenece a la próxima instrucción.

> [!question] EJERCICIO 8
> ¿Qué diferencia existe entre control cableado y microprogramado? ¿Es suficiente cambiar la ROM para añadir cualquier instrucción?

> [!success]- SOLUCIÓN
> El cableado genera señales mediante lógica de estados; el microprogramado lee palabras de control y las secuencia. Cambiar microcódigo solo permite realizar operaciones que los recursos y caminos físicos puedan implementar. También debe existir una codificación e interpretación válida del nuevo opcode.

## RENDIMIENTO E INTERRUPCIONES

> [!question] EJERCICIO 9
> Una CPU funciona a 2 GHz con CPI medio de 20. Un dispositivo genera 100000 interrupciones/s; cada ISR contiene 500 instrucciones con el mismo CPI. ¿Qué fracción de tiempo de CPU consume?

> [!success]- SOLUCIÓN
> Capacidad ideal: $2\times10^9/20=10^8$ instrucciones/s. La ISR exige $10^5\times500=5\times10^7$ instrucciones/s, es decir, 50 %. Alternativamente, cada servicio ocupa $500\times20/(2\times10^9)=5\ \mathrm{us}$; cien mil servicios consumen 0.5 s por segundo. No se cuenta sobrecoste adicional.

> [!question] EJERCICIO 10
> Repite el cálculo si cada ISR contiene 2000 instrucciones.

> [!success]- SOLUCIÓN
> Se necesitan $2\times10^8$ instrucciones/s, el 200 % de la capacidad disponible. El sistema no puede atender todas las peticiones de forma sostenida en el modelo dado; haría falta reducir el coste o la frecuencia de interrupciones, por ejemplo agrupando transferencias.
