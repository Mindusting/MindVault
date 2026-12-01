---
aliases: [Memory module design]
author: Mindusting
corrected: false
creationDate: 2026-12-01 10:35:01
headerFile: false
modificationDate: 2026-12-01 11:40:17
rating: 
tags: [ComputerArchitecture]
---

# DISEÑO DE BLOQUES DE MEMORIA

> [!seealso]- MIRA TAMBIÉN
> - [Memorias de semiconductor](semiconductor_memory.md)
> - [Organización y características](memory_organization.md)
> - [Circuitos triestado](../tri_state_buffers.md)

> [!important] CONCEPTOS IMPORTANTES
> - Los módulos en paralelo aumentan el ancho de palabra.
> - Los bancos seleccionados por un decodificador aumentan el número de palabras.
> - Solo el banco seleccionado debe conducir un bus de datos compartido durante la lectura.

## DEFINICIÓN

A partir de circuitos integrados de capacidad limitada se puede construir una memoria mayor combinando sus líneas de dirección, datos y control. Existen dos dimensiones independientes: el ancho de cada palabra y el número de palabras direccionables.

> [!abstract] NÚMERO DE CHIPS
> Para construir $N\times m$ bits usando chips de $N_c\times m_c$ bits:
> 
> $$k_a=\left\lceil\frac{m}{m_c}\right\rceil,\quad k_p=\left\lceil\frac{N}{N_c}\right\rceil$$
> 
> $$k=k_a\times k_p$$
> 
> Se supone una organización rectangular convencional; los chips sobrantes en ancho o profundidad pueden dejar posiciones o bits sin usar.

## AMPLIACIÓN DEL ANCHO

Todos los chips de un banco reciben la misma dirección y control. Sus salidas se conectan a grupos distintos del bus de datos.

> [!example] EJEMPLO
> Construir $256\mathrm{K}\times8$ bits a partir de chips $256\mathrm{K}\times1$ bit requiere ocho chips. Los 18 bits de dirección son comunes.
> 
> ```text
> A[17:0] ---> chip 0 <--> D0
>         +--> chip 1 <--> D1
>         ...
>         +--> chip 7 <--> D7
> CS y R/W comunes a los ocho chips
> ```
> Si se selecciona la dirección 10, todos los chips entregan su bit de la posición 10; juntos forman el byte solicitado.

## AMPLIACIÓN DE PROFUNDIDAD

Los bits bajos de dirección seleccionan la posición dentro del chip. Los bits altos seleccionan el banco. Un decodificador convierte estos bits en señales de habilitación mutuamente excluyentes.

> [!example] EJEMPLO
> Cuatro chips de $1\mathrm{K}\times8$ permiten construir $4\mathrm{K}\times8$. A[9:0] llega a todos, A[11:10] entra en un decodificador 2 a 4.
> 
> | A11 A10 | BANCO | RANGO HEXADECIMAL |
> |:------- |:----- |:----------------- |
> | 00      | 0     | 000-3FF           |
> | 01      | 1     | 400-7FF           |
> | 10      | 2     | 800-BFF           |
> | 11      | 3     | C00-FFF           |
> 
> Para leer `0xABC`, se selecciona el banco 2 y la posición interna `0x2BC`.

## AMPLIACIÓN EN AMBAS DIMENSIONES

> [!example] EJEMPLO
> Diseñar $1\mathrm{M}\times8$ usando chips $256\mathrm{K}\times1$.
> - Ancho: 8 chips por banco.
> - Profundidad: $2^{20}/2^{18}=4$ bancos.
> - Total: 32 chips, 20 bits de dirección, 8 líneas de datos.
> - A[19:18] selecciona uno de los cuatro bancos; A[17:0] llega a todos los chips.
> 
> ```text
> A[19:18] -> DEC 2:4 -> CS0 -> banco 0 (8 chips)
>                     -> CS1 -> banco 1 (8 chips)
>                     -> CS2 -> banco 2 (8 chips)
>                     -> CS3 -> banco 3 (8 chips)
> A[17:0] --------------------> todos los chips
> D[7:0]  <-------------------> bancos (solo uno habilitado)
> ```

## CONEXIÓN AL BUS

Las líneas de dirección suelen ir del maestro del bus a la memoria. Los datos son bidireccionales en lectura/escritura. Las señales de control indican operación, selección y, según el protocolo, disponibilidad. Un transceptor puede adaptar la dirección eléctrica del bus y aislarlo cuando no se usa.

Dos bancos no deben conducir al mismo tiempo las mismas líneas con valores distintos: se produciría contención eléctrica. Durante una escritura, el dato puede llegar a varios bancos, pero solo el seleccionado debe modificar sus celdas.

## DISEÑO MODULAR

Una placa que implementa un banco puede repetirse para ampliar capacidad, abaratar fabricación y facilitar sustitución. Hay que asegurar decodificación correcta, carga eléctrica admisible de las líneas y temporización suficiente. Aumentar el número de chips no aumenta automáticamente el ancho de banda: depende de cómo se organizan los accesos.
