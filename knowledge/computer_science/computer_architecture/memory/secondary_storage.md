---
aliases: [Secondary storage]
author: Mindusting
corrected: false
creationDate: 2026-12-01 10:35:01
headerFile: false
modificationDate: 2026-12-01 11:41:49
rating: 
tags: [ComputerArchitecture]
---

# ALMACENAMIENTO SECUNDARIO

> [!seealso]- MIRA TAMBIÉN
> - [Jerarquía de memoria](memory_hierarchy.md)
> - [Discos duros](../../../physics/memory/hard_disk_drives.md)
> - [Memoria flash](../../../physics/memory/flash_memory.md)

> [!important] CONCEPTOS IMPORTANTES
> - La memoria secundaria conserva grandes volúmenes de datos de forma persistente.
> - El tiempo de un HDD incluye búsqueda, latencia rotacional y transferencia.
> - Un SSD no tiene latencia mecánica de búsqueda, pero sí latencias electrónicas y de gestión.

## DISCOS MAGNÉTICOS

Un HDD contiene platos giratorios cuyas superficies registran información magnética. La cabeza se posiciona sobre la pista y espera a que el sector pase bajo ella. En funcionamiento normal las cabezas de discos duros modernos no rozan la superficie.

| TÉRMINO  | SIGNIFICADO                                                                                  |
|:-------- |:-------------------------------------------------------------------------------------------- |
| Pista    | Trayectoria aproximadamente circular sobre una superficie                                    |
| Sector   | División de una pista que almacena datos                                                     |
| Cilindro | Conjunto de pistas del mismo radio en distintas superficies, en el modelo geométrico clásico |

> [!abstract] TIEMPO DE ACCESO
> Para velocidad de giro $v$ en revoluciones por minuto (rpm):
> 
> $$T_{rev}=\frac{60}{v}\ \mathrm{s}$$
> 
> Si el sector buscado está uniformemente distribuido respecto a la posición actual:
> 
> $$t_{rot}=\frac{T_{rev}}{2}$$
> 
> $$t_{total}=t_{busqueda}+t_{rot}+t_{transferencia}$$
> 
> Se omiten aquí tiempos de controlador y colas.

> [!example] EJEMPLO
> Un disco de 7200 rpm tiene período de 8.33 ms y latencia rotacional media de 4.17 ms. Si el posicionamiento tarda 6 ms y la transferencia 0.2 ms, el acceso medio aproximado es 10.37 ms.

## DISCOS ÓPTICOS

Un láser lee cambios en la respuesta óptica de una superficie. CD, DVD y Blu-ray utilizan distintas geometrías y tecnologías. Los soportes de solo lectura, grabables una vez y regrabables se diferencian en la forma de representar las marcas. Son almacenamiento externo no volátil; el acceso incluye posicionamiento y rotación.

## FLASH Y SSD

La flash es una memoria semiconductor reprogramable que conserva información sin alimentación. Los SSD agrupan chips de flash y un controlador que traduce las direcciones lógicas, gestiona errores y reparte escrituras. La flash NAND suele leerse y programarse por páginas y borrarse por bloques; sobrescribir un dato no equivale a cambiar arbitrariamente un byte de SRAM.

## COMPARACIÓN

| SOPORTE | ACCESO              | PARTICULARIDAD                                               |
|:------- |:------------------- |:------------------------------------------------------------ |
| Cinta   | Secuencial          | Adecuada para archivo y grandes transferencias secuenciales  |
| HDD     | Directo             | Latencia mecánica de búsqueda y giro                         |
| Óptico  | Directo             | Lectura mediante láser                                       |
| SSD     | Por bloques lógicos | Sin partes móviles en el almacenamiento; controlador y flash |

Las interfaces y controladores presentan los datos de forma que el sistema operativo no necesita conocer la geometría física exacta. La capacidad calculada a partir de cilindros, cabezas y sectores solo es válida para un modelo con geometría uniforme; los HDD reales pueden usar grabación por zonas y traducción de direcciones.
