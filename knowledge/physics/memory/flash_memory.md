---
aliases: ["Memoria flash"]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-01 07:04:17
rating:
tags: [Memory]
---

# MEMORIA FLASH

> [!seealso]- MIRA TAMBIÉN
> - [Fundamentos físicos de las memorias](memory.md)
> - [Características de los dispositivos de memoria](memory_characteristics.md)
> - [Transistores MOSFET](../electronics/mosfets.md)
> - [Efecto túnel cuántico](../electronics/quantum_tunneling.md)
> - [Portadores calientes](../electronics/hot_carriers.md)
> - [Memoria dinámica de acceso aleatorio (DRAM)](dram.md)

> [!important] CONCEPTOS IMPORTANTES
> - La flash es memoria no volátil basada en el almacenamiento de carga en estructuras aisladas.
> - La carga almacenada modifica la tensión umbral de una celda transistor.
> - Programación y borrado transfieren carga mediante mecanismos como túnel e inyección de portadores calientes.
> - Más bits por celda requieren distinguir más intervalos de tensión umbral.

## DEFINICIÓN

La **memoria flash** es un tipo de memoria semiconductor no volátil que conserva datos mediante estados de carga eléctrica en una estructura aislada dentro de la celda. La carga almacenada cambia las condiciones necesarias para que el transistor conduzca. Es la base de muchos SSD, tarjetas de memoria y unidades USB.

A diferencia de DRAM, no se basa en mantener continuamente la carga de un condensador conectado a circuitos de refresco. La barrera aislante de la celda limita la fuga durante la retención normal. En muchas tecnologías se utiliza una **puerta flotante** (*floating gate*) conductora; otras utilizan una **trampa de carga** (*charge trap*) en material dieléctrico. Ambas modifican eléctricamente el umbral del transistor.

## CELDA DE PUERTA FLOTANTE

La estructura clásica se parece a un MOSFET de puerta aislada, pero añade un electrodo conductor completamente rodeado de aislante entre la puerta de control y el canal.

```text
     puerta de control (G)
     =====================
           aislante
      [ puerta flotante ]
           aislante
  S                          D
[ N+ ]                    [ N+ ]
+------------------------------+
|          sustrato P          |
+------------------------------+
```

La puerta flotante no tiene un terminal conductor directamente conectado al exterior. Si se introducen electrones, quedan retenidos mientras la barrera impida su salida con probabilidad suficientemente alta. La puerta de control sigue modificando el campo del canal, pero debe compensar también la carga almacenada.

## TENSIÓN UMBRAL Y ESTADO LÓGICO

En una celda nMOS de puerta flotante, introducir carga negativa tiende a elevar la tensión de puerta de control necesaria para formar el canal. En una aproximación capacitiva, el desplazamiento del umbral puede expresarse como:

$$\Delta V_{th}\approx-\frac{\Delta Q_{FG}}{C_{CG}}$$

$\Delta Q_{FG}$ es el cambio de carga con signo de la puerta flotante y $C_{CG}$ la capacitancia de acoplamiento efectiva con la puerta de control. La relación es un modelo electrostático simplificado; la arquitectura real determina el acoplamiento total.

```text
Estado borrado         | Estado programado
menos electrones       | mas electrones atrapados
umbral menor           | umbral mayor
         |             |           |
---------+-------------+-----------+------> Vth
                 umbral de lectura
```

En una convención frecuente de flash SLC, el estado borrado (umbral bajo) representa `1` y el programado (umbral alto) representa `0`. Esta asignación es un convenio; lo esencial es que los estados se puedan distinguir.

> [!example] EJEMPLO CONCEPTUAL
> Dos estados tienen umbrales de 1 V y 3 V. Una lectura ideal con la puerta a 2 V permite que conduzca el estado de umbral menor, pero no el de umbral mayor. El sensor de corriente distingue los estados sin extraer la carga almacenada. Las tensiones son ilustrativas y no corresponden a un procedimiento de programación de un chip real.

## PROGRAMACIÓN, BORRADO Y LECTURA

### PROGRAMACIÓN

Se aplican campos eléctricos adecuados para transferir electrones a la región de almacenamiento. Según el diseño, pueden utilizarse inyección de portadores calientes o efecto túnel (por ejemplo, Fowler-Nordheim). El nuevo estado modifica la tensión umbral.

### BORRADO

Se aplican condiciones eléctricas que permiten retirar carga almacenada o modificarla hacia el estado de borrado. La barrera aislante no desaparece: bajo campos intensos cambia la probabilidad de transferencia de carga. El borrado no consiste simplemente en desconectar la alimentación.

### LECTURA

El circuito aplica tensiones de referencia y determina si la celda conduce. Esto permite estimar su intervalo de tensión umbral. Normalmente no se pretende transferir carga a través del aislante durante la lectura, por lo que es no destructiva en el funcionamiento previsto. Muchas lecturas o accesos pueden causar perturbaciones acumuladas, que la controladora debe gestionar.

## NAND Y NOR FLASH

Los nombres NAND y NOR describen la organización de las conexiones de las celdas, relacionada con las redes de transistores de esas funciones lógicas.

- **NOR flash:** permite acceder a celdas con una conexión de lectura más directa; es útil en aplicaciones de lectura aleatoria y ejecución de código en memoria, según arquitectura.
- **NAND flash:** organiza celdas en cadenas conectadas en serie, lo que favorece una gran densidad. Se usa ampliamente para almacenamiento masivo.

Una cadena NAND se lee seleccionando la celda deseada y haciendo conductoras las otras mediante las condiciones de lectura apropiadas. La corriente de cadena permite determinar si la celda seleccionada conduce. En NAND, los datos se organizan habitualmente en **páginas** de lectura y programación y **bloques** de borrado. No se puede asumir que escribir un único byte físico sea tan sencillo como cambiar un bit de SRAM.

> [!note] NOTA
> La puerta NAND CMOS de un circuito lógico y la memoria NAND flash no son el mismo dispositivo. El nombre describe una semejanza en la organización eléctrica de transistores, no una operación NAND aplicada a todos los datos almacenados.

## BITS POR CELDA

Si se distinguen varios intervalos de tensión umbral, cada celda puede representar más de un bit.

| TIPO                          | BITS POR CELDA | ESTADOS DISTINGUIBLES |
|:----------------------------- | --------------:| ---------------------:|
| SLC (Single-Level Cell)       |              1 |                     2 |
| MLC (uso habitual del nombre) |              2 |                     4 |
| TLC (Triple-Level Cell)       |              3 |                     8 |
| QLC (Quad-Level Cell)         |              4 |                    16 |

MLC también puede utilizarse en sentido general para celdas multinivel. Los intervalos de tensión no son puntos matemáticos exactos: existen distribuciones de umbral, ruido y márgenes de separación. Con más bits por celda se puede aumentar la capacidad por área, pero los circuitos necesitan distinguir más niveles y programarlos con mayor precisión.

> [!example] EJEMPLO
> En una matriz de 1000000 celdas físicas, SLC permitiría almacenar 1000000 bits en el modelo ideal y TLC, 3000000 bits. La capacidad útil real es menor por reserva de celdas, códigos de corrección, gestión de defectos y metadatos.

## RETENCIÓN, DESGASTE Y CONTROLADORA

Cada ciclo de programación y borrado somete al dieléctrico y sus interfaces a estrés eléctrico. Pueden generarse defectos o quedar atrapadas cargas, modificando la distribución de tensiones umbral. La retención puede empeorar con el desgaste y con condiciones térmicas desfavorables.

Los controladores de almacenamiento suelen utilizar:

- **Corrección de errores (ECC):** permite recuperar datos aun con determinados errores de lectura.
- **Nivelación de desgaste (*wear leveling*):** distribuye operaciones entre regiones físicas.
- **Gestión de bloques y direcciones:** asigna direcciones lógicas a páginas físicas, reubica datos y recupera bloques que ya no contienen páginas válidas.

La memoria no volátil no es eterna. Sus límites de retención y resistencia a ciclos dependen de la tecnología, historial de uso y condiciones ambientales. Un SSD combina chips de memoria flash, controladora y otros circuitos; flash es el medio físico, no el dispositivo completo.

## COMPARACIÓN CON DRAM

| PROPIEDAD                   | FLASH                                      | DRAM                            |
|:--------------------------- |:------------------------------------------ |:------------------------------- |
| Estado                      | Carga aislada que modifica umbral          | Carga en condensador de acceso  |
| Alimentación para retención | No                                         | Sí                              |
| Refresco normal             | No periódico como DRAM                     | Sí                              |
| Escritura                   | Transferencia de carga a través de barrera | Carga/descarga por transistor   |
| Borrado                     | Operación específica (bloques en NAND)     | Sobrescritura eléctrica directa |
| Aplicación típica           | Almacenamiento persistente                 | Memoria principal               |
