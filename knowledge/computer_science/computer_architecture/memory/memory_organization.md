---
aliases: [Memory organization]
author: Mindusting
corrected: false
creationDate: 2026-12-01 10:35:01
headerFile: false
modificationDate: 2026-12-01 11:40:52
rating: 
tags: [ComputerArchitecture]
---

# ORGANIZACIÓN Y CARACTERÍSTICAS DE LA MEMORIA

> [!seealso]- MIRA TAMBIÉN
> - [Unidad de memoria](memory.md)
> - [Diseño de bloques](memory_modules.md)
> - [Características físicas](../../../physics/memory/memory_characteristics.md)

> [!important] CONCEPTOS IMPORTANTES
> - Una dirección identifica una posición, no el dato almacenado en ella.
> - La capacidad depende del número de posiciones y de los bits de cada posición.
> - Tiempo de acceso, tiempo de ciclo y velocidad de transferencia son magnitudes diferentes.

## DEFINICIÓN

Una **memoria** almacena información codificada en bits. Una posición puede almacenar un byte, una palabra u otra unidad según el diseño. Para leer o escribir una posición se debe especificar su dirección (salvo en memorias cuya selección se realiza por contenido o por orden de acceso).

Si la memoria tiene $N$ posiciones de $m$ bits, se expresa su organización como $N\times m$ bits.

> [!abstract] CAPACIDAD Y DIRECCIONAMIENTO
> 
> $$C=N\times m\ \mathrm{bits}$$
> 
> $$n=\lceil\log_2 N\rceil$$
> 
> - $C$: capacidad total de datos.
> - $n$: número mínimo de bits de dirección.
> - Con $n$ bits se pueden representar $2^n$ direcciones. Si $N$ no es potencia de dos, algunos códigos no seleccionan posiciones válidas.

> [!example] EJEMPLO
> Una memoria de $4\ \mathrm{Ki}\times16$ bits tiene 4096 posiciones, 12 bits de dirección y 16 bits por posición. Su capacidad es $4096\times16=65536$ bits, es decir, 8192 bytes (8 KiB).
> No se necesitan 13 líneas de dirección en una interfaz que selecciona palabras de 16 bits; sí se requieren 13 bits para identificar bytes individuales en un espacio de 8 KiB.

## LOCALIZACIÓN

| TIPO                   | LOCALIZACIÓN Y FUNCIÓN                             |
|:---------------------- |:-------------------------------------------------- |
| Interna del procesador | Registros y, habitualmente, cachés integradas      |
| Principal o central    | Instrucciones y datos de programas activos         |
| Secundaria o auxiliar  | Almacenamiento persistente, accesible mediante E/S |

## UNIDAD DE TRANSFERENCIA

Es la cantidad de información movida en una operación de intercambio. No tiene por qué coincidir con la unidad direccionable: una memoria direccionada por bytes puede transferir palabras de 32 bits o bloques de varias palabras.

## MÉTODOS DE ACCESO

| MÉTODO     | FUNCIONAMIENTO                                                                | EJEMPLO         |
|:---------- |:----------------------------------------------------------------------------- |:--------------- |
| Secuencial | Se recorren elementos en orden hasta alcanzar el deseado                      | Cinta magnética |
| Directo    | Se selecciona una región y luego se localiza el dato dentro de ella           | Disco magnético |
| Aleatorio  | Se selecciona una posición mediante su dirección, sin recorrer las anteriores | RAM             |
| Asociativo | Se busca una clave comparándola con contenidos almacenados                    | CAM             |

En el modelo ideal de acceso aleatorio, el tiempo no depende de la posición; en memorias reales puede depender del estado interno (por ejemplo, de la fila abierta en DRAM).

## CARACTERÍSTICAS FÍSICAS

- **Volátil:** pierde el contenido sin alimentación. No volátil: lo conserva.
- **Estática:** conserva su estado sin refresco mientras tiene alimentación (SRAM). Dinámica: necesita regeneración periódica (DRAM).
- **Lectura destructiva (DRO):** leer altera el estado y se debe restaurar. Lectura no destructiva: el dato se conserva sin esa restauración.
- **Alterabilidad:** capacidad de modificar el contenido de una memoria.
- **RWM:** admite lectura y escritura ordinarias. **ROM:** lectura habitual, con escritura inexistente o restringida a procedimientos de programación.

Estas clasificaciones son independientes: una SRAM es estática y volátil, mientras que la flash es no volátil y reprogramable.

## RENDIMIENTO

El **tiempo de acceso** $t_A$ mide el intervalo desde que se solicita una operación hasta que el dato está disponible (o la escritura se acepta según la interfaz). El **tiempo de ciclo** $t_C$ mide el intervalo mínimo entre operaciones del tipo considerado. Puede incluir restauración o preparación adicional.

> [!abstract] FRECUENCIA Y TRANSFERENCIA
> En una memoria que completa una palabra de $m$ bits por ciclo, sin solapamiento:
> 
> $$f_A=\frac{1}{t_C},\qquad R=\frac{m}{t_C}$$
> 
> Para una transferencia con latencia inicial $t_A$ y ritmo sostenido $R$ de bits/s:
> 
> $$t_n=t_A+\frac{n}{R}$$
> 
> Esta última expresión supone que la latencia no incluye ya la transferencia de los $n$ bits.

> [!example] EJEMPLO
> Si $t_A=40\ \mathrm{ns}$ y $t_C=50\ \mathrm{ns}$, se pueden iniciar $20\times10^6$ operaciones/s en el modelo sin solapamiento. Con palabras de 32 bits son $640\ \mathrm{Mbit/s}=80\ \mathrm{MB/s}$, no 20 MB/s.

## UNIDADES

Los prefijos binarios Ki, Mi y Gi representan $2^{10}$, $2^{20}$ y $2^{30}$. Los prefijos decimales k, M y G representan potencias de diez. En ejercicios de direccionamiento, una memoria descrita como 64K palabras suele significar $2^{16}$ palabras; se debe explicitar esa interpretación.
