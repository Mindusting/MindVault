---
aliases: [Interrupts, Interrupt service routine]
author: Mindusting
corrected: false
creationDate: 2026-12-01 08:38:10
headerFile: false
modificationDate: 2026-12-01 08:59:30
rating: 
tags: [ComputerArchitecture]
---

# INTERRUPCIONES

> [!seealso]- MIRA TAMBIÉN
> - [Ciclo de instrucción](instruction_cycle.md)
> - [Arbitraje del bus](bus_arbitration_and_timing.md)

> [!important] CONCEPTOS IMPORTANTES
> - Una interrupción permite atender un evento sin comprobar continuamente un dispositivo.
> - El contexto necesario se conserva para poder reanudar la ejecución.
> - La latencia depende de la CPU, las prioridades y el estado de habilitación.

## DEFINICIÓN

Una **interrupción** es un mecanismo que transfiere el control de la CPU a una rutina encargada de atender un evento. Permite, por ejemplo, que la CPU ejecute otras instrucciones mientras un periférico lento trabaja y que lo atienda cuando requiere servicio.

## TIPOS DE EVENTOS

| TIPO                | EJEMPLO                                  |
|:------------------- |:---------------------------------------- |
| E/S                 | Un controlador termina una transferencia |
| Temporizador        | Vence un intervalo programado            |
| Fallo de hardware   | Se detecta un error de memoria           |
| Evento del programa | Una instrucción produce una excepción    |

> [!note] NOTA
> En terminología más precisa, las interrupciones externas suelen ser asíncronas respecto al programa, mientras que las excepciones provocadas por la instrucción son síncronas. La clasificación general de mecanismos de atención de eventos puede agruparlas, pero no son idénticas.

## CICLO DE INTERRUPCIÓN

En el modelo básico, al terminar una instrucción la CPU comprueba si hay una interrupción pendiente y si puede atenderla.

1. Completa la instrucción actual cuando corresponde al modelo de interrupción precisa.
2. Guarda el PC de retorno y el estado necesario (por hardware y/o software).
3. Selecciona la rutina de servicio de interrupción (ISR).
4. Ejecuta la ISR, atiende y reconoce el evento.
5. Restaura el contexto necesario y ejecuta el retorno de interrupción.

```text
Programa:   I1 -> I2 -> I3 -------------> I4 -> I5
                         |                 ^
                         v                 |
                       ISR -> servicio -> retorno
```

## INTERRUPCIONES MÚLTIPLES

Si llegan varios eventos, el sistema puede bloquear temporalmente nuevas interrupciones durante la rutina o permitir que una de prioridad superior interrumpa una de prioridad inferior. Las rutinas anidadas requieren guardar correctamente el contexto de cada nivel.

## COMPARACIÓN CON LA ESPERA ACTIVA

> [!example] EJEMPLO
> Un dispositivo tarda 5 ms en preparar un dato. Con una espera activa, la CPU podría dedicar ese tiempo a consultar repetidamente su estado. Con interrupciones, puede realizar trabajo independiente y atender el dispositivo cuando avise. El mecanismo tiene un coste por guardar contexto y ejecutar la rutina, por lo que no siempre es el más eficiente para eventos extremadamente frecuentes.

## EJERCICIOS

1. ¿Por qué se debe guardar el contador de programa?
2. ¿Qué riesgo existe si una rutina interrumpe a otra sin guardar los registros que modifica?

## HABILITACIÓN Y ENMASCARAMIENTO

Las interrupciones enmascarables pueden habilitarse o deshabilitarse de forma global o selectiva. Una interrupción pendiente puede mantenerse registrada hasta ser atendida, dependiendo del hardware. Algunas interrupciones no enmascarables se reservan para eventos especiales. Deshabilitar interrupciones no equivale necesariamente a cancelar el evento que las originó.
