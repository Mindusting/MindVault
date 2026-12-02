---
aliases: [Computer architecture cheat sheet, Chuleta de arquitectura]
author: Mindusting
corrected: false
creationDate: 2026-12-02 04:27:00
headerFile: false
modificationDate: 2026-12-02 04:27:00
rating:
tags: [ComputerArchitecture]
---

# CHULETA DE ARQUITECTURA DE COMPUTADORES

> [!seealso]- MIRA TAMBIÉN
> - [Arquitectura de computadores](computer_architecture.md)
> - [Chuleta de binario y circuitos](../binary/binary_cheatsheet.md)
> - [Ejercicios de arquitectura](computer_architecture_exercises.md)

> [!info] CONCEPTOS IMPORTANTES
> - Identificar siempre qué mide cada variable y si las direcciones identifican bytes o palabras.
> - Distinguir bits de bytes, latencia de caudal y frecuencia de reloj de instrucciones por segundo.
> - Las fórmulas dependen del modelo de hardware; no suponen paralelismo salvo que se indique.

## FUNDAMENTOS

- **Arquitectura:** repertorio, registros visibles, direccionamiento y comportamiento que observa el programador.
- **Organización:** implementación mediante circuitos, unidades funcionales y conexiones.
- **Von Neumann:** datos e instrucciones en memoria, direcciones y ejecución controlada por el programa.
- **CPU:** unidad de control, ALU y registros.
- **PC:** dirección de instrucción; **IR:** instrucción en curso; **MAR:** dirección de memoria; **MDR:** dato de memoria.
- **Ciclo de instrucción:** búsqueda -> decodificación -> ejecución -> comprobación de interrupciones (modelo simplificado).

Ver [Sistemas de información](computer_systems.md), [Von Neumann](von_neumann_architecture.md) y [Ciclo de instrucción](instruction_cycle.md).

## BUSES Y RENDIMIENTO

| MAGNITUD                 | EXPRESIÓN        |
|:------------------------ |:---------------- |
| Período                  | $T=1/f$          |
| Caudal teórico (B/s)     | $R=(w/8)fk$      |
| Caudal efectivo          | $R=d/t$          |
| Ocupación por peticiones | $U=rt_b$         |
| Tiempo de CPU            | $t=I\cdot CPI/f$ |

- $w$: bits por transferencia; $k$: transferencias por ciclo; $d$: bytes útiles; $t$: segundos totales; $r$: peticiones por segundo; $t_b$: segundos de ocupación por petición; $I$: instrucciones; $CPI$: ciclos medios por instrucción.
- Arbitraje: quién usa el bus. Temporización: cuándo se intercambian señales.
- Triestado: 0, 1 o alta impedancia; un único emisor activo por línea compartida.

Ver [Rendimiento de buses](bus_performance.md) y [Arbitraje](bus_arbitration_and_timing.md).

## MEMORIA

### CAPACIDAD Y CHIPS

- $N\times m$ bits: N posiciones de m bits cada una.
- Capacidad en bytes: $C=Nm/8$.
- Bits de dirección: $a=\lceil\log_2N\rceil$.
- Para ampliar anchura, conectar datos de chips en paralelo; para ampliar profundidad, añadir bancos y seleccionar uno por dirección.
- Con tamaños divisibles: chips por banco = ancho objetivo / ancho de chip; bancos = posiciones objetivo / posiciones de chip.
- Tiempo de acceso: espera para obtener un dato. Tiempo de ciclo: intervalo mínimo entre operaciones.
- SRAM: volátil, sin refresco mientras tiene alimentación. DRAM: volátil, necesita refresco. Flash: no volátil, reprogramable con restricciones de borrado y escritura.

### CACHÉ

Para una caché de C bytes de datos, líneas de B bytes y V vías:

$$L=C/B\qquad S=L/V$$

- L: líneas. S: conjuntos. Directa: V=1. Totalmente asociativa: S=1.
- Para potencias de dos y direcciones de byte de a bits: desplazamiento $b=\log_2 B$; índice $s=\log_2 S$; etiqueta $a-b-s$.
- Bloque de una dirección x: $\lfloor x/B\rfloor$; conjunto: bloque módulo S.
- Tasa de aciertos: $h=N_{aciertos}/N_{accesos}$.
- Tiempo medio: $t_a=t_c+(1-h)P$ si P es penalización adicional; $t_a=ht_c+(1-h)t_f$ si $t_f$ incluye toda la latencia del fallo.
- Reemplazo: FIFO, LRU u otros. Escritura: write-through o write-back; asignación al fallar: write-allocate o no-write-allocate.

### DISCO MAGNÉTICO

- Capacidad: superficies por cilindros por sectores/pista por bytes/sector.
- Frecuencia de rotación: rpm/60. Espera rotacional media: 30/rpm segundos.
- Tiempo total: búsqueda + espera rotacional + transferencia.

Ver [Unidad de memoria](memory/memory.md), [Correspondencia de caché](memory/cache_mapping.md) y [Capacidad de discos](memory/disk_capacity_and_transfer.md).

## ENTRADA Y SALIDA

| TÉCNICA                | QUIÉN TRANSFIERE DATOS                            |
|:---------------------- |:------------------------------------------------- |
| E/S por programa       | CPU comprueba estado y mueve datos                |
| E/S por interrupciones | CPU atiende cuando recibe aviso                   |
| DMA                    | Controlador transfiere entre periférico y memoria |
| Procesador de E/S      | Ejecuta instrucciones propias de E/S              |

- E/S mapeada en memoria comparte espacio de direcciones; E/S aislada usa un espacio diferente.
- DMA por ráfaga ocupa el bus durante un bloque; robo de ciclos intercala accesos; modo transparente usa intervalos libres según el modelo.
- Servicio de interrupciones: si hay r solicitudes/s, I instrucciones por servicio y CPI medio, $U=rI\cdot CPI/f$. Si U supera 1, la demanda excede la capacidad de CPU incluso sin otras tareas.

Ver [Entrada y salida](input_output/input_output.md).

## MIPS32 CLÁSICO

| TIPO | CAMPOS (BITS)                                |
|:---- |:-------------------------------------------- |
| R    | opcode 6, rs 5, rt 5, rd 5, shamt 5, funct 6 |
| I    | opcode 6, rs 5, rt 5, inmediato 16           |
| J    | opcode 6, destino 26                         |

- 32 registros de 32 bits; `$zero` siempre vale 0.
- `add/sub`: detectan desbordamiento con signo; `addu/subu`: resultado módulo $2^{32}$.
- `lb/lh`: extensión de signo; `lbu/lhu`: extensión con ceros; `lw`: carga de palabra.
- `sb/sh/sw`: escriben 1, 2 y 4 bytes respectivamente.
- Dirección efectiva de carga/almacenamiento: registro base + inmediato extendido con signo.
- `beq/bne`: destino $PC+4+4\cdot\operatorname{signext}(imm)$ en el modelo clásico.
- `j/jal`: destino formado por los 4 bits altos de PC+4 y el campo de 26 bits seguido de dos ceros; `jr` obtiene destino de un registro.
- Las pseudoinstrucciones (`li`, `la`, `move`, etc.) pueden expandirse a otras instrucciones.

Ver [Ensamblador MIPS](mips/mips.md).

## UNIDAD DE CONTROL

- **Cableada:** lógica combinacional y secuencial genera señales según el estado, el opcode y las condiciones.
- **Microprogramada:** memoria de control almacena palabras que especifican microórdenes.
- **Microoperación:** acción elemental sobre datos; **microorden:** señal que la provoca; **microinstrucción:** palabra que agrupa microórdenes y, según formato, información de secuencia.
- **RDC:** dirección de memoria de control; **RDMc:** registro que recibe la palabra de control (nomenclatura variable).
- Secuenciamiento explícito: dirección siguiente incluida en la palabra. Implícito: normalmente dirección consecutiva, salvo bifurcación o despacho.
- Horizontal: señales representadas directamente, permite paralelismo y palabras anchas. Vertical: campos codificados, necesita decodificación y limita ciertas combinaciones.
- Para N palabras de control de w bits: capacidad $Nw$ bits, ancho de microdirección $\lceil\log_2N\rceil$.

Ver [Organización de CPU](cpu/cpu.md) y [Microprogramación](cpu/microprogramming/microprogramming.md).
