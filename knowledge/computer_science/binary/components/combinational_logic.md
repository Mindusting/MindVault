---
aliases: [Combinational logic]
author: Mindusting
corrected: false
creationDate: 2026-12-01 08:38:08
headerFile: false
modificationDate: 2026-12-02 04:27:00
rating: 
tags: [Binary, DigitalLogic]
---

# CIRCUITOS COMBINACIONALES

> [!seealso]- MIRA TAMBIÉN
> - [Puertas lógicas](../logic/logic_gates.md)
> - [Formas canónicas](../logic/canonical_forms.md)
> - [Circuitos secuenciales](sequential_logic.md)
> - [Codificadores y decodificadores](encoders_decoders.md)
> - [Multiplexadores](multiplexers_demultiplexers.md)
> - [ALU](../arithmetic/alu.md)
> - [Diseño combinacional paso a paso](combinational_design.md)
> - [Códigos BCD y Gray](../representation/binary_codes.md)

> [!important] CONCEPTOS IMPORTANTES
> - Una salida combinacional depende únicamente de los valores actuales de entrada una vez estabilizada.
> - Las funciones booleanas pueden implementarse con puertas, decodificadores o multiplexores.
> - Los convertidores de código transforman representaciones sin cambiar el significado de la información.

## DEFINICIÓN

Un **circuito combinacional** realiza una o más funciones lógicas sobre sus entradas sin almacenar un estado interno. Una vez transcurrido su retardo de propagación, dos combinaciones de entrada idénticas generan las mismas salidas.

## CLASIFICACIÓN

| TIPO                        | FUNCIÓN                                   |
|:--------------------------- |:----------------------------------------- |
| Codificador                 | Convierte una entrada activa en un código |
| Decodificador               | Activa una salida según un código         |
| Convertidor de código       | Transforma un formato en otro             |
| Multiplexor / demultiplexor | Selecciona o distribuye información       |
| Comparador                  | Determina relaciones entre operandos      |
| Sumador / restador          | Realiza operaciones aritméticas binarias  |

## DISEÑO DE UN CIRCUITO

Para resolver un problema lógico se identifican las entradas y salidas, se construye la tabla de verdad, se obtiene la expresión booleana y se simplifica cuando conviene. Finalmente se eligen las puertas o módulos disponibles y se comprueba su funcionamiento.

> [!example] EJEMPLO
> Una alarma debe activarse cuando el sistema está armado ($A=1$) y se abre una puerta ($P=1$) o una ventana ($V=1$).
> 
> $$F=A(P+V)$$
> 
> Una OR combina P y V. Su salida entra en una AND junto a A. Cuando A vale 0, el sistema no activa la alarma independientemente de las demás entradas.

## IMPLEMENTACIÓN CON DECODIFICADOR

Un decodificador activo en alto genera los minterms de sus entradas. Si $F(A,B,C)=\sum m(1,3,6)$, se puede usar un decodificador 3:8 y conectar las salidas 1, 3 y 6 a una OR. Si las salidas son activas en bajo, se necesita adaptar la polaridad mediante las operaciones apropiadas (por ejemplo, NAND en lugar de OR).

## IMPLEMENTACIÓN CON MULTIPLEXOR

Un MUX 4:1 puede realizar cualquier función de dos variables si las entradas de selección son A y B y los cuatro canales contienen los resultados de la tabla de verdad. Para XOR se conectan $D_0=0$, $D_1=1$, $D_2=1$ y $D_3=0$. Al cambiar A y B, el MUX selecciona la salida correspondiente.

## CONVERTIDORES DE CÓDIGO

Un convertidor recibe una palabra en un código y genera la palabra equivalente en otro. Un ejemplo es la conversión de binario natural a Gray de cuatro bits.

> [!abstract] ECUACIONES
> 
> $$G_3=B_3$$
> 
> $$G_2=B_3\oplus B_2$$
> 
> $$G_1=B_2\oplus B_1$$
> 
> $$G_0=B_1\oplus B_0$$

Para `1011` se obtiene `1110`: el primer bit permanece, y cada bit restante resulta de la XOR entre dos bits consecutivos del original. Otro ejemplo es el decodificador BCD a siete segmentos para mostrar dígitos de 0 a 9; los códigos del 10 al 15 pueden ser indiferentes si se garantiza que no se utilizarán.

## LÓGICA COMPLETA

NAND y NOR son puertas universalmente completas: se pueden construir las demás operaciones booleanas utilizando únicamente una de esas familias. Con NOR, por ejemplo:

$$\overline A=\operatorname{NOR}(A,A)$$

$$A+B=\operatorname{NOR}(\operatorname{NOR}(A,B),\operatorname{NOR}(A,B))$$

$$AB=\operatorname{NOR}(\operatorname{NOR}(A,A),\operatorname{NOR}(B,B))$$

> [!note] NOTA
> Una puerta XOR por sí sola no es funcionalmente completa. Las puertas universales permiten implementar cualquier función combinacional, aunque no siempre con el menor número de puertas.
