---
aliases: [Microprogramming exercises]
author: Mindusting
corrected: false
creationDate: 2026-12-01 10:35:01
headerFile: false
modificationDate: 2026-12-02 12:03:48
rating: 
tags: [ComputerArchitecture]
---

# EJERCICIOS DE MICROPROGRAMACIÓN

> [!seealso]- MIRA TAMBIÉN
> - [Microprogramación](microprogramming.md)
> - [Formatos](microinstruction_formats.md)
> - [Ejemplo de diseño](microprogram_example.md)

## CONCEPTOS Y DIMENSIONAMIENTO

> [!question] EJERCICIO 1
> Distingue RDC, RMC, PC e IR.

> [!success]- SOLUCIÓN
> RDC contiene una dirección de memoria de control; RMC contiene la palabra de control leída. PC contiene la dirección de instrucción máquina e IR mantiene la instrucción que se interpreta. Son pares similares de registros, pero pertenecen a niveles distintos.

> [!question] EJERCICIO 2
> Una memoria de control tiene 512 microinstrucciones de 36 bits. Calcula su capacidad y el ancho de la microdirección.

> [!success]- SOLUCIÓN
> $512=2^9$: 9 bits de dirección. Capacidad $512\times36=18432$ bits = 2304 bytes = 2.25 KiB.

> [!question] EJERCICIO 3
> Se necesitan 20 señales directas, 2 bits de modo y un destino para 128 palabras. ¿Cuál es el tamaño de microinstrucción y de memoria completa?

> [!success]- SOLUCIÓN
> 7 bits de dirección. Ancho $20+2+7=29$ bits. Capacidad $128\times29=3712$ bits = 464 bytes. Si se requieren dos destinos completos, ancho 36 bits y capacidad 576 bytes.

## FORMATOS Y SECUENCIAMIENTO

> [!question] EJERCICIO 4
> Hay tres grupos independientes con 4, 8 y 2 microórdenes incompatibles dentro de cada grupo. Cada grupo admite la opción de no activar ninguna. Compara los bits de control horizontal y codificado por grupos.

> [!success]- SOLUCIÓN
> Horizontal: $4+8+2=14$ bits. Codificado: $\lceil\log_2 5\rceil+\lceil\log_2 9\rceil+\lceil\log_2 3\rceil=3+4+2=9$ bits. Se pueden seleccionar hasta tres microórdenes compatibles en paralelo, una de cada grupo. Los códigos sobrantes se reservan.

> [!question] EJERCICIO 5
> ¿Por qué el secuenciamiento implícito puede ahorrar bits, y qué problema debe solucionar si hay saltos condicionales?

> [!success]- SOLUCIÓN
> Las microinstrucciones ordinarias se siguen por incremento de RDC sin almacenar una microdirección completa. Se necesita un mecanismo adicional de bifurcación, por ejemplo una microinstrucción de salto y un selector de direcciones. El ahorro total depende también de cuántas palabras nuevas se necesiten.

> [!question] EJERCICIO 6
> ¿Cuál es la diferencia entre microprogramación horizontal/vertical y microinstrucción monofásica/polifásica?

> [!success]- SOLUCIÓN
> La primera clasificación describe cómo se codifican las microórdenes; la segunda describe su organización temporal. Una microinstrucción puede tener campos codificados y ejecutar acciones de grupos independientes simultáneamente, o distribuir acciones en subciclos.

## DISEÑO Y TRAZADO

> [!question] EJERCICIO 7
> En el [microprograma de ejemplo](microprogram_example.md), codifica la palabra de control que escribe memoria en la dirección 12.

> [!success]- SOLUCIÓN
> Control `0x100` = `0100000000` (bit 8), modo 01 (salto explícito) y destino 00000. Palabra: `0100000000 01 00000`. Se realiza `M[MAR] <- MDR` y se vuelve a fetch.

> [!question] EJERCICIO 8
> El mismo procesador ejecuta JZ 7 situado en la posición 2. Traza las microdirecciones con ACC=0 y con ACC=3.

> [!success]- SOLUCIÓN
> Búsqueda común: 0,1,2,3; PC pasa a 3. Con ACC=0: 13,15,0; PC termina en 7 antes del nuevo fetch. Con ACC=3: 13,14,0; PC conserva 3. La condición cambia el camino del RDC y, únicamente en el caso tomado, se activa la escritura del PC.

> [!question] EJERCICIO 9
> ¿Puede añadirse por microcódigo una multiplicación a una CPU que solo tiene una ALU capaz de sumar, registros, transferencias y saltos?

> [!success]- SOLUCIÓN
> Puede ser posible mediante sumas repetidas si los recursos permiten controlar el bucle, representar los operandos y obtener el resultado requerido; no se crea un multiplicador físico por modificar microcódigo. El repertorio y el hardware deben permitir despachar y ejecutar la nueva secuencia. Si faltan recursos imprescindibles, el cambio de microcódigo no basta.
