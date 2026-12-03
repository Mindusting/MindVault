---
aliases: [Implementación física de puertas lógicas, Optimización de transistores, Physical logic gates]
author: Mindusting
corrected: false
creationDate: 2026-12-03 05:16:00
headerFile: false
modificationDate: 2026-12-03 05:44:41
rating:
tags: [Binary, DigitalLogic, Electronics]
---

# IMPLEMENTACIÓN FÍSICA DE PUERTAS LÓGICAS

> [!external-link]- REFERENCIAS WEB
> - [MOSFET y CMOS (UCLA Tapeout Club)](https://ucla-tapeout-club.github.io/pd-wiki/docs/fundamentals/mosfets-and-cmos.html)
> - [Optimización lógica (Yosys)](https://yosyshq.readthedocs.io/projects/yosys/en/latest/using_yosys/synthesis/opt.html)
> - [Mapeo tecnológico (Yosys)](https://github.com/YosysHQ/yosys/blob/main/docs/source/using_yosys/synthesis/techmap_synth.rst)

> [!seealso]- MIRA TAMBIÉN
> - [Álgebra de Boole](boolean_algebra.md)
> - [Puertas lógicas](logic_gates.md)
> - [Transistores CMOS y puerta NAND](cmos_nand.md)
> - [Construir puertas a partir de NAND](nand_composition.md)
> - [Transistores MOSFET](../../../physics/electronics/mosfets.md)

> [!important] CONCEPTOS IMPORTANTES
> - Una **función booleana** puede tener varias implementaciones físicas diferentes.
> - NAND es una puerta **universal**, pero no es necesario construir todas las puertas físicamente a partir de ella.
> - Dos interruptores en serie o en paralelo controlados por la misma señal son equivalentes a uno solo en el modelo lógico ideal.
> - Una NOT con carga resistiva necesita un transistor y una resistencia; una NOT CMOS convencional necesita dos transistores.
> - Una NAND CMOS de dos entradas necesita cuatro transistores, aunque se utilice como inversor conectando sus dos entradas.
> - El diseño físico debe tener en cuenta el área, el consumo, el retardo y la capacidad de excitación, además de la función lógica.

## DEFINICIÓN

La **implementación física de una puerta lógica** es el circuito electrónico encargado de realizar una determinada [función booleana](boolean_algebra.md). En el caso de la electrónica digital, los valores `0` y `1` se representan mediante niveles de tensión y se utilizan componentes, como los transistores, para controlar dichos niveles.

Una tabla de verdad especifica qué salida debe producirse para cada combinación de entradas, pero no especifica qué componentes se necesitan ni cómo deben conectarse. Por tanto, dos circuitos pueden tener la misma tabla de verdad y, aun así, diferir en su estructura, consumo energético o velocidad.

### NIVELES DE ABSTRACCIÓN

| NIVEL       | DESCRIPCIÓN                                           | EJEMPLO                                    |
|:----------- |:----------------------------------------------------- |:------------------------------------------ |
| Matemático  | Expresión del álgebra de Boole                        | $Y=\overline{A\land A}$                    |
| Lógico      | Interconexión de puertas                              | Una NAND con sus entradas unidas           |
| Electrónico | Conexiones de transistores y otros componentes        | Un inversor CMOS                           |
| Físico      | Geometría y conexiones de los dispositivos en el chip | Transistores, contactos y pistas metálicas |

Un diseño puede simplificarse en cualquiera de estos niveles, siempre que se conserven la función y las especificaciones eléctricas que se necesiten.

## UNIVERSALIDAD DE LA PUERTA NAND

Una puerta es **funcionalmente completa** cuando, utilizando únicamente puertas de ese tipo, se puede construir cualquier función booleana. Tanto NAND como NOR tienen esta propiedad.

> [!abstract] FÓRMULA
> 
> $$\operatorname{NAND}(A,B)=\overline{A\land B}$$

Si conectamos ambas entradas a una misma señal $A$, aplicando la **ley de idempotencia** ($A\land A=A$):

> [!abstract] FÓRMULA
> 
> $$\operatorname{NAND}(A,A)=\overline{A\land A}=\overline A=\operatorname{NOT}(A)$$

|  A  | $A\land A$ | NAND(A,A) | NOT(A) |
|:---:|:----------:|:---------:|:------:|
|  0  |     0      |     1     |   1    |
|  1  |     1      |     0     |   0    |

Esta equivalencia demuestra que podemos realizar una NOT con una NAND. No demuestra que una NAND sea la implementación electrónica más sencilla de una NOT.

## TRANSISTORES COMO INTERRUPTORES

Para estudiar la estructura de las puertas se puede utilizar un modelo ideal en el que cada transistor funciona como un interruptor, controlado por una señal lógica. Consideraremos transistores MOSFET de enriquecimiento en circuitos digitales con niveles de tensión adecuados.

- Un **nMOS** se considera cerrado (conduce) cuando su entrada es `1` y abierto cuando es `0`.
- Un **pMOS** se considera cerrado cuando su entrada es `0` y abierto cuando es `1`.

> [!note] NOTA
> En los esquemas siguientes, `[nMOS A]` y `[pMOS A]` representan el camino de conducción del transistor entre drenador y fuente. La letra $A$ indica la señal que controla su puerta; no es una conexión directa con el camino de corriente. $V_{DD}$ representa la alimentación positiva y `GND` la referencia de tierra.

### INTERRUPTORES EN SERIE

Dos interruptores nMOS controlados por $A$ y $B$ colocados en serie permiten el paso de corriente solo cuando ambos conducen.

```text
 o
 |
[nMOS A]
 |
[nMOS B]
 |
 o
```

La condición para que el camino conduzca es $A\land B$. Si las dos puertas reciben la misma señal, la condición se reduce a $A\land A=A$.

### INTERRUPTORES EN PARALELO

Dos interruptores nMOS colocados en paralelo permiten el paso de corriente si al menos uno conduce.

```text
         o
         |
    +----+----+
    |         |
[nMOS A]  [nMOS B]
    |         |
    +----+----+
         |
         o
```

La condición de conducción es $A\lor B$. Si ambas entradas son iguales, se reduce a $A\lor A=A$.

> [!important] SIMPLIFICACIÓN
> En el modelo ideal, tanto dos interruptores en serie como dos en paralelo, controlados por una misma señal, pueden sustituirse por uno solo. En un circuito real, esta sustitución puede cambiar su resistencia equivalente, sus capacitancias, el retardo y la corriente de fuga.

## IMPLEMENTACIÓN CON NMOS Y RESISTENCIA

Una forma sencilla de construir una puerta inversora es utilizar una resistencia de elevación (*pull-up*) conectada a la alimentación y una red de transistores nMOS que conecte la salida a tierra cuando sea necesario.

La resistencia es necesaria en esta topología: establece el nivel alto de la salida cuando no existe un camino conductor hacia tierra y limita la corriente cuando dicho camino se cierra.

### NAND DE DOS ENTRADAS

```text
   VDD
    |
   [R]
    |
    +------ Y
    |
[nMOS A]
    |
[nMOS B]
    |
   GND
```

- Si $A=0$ o $B=0$, el camino hacia tierra queda interrumpido y la resistencia eleva la salida a `1` (suponiendo una carga despreciable).
- Si $A=B=1$, ambos transistores conducen y la salida se aproxima a tierra (`0`).

Se necesitan **dos transistores y una resistencia** para esta NAND.

### NOT A PARTIR DE NAND

Al utilizar la misma señal $A$ en las dos entradas de la NAND, ambos transistores pasan a estar controlados por ella:

```text
NAND CON ENTRADAS UNIDAS       INVERSOR SIMPLIFICADO

          VDD                           VDD
           |                             |
          [R]                           [R]
           |                             |
           +------ Y                     +------ Y
           |                             |
       [nMOS A]       ----->         [nMOS A]
           |                             |
       [nMOS A]                          |
           |                             |
          GND                           GND
```

|  A  | Transistores de la NAND | Transistor del inversor |  Y  |
|:---:|:----------------------- |:----------------------- |:---:|
|  0  | No conducen             | No conduce              |  1  |
|  1  | Conducen ambos          | Conduce                 |  0  |

El segundo transistor en serie no aporta una condición lógica independiente. Por tanto, podemos eliminarlo del diseño y obtener una NOT con **un transistor y una resistencia**.

> [!warning] LIMITACIONES DE LA CARGA RESISTIVA
> Cuando el transistor conduce, existe un camino permanente desde la alimentación hasta tierra a través de la resistencia. Se consume energía incluso si la entrada no cambia. Además, la resistencia debe cargar la capacitancia de salida cuando el transistor se abre, lo que introduce un retardo. Quitar el transistor redundante no elimina estos inconvenientes.

> [!example] EJEMPLO
> Para un inversor resistivo ideal con $V_{DD}=5\ \mathrm{V}$ y $R=10\ \mathrm{k}\Omega$, si el transistor conduce y despreciamos su resistencia:
> 
> $$I\approx\frac{V_{DD}}{R}=\frac{5}{10000}=0.5\ \mathrm{mA}$$
> 
> $$P\approx V_{DD}\cdot I=2.5\ \mathrm{mW}$$
> 
> Esta potencia se consume mientras la salida permanece a nivel bajo. Cuando el transistor está abierto, la corriente continua ideal es nula, suponiendo que la salida no alimenta ninguna carga resistiva.

## IMPLEMENTACIÓN CMOS

En la tecnología **CMOS** (*Complementary Metal-Oxide-Semiconductor*) estática complementaria, la salida es controlada por dos redes de transistores:

- **Pull-up network (PUN):** red de pMOS que conecta la salida a $V_{DD}$.
- **Pull-down network (PDN):** red de nMOS que conecta la salida a `GND`.

En condiciones lógicas estables ideales, una de las redes conduce y la otra queda abierta. A diferencia del inversor con carga resistiva, no existe un camino permanente de corriente entre alimentación y tierra en el estado estable ideal.

### NAND CMOS DE DOS ENTRADAS

```text
        VDD
         |
    +----+----+
    |         |
[pMOS A]  [pMOS B]
    |         |
    +----+----+
         |
         +------ Y
         |
     [nMOS A]
         |
     [nMOS B]
         |
        GND
```

Los nMOS están en serie porque la salida debe valer `0` cuando las dos entradas valen `1`. Los pMOS están en paralelo porque la salida debe valer `1` cuando al menos una entrada vale `0`.

La condición de conducción de cada red es:

$$C_{PDN}=A\land B$$

$$C_{PUN}=\overline A\lor\overline B=\overline{A\land B}$$

Se necesitan **cuatro transistores** para una NAND CMOS de dos entradas convencional.

### SIMPLIFICACIÓN DE NAND A NOT

Si $B=A$, las condiciones de conducción de ambas redes se simplifican:

$$C_{PDN}=A\land A=A$$

$$C_{PUN}=\overline A\lor\overline A=\overline A$$

Por tanto, se puede sustituir la pareja de nMOS en serie por un nMOS, y la pareja de pMOS en paralelo por un pMOS.

```text
NAND CMOS CON ENTRADAS UNIDAS       NOT CMOS

         VDD                           VDD
          |                             |
     +----+----+                        |
     |         |                        |
 [pMOS A]  [pMOS A]                 [pMOS A]
     |         |                        |
     +----+----+                        |
          |                             |
          +------ Y      ----->         +------ Y
          |                             |
      [nMOS A]                      [nMOS A]
          |                             |
      [nMOS A]                          |
          |                             |
         GND                           GND
```

|  A  | Red pMOS | Red nMOS |  Y  |
|:---:|:-------- |:-------- |:---:|
|  0  | Conduce  | Abierta  |  1  |
|  1  | Abierta  | Conduce  |  0  |

La NOT CMOS convencional (también llamada **inversor CMOS**) necesita **dos transistores**, en lugar de los cuatro de una NAND. No es posible eliminar uno de esos dos transistores sin dejar de disponer de una de las redes activas de esta topología complementaria.

## NÚMERO DE TRANSISTORES

La siguiente tabla compara las construcciones de [puertas utilizando únicamente NAND](nand_composition.md) con implementaciones convencionales que utilizan las puertas más adecuadas para cada función. Se cuentan exclusivamente los transistores de las puertas CMOS estáticas, suponiendo NAND de dos entradas de cuatro transistores e inversores de dos transistores.

| PUERTA | NAND NECESARIAS | TRANSISTORES SOLO NAND | CMOS CONVENCIONAL |
|:------ |:---------------:|:----------------------:|:-----------------:|
| NOT    |        1        |           4            |         2         |
| NAND   |        1        |           4            |         4         |
| NOR    |        4        |           16           |         4         |
| AND    |        2        |           8            |         6         |
| OR     |        3        |           12           |         6         |
| XOR    |        4        |           16           |        12         |

- **NOR:** dos nMOS en paralelo y dos pMOS en serie.
- **AND:** una NAND seguida de un inversor ($4+2=6$ transistores).
- **OR:** una NOR seguida de un inversor ($4+2=6$ transistores).
- **XOR:** una implementación CMOS estática complementaria utiliza ocho transistores para las redes de conducción y otros cuatro para obtener las entradas complementarias ($\overline A$ y $\overline B$). Existen otras topologías.

> [!note] NOTA
> Los recuentos de la tabla son ejemplos de arquitecturas concretas, no mínimos universales. Si ya se dispone de las señales complementarias, si se comparten inversores o si se utilizan puertas de transmisión, el número de transistores puede variar. Tampoco se cuentan buffers adicionales ni circuitos de alimentación.

> [!example] EJEMPLO - PUERTA AND
> Si solo disponemos de puertas NAND, una primera NAND calcula $T=\overline{A\land B}$ y una segunda NAND con sus entradas unidas calcula $Y=\overline{T\land T}$. Se utilizan ocho transistores en total.
> 
> Si se pueden elegir las puertas, basta utilizar una NAND seguida de una NOT:
> 
> $$Y=\overline{\overline{A\land B}}=A\land B$$
> 
> El circuito utiliza seis transistores y tiene exactamente la misma tabla de verdad.

## OPTIMIZACIÓN DE CIRCUITOS INTEGRADOS

Reducir el número de transistores puede disminuir el espacio necesario y la capacitancia que deben cargar otras puertas. Sin embargo, la implementación más pequeña no es siempre la más rápida ni la que menos energía consume.

### CRITERIOS DE DISEÑO

- **Área:** superficie ocupada por los transistores y sus interconexiones.
- **Retardo de propagación:** tiempo necesario para que un cambio en la entrada produzca un cambio válido en la salida.
- **Consumo:** energía utilizada durante las conmutaciones y pérdidas por fugas. También puede existir corriente transitoria cuando ambas redes conducen parcialmente.
- **Fan-out:** carga que una puerta puede controlar manteniendo los niveles de tensión y los tiempos requeridos.
- **Fiabilidad:** funcionamiento correcto frente al ruido, la temperatura y las variaciones de fabricación.

> [!note] NOTA
> Dos transistores reales en serie no tienen las mismas características eléctricas que uno solo. También se pueden colocar transistores en paralelo o aumentar su tamaño deliberadamente para mejorar la capacidad de excitación. Estas estructuras no aportan una nueva función booleana, pero sí pueden cumplir una función eléctrica necesaria.

### SÍNTESIS LÓGICA Y CELDAS ESTÁNDAR

En muchos diseños de circuitos integrados digitales (ASIC), el comportamiento se describe utilizando un lenguaje de descripción de hardware (HDL), como Verilog. Las herramientas de síntesis convierten esa descripción en una red lógica, aplican simplificaciones y la adaptan a las celdas que ofrece una tecnología de fabricación.

Una **biblioteca de celdas estándar** contiene diseños físicos reutilizables, como inversores, NAND, NOR, multiplexadores y puertas compuestas. Puede contener varias versiones de una misma puerta con diferentes capacidades de excitación.

> [!example] EJEMPLO - VERILOG
> La siguiente expresión describe una NAND con sus dos entradas unidas:
> 
> ```verilog
> assign Y = ~(A & A);
> ```
> 
> Para señales binarias, la expresión puede simplificarse a:
> 
> ```verilog
> assign Y = ~A;
> ```
> 
> Si la biblioteca ofrece un inversor apropiado, la herramienta puede elegirlo sin tener que utilizar una celda NAND. El resultado depende de la tecnología, las restricciones y las optimizaciones habilitadas.

```text
Descripción HDL
       |
       v
Simplificación y síntesis lógica
       |
       v
Mapeo a celdas de la tecnología
       |
       v
Colocación y conexión física
       |
       v
Verificación eléctrica y temporal
```

> [!note] ASIC Y FPGA
> En una FPGA, muchas funciones combinacionales se implementan configurando tablas de consulta (*Look-Up Tables*, LUT) ya fabricadas. Simplificar una expresión puede reducir los recursos programables utilizados, pero no permite retirar físicamente transistores del chip.

## PUERTAS YA FABRICADAS Y DISEÑO A NIVEL DE TRANSISTOR

La posibilidad de realizar una simplificación física depende de los componentes que se puedan modificar:

- Si construimos un circuito a nivel de transistores, podemos eliminar los que no sean necesarios para cumplir la función y las especificaciones eléctricas.
- Si tenemos una biblioteca de celdas, podemos elegir una celda inversora en vez de una NAND siempre que sea apropiada.
- Si disponemos únicamente de un circuito integrado con puertas NAND ya fabricadas, podemos unir las entradas de una puerta para utilizarla como NOT, pero no eliminar los transistores internos de dicha puerta.

La universalidad de NAND es una propiedad matemática. La decisión de utilizar NAND, NOT u otra estructura en un circuito real es una cuestión de diseño electrónico.

## EJERCICIOS

1. Demuestra mediante la ley de idempotencia que una NOR con sus dos entradas unidas también funciona como NOT.
2. Dibuja una NOR CMOS de dos entradas y simplifícala a un inversor cuando las entradas sean iguales.
3. Calcula el número de transistores de una OR usando exclusivamente NAND CMOS y compáralo con una NOR seguida de una NOT.
4. Explica por qué una NOT con un solo nMOS y sin resistencia ni red pull-up no garantiza un nivel alto en la salida.
5. Calcula el consumo estático ideal de un inversor resistivo con $V_{DD}=3.3\ \mathrm V$ y $R=10\ \mathrm{k}\Omega$ cuando su transistor conduce.
6. Explica por qué una implementación con menos transistores no tiene por qué ser más rápida.

> [!example]- SOLUCIONES
> 1. $\operatorname{NOR}(A,A)=\overline{A\lor A}=\overline A$.
> 2. La NOR utiliza dos pMOS en serie y dos nMOS en paralelo. Si las entradas coinciden, se puede reducir cada pareja a un transistor, obteniendo un pMOS y un nMOS.
> 3. Tres NAND utilizan $3\cdot4=12$ transistores; NOR seguida de NOT utiliza $4+2=6$.
> 4. Cuando el nMOS se abre, la salida queda sin una conexión que establezca su nivel alto; puede quedar flotante o conservar temporalmente una carga anterior.
> 5. $I\approx3.3/10000=0.33\ \mathrm{mA}$ y $P\approx3.3\cdot0.33=1.089\ \mathrm{mW}$, suponiendo resistencia del transistor despreciable y una carga de salida ideal.
> 6. El retardo también depende del tamaño de los transistores, sus resistencias, las capacitancias y las cargas que deben controlar.
