---
aliases: ["Portadores calientes"]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-01 07:08:16
rating:
tags: [Electronics]
---

# PORTADORES CALIENTES

> [!seealso]- MIRA TAMBIÉN
> - [Transistores MOSFET](mosfets.md)
> - [Semiconductores y uniones PN](semiconductors.md)
> - [Efecto túnel cuántico](quantum_tunneling.md)
> - [Memoria flash](../memory/flash_memory.md)

> [!important] CONCEPTOS IMPORTANTES
> - Un portador caliente tiene energía superior a la característica del equilibrio térmico de la red.
> - Los campos eléctricos fuertes pueden acelerar electrones o huecos.
> - La inyección de portadores calientes puede crear o cargar trampas en el dieléctrico y su interfaz.
> - El fenómeno puede degradar un MOSFET, aunque también se aprovecha en algunas memorias programables.

## DEFINICIÓN

Los **portadores calientes** son electrones o huecos cuya distribución de energía se encuentra fuera del equilibrio térmico con la red cristalina. No significa necesariamente que todo el dispositivo esté a una temperatura elevada; el término hace referencia a la energía de los portadores.

Un campo eléctrico acelera una carga entre interacciones con el material. Cuando el campo es suficientemente intenso, algunos portadores pueden adquirir más energía que la que pierden en sus colisiones y presentar una distribución energética muy diferente de la de equilibrio.

## ORIGEN EN UN MOSFET

En un MOSFET, especialmente cerca del drenador bajo determinadas polarizaciones, pueden aparecer grandes gradientes de potencial en regiones muy pequeñas. Los portadores adquieren energía cinética y pueden desencadenar procesos como la ionización por impacto y la inyección hacia el dieléctrico de puerta.

```text
       puerta y aislante
       =================
                      ^ posible inyeccion
 S -- canal --------->| D
              campo intenso
```

La energía que gana una carga de magnitud $e$ al atravesar una diferencia de potencial $\Delta V$ sin pérdidas tiene magnitud $e|\Delta V|$. En el semiconductor real, las colisiones y la distribución del campo determinan la energía que conserva entre interacciones.

> [!example] EJEMPLO CONCEPTUAL
> Un electrón acelerado sin pérdidas por una diferencia de potencial de 3 V adquiriría 3 eV de energía. Esto no implica que todos los electrones de un transistor sometido a 3 V posean 3 eV adicionales: sufren interacciones con la red cristalina y no recorren todos la misma trayectoria.

## DEGRADACIÓN POR PORTADORES CALIENTES

Un portador suficientemente energético puede quedar atrapado en defectos del aislante o inducir daños en la interfaz entre aislante y semiconductor. La acumulación de estos efectos durante la operación modifica las características eléctricas del transistor.

- **Desplazamiento de tensión umbral:** la carga atrapada modifica el campo que controla el canal.
- **Reducción de movilidad o transconductancia:** los defectos dificultan el transporte y la respuesta a la puerta.
- **Variaciones de corriente:** la corriente de conducción y las fugas pueden cambiar.
- **Pérdida de fiabilidad:** un dispositivo puede dejar de cumplir sus especificaciones aun sin sufrir una rotura instantánea.

En un modelo capacitivo elemental, una variación de densidad de carga atrapada $\Delta Q'$ puede producir un cambio de magnitud del orden de $|\Delta V_{th}|\approx |\Delta Q'|/C_{\mathrm{ox}}$, con $C_{\mathrm{ox}}$ en $\mathrm{F/m^2}$. El signo y el efecto exacto dependen del tipo, posición y naturaleza de la carga.

## DIFERENCIA CON EL CALENTAMIENTO POR EFECTO JOULE

El efecto Joule transfiere energía de los portadores al material, aumentando su energía térmica. Los portadores calientes describen un estado de no equilibrio en el que parte de los portadores tiene energía elevada antes de transferirla a la red. Pueden coexistir ambos fenómenos, pero no son equivalentes.

## APLICACIÓN A MEMORIAS

La inyección de portadores calientes puede ser perjudicial en transistores lógicos, pero en ciertas memorias flash se utiliza de forma controlada para transferir electrones a una puerta flotante. En otras arquitecturas predomina el efecto túnel para programar y borrar. Ambos mecanismos alteran la carga de una región aislada y con ello la tensión umbral.

> [!note] NOTA
> Una carga atrapada no es necesariamente una nueva impureza química introducida en el cristal. Puede tratarse de carga en defectos existentes o generados durante el estrés eléctrico. La fiabilidad se estudia considerando campos, tiempo, temperatura, arquitectura y mecanismos de degradación concretos.
