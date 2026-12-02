---
aliases: ["Memoria estática de acceso aleatorio (SRAM)"]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-01 07:07:36
rating:
tags: [Memory]
---

# MEMORIA ESTÁTICA DE ACCESO ALEATORIO (SRAM)

> [!seealso]- MIRA TAMBIÉN
> - [Memoria dinámica de acceso aleatorio (DRAM)](dram.md)
> - [Transistores MOSFET](../electronics/mosfets.md)
> - [Transistores CMOS y puerta NAND](../../computer_science/binary/logic/cmos_nand.md)
> - [Lógica secuencial](../../computer_science/binary/components/sequential_logic.md)
> - [Características de los dispositivos de memoria](memory_characteristics.md)

> [!important] CONCEPTOS IMPORTANTES
> - Una SRAM convencional conserva su estado mediante un circuito biestable.
> - No necesita refresco periódico mientras mantenga alimentación adecuada.
> - La celda CMOS típica utiliza seis transistores (6T).
> - Estática no significa no volátil.

## DEFINICIÓN

La **memoria estática de acceso aleatorio** (SRAM, *Static Random-Access Memory*) almacena cada bit mediante un circuito que posee dos estados eléctricos estables mientras esté alimentado. Es un complemento útil al estudio de DRAM, pues permite comprender por qué existen memorias rápidas de menor densidad y memorias dinámicas de gran capacidad.

## CELDA BIESTABLE DE DOS INVERSORES

Dos inversores conectados de forma realimentada constituyen un elemento biestable. La salida de cada uno alimenta la entrada del otro. Cuando un nodo está alto, el otro queda bajo y la realimentación mantiene la relación.

```text
+------[ NOT ]------+
|                   |
o Q             Qbar o
|                   |
+------[ NOT ]------+
(inversores en sentidos opuestos)
```

En CMOS, cada inversor utiliza normalmente un nMOS y un pMOS. Con otros dos transistores de acceso se obtiene una celda **6T** clásica. Los nodos internos complementarios se conectan a las líneas de bit cuando se activa la línea de palabra.

```text
 BL --[acceso]-- Q  <----> Qbar --[acceso]-- BLbar
          ^         par inversor       ^
          |         realimentado       |
          +----------- WL -------------+
```

## ESCRITURA Y LECTURA

### ESCRITURA

El circuito de escritura establece niveles complementarios en las líneas de bit. Al activar la línea de palabra, las señales externas fuerzan el circuito hacia el estado deseado. Tras aislar la celda, la realimentación mantiene ese estado.

### LECTURA

Se preparan las líneas de bit y se conecta temporalmente la celda. Su estado produce una diferencia de señal entre ambas líneas, que se detecta mediante un amplificador. Una celda correctamente diseñada conserva su estado durante la lectura; debe dimensionarse para evitar que la conexión a las líneas de bit altere involuntariamente sus nodos internos.

## RETENCIÓN Y CONSUMO

La realimentación compensa las pequeñas perturbaciones sin necesidad de refrescar periódicamente la carga como en DRAM. Sin alimentación, los niveles internos dejan de mantenerse y el dato termina perdiéndose. SRAM sigue siendo memoria volátil.

En CMOS ideal, los inversores no necesitan una corriente continua grande para mantener sus niveles estáticos, pero en dispositivos reales hay fugas y consumo dinámico durante el acceso y la conmutación. También se necesita energía para circuitos de direccionamiento, detección y control.

## SRAM FRENTE A DRAM

| PROPIEDAD                    | SRAM 6T                           | DRAM 1T1C                     |
|:---------------------------- |:--------------------------------- |:----------------------------- |
| Estado físico                | Circuito biestable                | Carga en condensador          |
| Componentes por celda típica | 6 transistores                    | 1 transistor + 1 condensador  |
| Refresco                     | No                                | Sí                            |
| Lectura                      | Normalmente no destructiva        | Destructiva, con restauración |
| Densidad relativa            | Menor                             | Mayor                         |
| Aplicación típica            | Caché y memorias internas rápidas | Memoria principal             |

> [!example] EJEMPLO CONCEPTUAL
> Para almacenar 1024 bits, una matriz idealizada SRAM 6T contiene 6144 transistores en sus celdas. Una matriz DRAM 1T1C contiene 1024 transistores y 1024 condensadores. Ambas necesitan además decodificadores, amplificadores y circuitos de control. El recuento no determina por sí solo el área real del chip, pero ilustra la diferencia estructural.

## RELACIÓN CON LÓGICA SECUENCIAL

El circuito biestable muestra cómo se pasa de puertas lógicas combinacionales a memoria: la realimentación permite que el estado presente dependa de un estado anterior, no solo de las entradas instantáneas. Esta relación se estudia desde el punto de vista de la lógica digital en [Lógica secuencial](../../computer_science/binary/components/sequential_logic.md). Una celda SRAM no es necesariamente idéntica a un flip-flop con reloj utilizado en registros; comparten el principio general de almacenar estados eléctricos estables.
