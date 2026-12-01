---
aliases: [Memory exercises]
author: Mindusting
corrected: false
creationDate: 2026-12-01 10:35:01
headerFile: false
modificationDate: 2026-12-01 11:38:27
rating: 
tags: [ComputerArchitecture]
---

# EJERCICIOS DE MEMORIA

> [!seealso]- MIRA TAMBIÉN
> - [Unidad de memoria](memory.md)
> - [Bloques de memoria](memory_modules.md)
> - [Correspondencia de caché](cache_mapping.md)
> - [Rendimiento de caché](cache_memory.md)

## CAPACIDAD Y ORGANIZACIÓN

> [!question] EJERCICIO 1
> Diseña 4096 bytes con chips RAM de $128\times8$ bits. Calcula cantidad de chips, líneas de dirección y selección.

> [!success]- SOLUCIÓN
> Cada chip almacena 128 bytes. Se necesitan $4096/128=32$ chips. 12 bits de dirección totales: 7 para la posición interna y 5 para seleccionar el chip. Se utiliza un decodificador 5 a 32. Los 8 bits de datos son compartidos.

> [!question] EJERCICIO 2
> Diseña $1\mathrm{M}\times8$ bits a partir de chips $256\mathrm{K}\times1$.

> [!success]- SOLUCIÓN
> 8 chips en paralelo aumentan el ancho a 8 bits; 4 bancos aumentan profundidad. Total 32 chips, 20 bits de dirección. Los 2 altos eligen banco y los 18 bajos eligen posición. Capacidad de datos: 1 MiB.

> [!question] EJERCICIO 3
> Una RAM de $8\mathrm{K}\times16$ bits realiza una transferencia por cada ciclo de 80 ns. Calcula capacidad, frecuencia y ancho de banda ideal.

> [!success]- SOLUCIÓN
> $8192\times2=16384$ bytes = 16 KiB. Frecuencia $1/(80\times10^{-9})=12.5\ \mathrm{MHz}$. Dos bytes por ciclo dan 25 MB/s.

## MEMORIA CACHÉ

> [!question] EJERCICIO 4
> Una caché asociativa de 4 vías tiene 64 líneas de 128 palabras. La memoria principal contiene 4K bloques. Divide la dirección en campos.

> [!success]- SOLUCIÓN
> Memoria: $2^{12}\times2^7=2^{19}$ palabras. 16 conjuntos: 4 bits. Desplazamiento 7 bits. Etiqueta $19-4-7=8$ bits.

> [!question] EJERCICIO 5
> Memoria de 128K palabras de 32 bits; caché de 2048 palabras, dos conjuntos, cuatro palabras por línea. Calcula campos y capacidad en bytes.

> [!success]- SOLUCIÓN
> Dirección de palabra de 17 bits. Desplazamiento 2, conjunto 1, etiqueta 14. Hay 512 líneas y 256 vías por conjunto. Capacidad $2048\times4=8192$ bytes = 8 KiB = 64 Kibit, sin metadatos.

> [!question] EJERCICIO 6
> Memoria de 64K palabras de 16 bits, caché directa de 1K palabras y líneas de 4 palabras. Calcula campos y número de líneas.

> [!success]- SOLUCIÓN
> Dirección de 16 bits; 256 líneas, índice de 8 bits; desplazamiento 2 bits; etiqueta 6 bits.

> [!question] EJERCICIO 7
> Caché de 5 ns. Un fallo añade 200 ns. ¿Qué tasa de aciertos permite un tiempo medio de 20 ns?

> [!success]- SOLUCIÓN
> $20=5+(1-h)200$; $h=0.925=92.5\%$. Si 200 ns fuese el tiempo total de fallo, la ecuación sería $20=5h+200(1-h)$ y daría aproximadamente 92.31 %. Explicitar la convención evita confundir ambos casos.

> [!question] EJERCICIO 8
> Caché directa de cuatro líneas, bloques de 4 bytes, inicialmente vacía. Lee las direcciones 0, 1, 16, 0, 4, 5. Determina aciertos y fallos.

> [!success]- SOLUCIÓN
> Bloques 0, 0, 4, 0, 1, 1. Los bloques 0 y 4 comparten línea 0. Resultado F, A, F, F, F, A. Tasa de aciertos $2/6=33.33\%$.

## ALMACENAMIENTO

> [!question] EJERCICIO 9
> Un HDD gira a 6000 rpm, tarda 7 ms en posicionarse y 1 ms en transferir. Calcula su tiempo medio de acceso.

> [!success]- SOLUCIÓN
> Una vuelta tarda 10 ms; media vuelta 5 ms. Total $7+5+1=13$ ms.
