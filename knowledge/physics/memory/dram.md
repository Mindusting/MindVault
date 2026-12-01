---
aliases: ["Memoria dinámica de acceso aleatorio (DRAM)"]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-01 07:04:08
rating:
tags: [Memory]
---

# MEMORIA DINÁMICA DE ACCESO ALEATORIO (DRAM)

> [!seealso]- MIRA TAMBIÉN
> - [Fundamentos físicos de las memorias](memory.md)
> - [Características de los dispositivos de memoria](memory_characteristics.md)
> - [Capacitancia y condensadores](../electricity/electric_circuits/capacitance.md)
> - [Circuitos RC](../electricity/electric_circuits/rc_circuits.md)
> - [Transistores MOSFET](../electronics/mosfets.md)
> - [Memoria estática de acceso aleatorio (SRAM)](sram.md)

> [!important] CONCEPTOS IMPORTANTES
> - Una celda DRAM convencional tiene un transistor de acceso y un condensador (1T1C).
> - El bit se representa mediante una diferencia de carga y tensión.
> - La lectura altera la carga de la celda y requiere detección y restauración.
> - Las fugas obligan a refrescar periódicamente la información incluso con alimentación.

## DEFINICIÓN

La **memoria dinámica de acceso aleatorio** (DRAM, *Dynamic Random-Access Memory*) almacena información utilizando la carga eléctrica de condensadores microscópicos. La celda clásica de un transistor y un condensador fue desarrollada a partir de la idea de Robert Dennard. Su estructura sencilla permite integrar gran cantidad de bits en un chip, por lo que la DRAM se utiliza habitualmente como memoria principal de los ordenadores.

La palabra "dinámica" indica que los estados deben restaurarse periódicamente. Un condensador real pierde carga por mecanismos de fuga, incluso cuando el transistor de acceso se encuentra apagado. Si la carga desciende demasiado, los estados dejan de ser distinguibles.

## CELDA 1T1C

```text
              linea de bit (BL)
                      |
                   [ MOS ] <--- linea de palabra (WL)
                      |
                      o nodo de almacenamiento
                      |
                     | | C
                      |
                  referencia
```

- **Condensador:** almacena el estado mediante la tensión de su nodo respecto a la placa de referencia.
- **Transistor de acceso:** conecta o aísla el nodo de almacenamiento de la línea de bit.
- **Línea de palabra (WL):** controla simultáneamente transistores de acceso de una fila.
- **Línea de bit (BL):** transporta señales de lectura y escritura hacia los circuitos de detección.

El transistor no suministra por sí solo el refresco. Actúa como interruptor controlado; los amplificadores de detección y circuitos de control restauran las cargas.

### REPRESENTACIÓN DE UN BIT

En una celda idealizada, una tensión alta representa `1` y una baja representa `0`. La asignación física puede invertirse en diseños reales. Utilizando un condensador de capacitancia $C_s$, la diferencia de carga entre estados es:

$$\Delta Q=C_s\Delta V$$

> [!example] EJEMPLO
> Sea $C_s=30\ \mathrm{fF}=30\times10^{-15}\ \mathrm F$ y una diferencia entre estados de 1 V. La diferencia de carga es $30\times10^{-15}\ \mathrm C$.
> 
> $$N=\frac{\Delta Q}{e}\approx\frac{30\times10^{-15}}{1.602\times10^{-19}}\approx1.87\times10^5$$
> 
> Son unos 187000 electrones de diferencia de carga equivalente. El valor es ilustrativo; las dimensiones y capacitancias de las celdas reales dependen del diseño.

## ESCRITURA

1. La electrónica establece en la línea de bit la tensión que corresponde al dato.
2. Se activa la línea de palabra, haciendo conducir el transistor de acceso.
3. Se transfiere carga hasta aproximar la tensión del nodo al valor deseado.
4. Se desactiva la línea de palabra y el condensador queda aislado aproximadamente.

Una celda no puede conservar indefinidamente una tensión exacta. La fuga del condensador, del transistor apagado y otras rutas modifica su carga con el tiempo.

## LECTURA POR REPARTO DE CARGA

La línea de bit tiene una capacitancia propia $C_b$, a menudo mayor que la de una celda. Antes de leer, se precarga a una tensión de referencia, frecuentemente cercana a la mitad de la alimentación. Al activar el transistor de acceso, la carga se redistribuye entre condensador y línea de bit.

Para un modelo idealizado con capacitancias respecto a referencias fijas, por conservación de carga:

> [!abstract] FÓRMULA
> 
> $$V_f=\frac{C_s V_s+C_b V_b}{C_s+C_b}$$
> 
> $$\Delta V_b=V_f-V_b=\frac{C_s}{C_s+C_b}(V_s-V_b)$$
> 
> - $C_s$, $V_s$: capacitancia y tensión inicial de la celda.
> - $C_b$, $V_b$: capacitancia y tensión de precarga de la línea de bit.
> - $V_f$: tensión común tras conectar ambas en el modelo ideal.

> [!example] EJEMPLO
> $C_s=30\ \mathrm{fF}$, $C_b=300\ \mathrm{fF}$, $V_b=0.5\ \mathrm V$ y $V_s=1\ \mathrm V$ para un `1`.
> 
> $$\Delta V_b=\frac{30}{330}(1-0.5)\approx0.04545\ \mathrm V$$
> 
> La línea sube a unos 0.545 V. Si $V_s=0\ \mathrm V$, baja a unos 0.455 V. El amplificador de detección debe distinguir cambios de aproximadamente 45 mV respecto a la precarga.
> 
> La tensión del condensador también se ha modificado, por lo que el valor original necesita restaurarse.

## AMPLIFICADOR DE DETECCIÓN Y RESTAURACIÓN

El **amplificador de detección** (*sense amplifier*) compara la señal de bit con una referencia o una línea complementaria. Mediante realimentación positiva amplifica la pequeña diferencia hacia los niveles lógicos completos. Mientras la celda continúa conectada, esa tensión restaura su carga. La información también queda temporalmente disponible en los amplificadores, que actúan como un búfer de fila.

En el nivel del programa, leer una dirección DRAM no borra el contenido. La restauración es parte de las operaciones físicas internas de la memoria.

## REFRESCO

La **retención** de una celda depende de su capacitancia, fugas, temperatura y margen de detección. En una aproximación RC de fuga constante:

$$v(t)=V_0 e^{-t/(R_{\mathrm{fuga}} C_s)}$$

El modelo ayuda a comprender por qué se pierde gradualmente la distinción de estados. Si se modela una corriente de fuga aproximadamente constante, también puede utilizarse $|\Delta V|\approx I_{\mathrm{fuga}}\Delta t/C_s$ durante un intervalo pequeño. Las fugas reales dependen de la tensión y la temperatura, por lo que ninguna de las dos fórmulas es universal.

> [!example] EJEMPLO
> Una celda de 30 fF sufre una fuga ideal constante de 100 fA ($10^{-13}\ \mathrm A$). Si se permite una caída de 0.2 V:
> 
> $$\Delta t=\frac{C_s\Delta V}{I_{\mathrm{fuga}}}=\frac{30\times10^{-15}\times0.2}{10^{-13}}=0.06\ \mathrm s$$
> 
> El modelo predice 60 ms antes de alcanzar esa caída. No es una especificación de refresco: los circuitos reales se diseñan para celdas de distinta retención, condiciones y márgenes.

El controlador ejecuta operaciones periódicas de refresco de filas. Se detectan y restauran sus estados, aunque ningún programa esté leyendo esas direcciones. El refresco consume energía y ocupa parte del tiempo disponible para otras operaciones.

## ORGANIZACIÓN EN FILAS, COLUMNAS Y BANCOS

Una matriz DRAM agrupa muchas celdas en filas y columnas. El decodificador selecciona una fila, los amplificadores detectan sus datos y se seleccionan las columnas necesarias. Los chips modernos organizan varias matrices en bancos, permitiendo solapar algunas operaciones.

```mermaid
flowchart TD
    A[Direccion de fila] --> B[Activar linea de palabra]
    B --> C[Detectar datos de fila]
    C --> D[Buffer de fila y restauracion]
    E[Direccion de columna] --> F[Seleccion de datos]
    D --> F
    F --> G[Interfaz de datos]
```

Las operaciones básicas incluyen **activación** de una fila, lectura o escritura de columnas, y **precarga** para preparar las líneas de bit antes de una nueva activación. La memoria DDR es una familia de DRAM síncrona cuya interfaz transfiere datos en ambos flancos relevantes del reloj de datos; sigue utilizando celdas dinámicas que requieren refresco.

## VENTAJAS Y LIMITACIONES

- Una celda 1T1C es compacta frente a una celda SRAM típica de seis transistores, favoreciendo la densidad.
- Requiere circuitos sensibles capaces de detectar cargas muy pequeñas.
- Necesita refresco periódico y alimentación durante la retención normal.
- Las perturbaciones entre celdas, las fugas y el ruido imponen límites de fiabilidad; los sistemas pueden incorporar códigos de corrección de errores.

> [!note] NOTA
> El refresco de una DRAM no equivale a copiar archivos a un almacenamiento persistente. Si se pierde la alimentación y las cargas dejan de ser distinguibles, el refresco no puede reconstruir datos que ya no están físicamente representados.
