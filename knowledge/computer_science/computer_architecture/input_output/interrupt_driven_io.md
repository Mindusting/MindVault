---
aliases: [Interrupt-driven I/O, PIC]
author: Mindusting
corrected: false
creationDate: 2026-12-01 10:35:01
headerFile: false
modificationDate: 2026-12-01 11:53:03
rating: 
tags: [ComputerArchitecture]
---

# E/S POR INTERRUPCIONES

> [!seealso]- MIRA TAMBIÉN
> - [Interrupciones](../interrupts.md)
> - [Controladores](io_controllers.md)
> - [Arbitraje de bus](../bus_arbitration_and_timing.md)

> [!important] CONCEPTOS IMPORTANTES
> - El periférico solicita servicio cuando está preparado.
> - Identificar la fuente y resolver prioridades son problemas distintos.
> - El PIC reúne, enmascara y prioriza peticiones.

## DEFINICIÓN

La **E/S por interrupciones** evita que la CPU tenga que consultar continuamente el estado de cada dispositivo. La CPU inicia o habilita la operación y continúa ejecutando otro trabajo. Cuando el periférico necesita servicio, su controlador activa una petición de interrupción.

```text
CPU: iniciar -> otro trabajo -> atender ISR -> reanudar
                                  ^
E/S:       preparar dato ---------+ (IRQ)
```

## SECUENCIA DE ATENCIÓN

1. El controlador activa IRQ (*interrupt request*).
2. La CPU acepta la petición cuando su estado lo permite, normalmente en un límite de instrucción en el modelo de interrupción precisa.
3. Se conserva el contexto requerido y se identifica la fuente; en algunos sistemas la CPU emite INTA (*interrupt acknowledge*).
4. La rutina de servicio (ISR) transfiere el dato o procesa el evento y reconoce su causa.
5. Se restaura el estado y se retorna al programa interrumpido.

La CPU sigue participando en la transferencia ordinaria de datos. La interrupción elimina la consulta continua, no el trabajo de leer y escribir cada dato cuando esa es la técnica elegida.

## CLASIFICACIÓN

| CRITERIO         | TIPOS                                                     |
|:---------------- |:--------------------------------------------------------- |
| Origen           | Interna (excepción síncrona) o externa (evento asíncrono) |
| Número de líneas | Una línea compartida o varias líneas                      |
| Control          | Enmascarable o no enmascarable                            |
| Identificación   | Encuesta, encadenamiento, hardware paralelo               |
| Niveles          | Único nivel o múltiples niveles de prioridad              |

El enmascaramiento individual habilita o deshabilita fuentes específicas. El enmascaramiento por nivel permite aceptar peticiones según su prioridad respecto al nivel actual. No toda petición pendiente se acepta inmediatamente.

## IDENTIFICACIÓN DE LA FUENTE

### ENCUESTA (POLLING DE INTERRUPCIONES)

Varios dispositivos comparten una línea de petición. Cuando se activa, la CPU ejecuta una rutina que consulta los registros de estado de los posibles controladores hasta encontrar el solicitante. El orden de consulta puede establecer prioridad. Es diferente del polling continuo: solo se inicia la encuesta al recibir la interrupción.

### ENCADENAMIENTO (DAISY CHAIN)

La señal de reconocimiento se propaga en serie por los controladores. El primero que tenga una petición pendiente la captura, puede colocar su vector en el bus y no deja pasar el reconocimiento a los siguientes.

```text
IRQ (compartida) <--- D0, D1, D2
CPU INTA ---> D0 ---> D1 ---> D2
              alta           baja prioridad
```

Si D1 y D2 solicitan a la vez y D0 no solicita, D1 recibe el reconocimiento. D2 tendrá que esperar. La prioridad fija puede provocar inanición si los dispositivos anteriores solicitan servicio continuamente.

### HARDWARE PARALELO

Cada fuente activa un bit de un registro de peticiones. Un registro de máscara y un codificador de prioridad determinan cuál se debe atender. El controlador puede producir directamente el vector correspondiente. Consume más hardware, pero evita recorrer una cadena larga.

## INTERRUPCIONES ANIDADAS

Si hay un solo nivel, se termina una ISR antes de aceptar otra. Con varios niveles puede permitirse que una ISR de mayor prioridad interrumpa a una de menor prioridad. El contexto debe guardarse por separado para cada nivel.

> [!example] EJEMPLO
> Una ISR de prioridad 2 está ejecutándose y llega una petición de prioridad 5 (en este ejemplo, un número mayor significa prioridad superior). Se suspende la primera, se ejecuta la de prioridad 5 y se vuelve a la de prioridad 2. Finalmente se reanuda el programa principal. Una petición de prioridad 1 permanece pendiente hasta que pueda ser aceptada.

## CONTROLADOR DE INTERRUPCIONES (PIC)

Un **PIC** (*programmable interrupt controller*) recibe múltiples IRQ, mantiene peticiones y máscaras, resuelve prioridades y notifica a la CPU. En un sistema vectorizado puede proporcionar un número de vector que identifica la rutina o su entrada en una tabla de vectores.

## COSTE DE SERVICIO

Si llegan $f$ interrupciones por segundo y cada servicio consume $t_s$ segundos de CPU, la fracción de tiempo de servicio es aproximadamente $f t_s$, suponiendo que las peticiones pueden atenderse. Con 5000 eventos/s de 10 us se consume el 5 % del tiempo de CPU. Si el resultado llega a 1, no queda tiempo para otras tareas; puede ser necesario agrupar eventos o utilizar DMA.
