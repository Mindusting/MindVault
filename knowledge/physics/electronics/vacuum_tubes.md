---
aliases: ["Válvulas de vacío"]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-01 07:16:34
rating:
tags: [Electronics]
---

# VÁLVULAS DE VACÍO

> [!seealso]- MIRA TAMBIÉN
> - [Electrónica y semiconductores](electronics.md)
> - [Corriente eléctrica y circuitos de corriente continua](../electricity/electric_circuits/electric_current.md)
> - [Campo eléctrico](../electricity/electrostatics/electric_field.md)
> - [Fotones y efecto fotoeléctrico](../optics/photoelectric_effect.md)
> - [Transistores bipolares (BJT)](bipolar_junction_transistors.md)

> [!important] CONCEPTOS IMPORTANTES
> - Una válvula de vacío controla electrones que se desplazan entre electrodos.
> - La emisión termoiónica se produce al calentar el cátodo.
> - Un diodo de vacío tiene dos electrodos funcionales; un triodo añade una rejilla de control.
> - No se necesita un vacío absoluto, pero sí presión suficientemente baja para la operación prevista.

## DEFINICIÓN

Una **válvula de vacío** o tubo electrónico es un dispositivo que controla el movimiento de electrones en una ampolla de vidrio o metal con una presión de gas muy baja. Estos dispositivos fueron fundamentales para amplificar señales de radio, rectificar corriente y construir ordenadores electrónicos antes de la integración de semiconductores.

En un conductor sólido los portadores se desplazan a través del material. En una válvula, en cambio, los electrones pueden abandonar la superficie de un electrodo y atravesar el espacio de baja presión. Los electrodos establecen campos eléctricos que controlan ese movimiento.

## EMISIÓN DE ELECTRONES

La **emisión termoiónica**, relacionada con el efecto Edison, ocurre cuando se calienta un material y parte de sus electrones adquieren energía suficiente para superar la barrera de energía de la superficie. El electrodo emisor se denomina **cátodo**. Puede calentarse directamente con corriente o mediante un filamento calentador separado.

Existen también otros mecanismos de emisión y conducción utilizados en familias de tubos, como la emisión fotoeléctrica (absorción de fotones) y la ionización en tubos llenos de gas. La ionización de gas no es el mecanismo normal de conducción de un triodo de alto vacío.

## DIODO DE VACÍO

Un diodo de vacío contiene un cátodo emisor y un ánodo colector, también llamado placa. Cuando el ánodo está a potencial positivo respecto al cátodo, atrae los electrones emitidos. Cuando está a potencial suficientemente negativo, dificulta su llegada.

```text
  anodo (+)
-----------
     ^
     | electrones
     |
-----------
  catodo (-)
    (calor)
```

La conducción preferente en un sentido permite **rectificar** una señal alterna. Los electrones se desplazan desde el cátodo hacia el ánodo, mientras que el sentido convencional de corriente es el contrario.

> [!example] EJEMPLO
> En una aproximación ideal, un electrón emitido casi en reposo y acelerado por una diferencia de potencial de 50 V gana 50 eV de energía cinética. Esta energía procede del campo eléctrico; el calentamiento permitió que el electrón abandonara el cátodo.

## TRIODO

El **triodo** añade un tercer electrodo, una rejilla situada entre cátodo y ánodo. La rejilla permite modificar el campo y controlar cuántos electrones llegan a la placa.

```text
  anodo (+)
-----------
     ^
 - - - - -   rejilla de control
     ^
-----------
    catodo
```

Una rejilla más negativa respecto al cátodo repele los electrones y reduce la corriente anódica. Una pequeña variación de la tensión de rejilla puede producir una variación mucho mayor en la corriente de placa. Con una fuente de alimentación y un circuito de carga adecuados, esto permite amplificar una señal.

### CONMUTACIÓN Y AMPLIFICACIÓN

- **Conmutación:** se alterna entre un estado de corriente reducida y otro de conducción. Puede utilizarse para implementar estados lógicos.
- **Amplificación:** se opera en un rango donde cambios pequeños en la señal de control producen cambios útiles en la señal de salida.

Un amplificador no crea energía. El control modula la energía procedente de la fuente de alimentación.

## COMPARACIÓN CON TRANSISTORES

| PROPIEDAD           | VÁLVULA DE VACÍO                       | TRANSISTOR                           |
|:------------------- |:-------------------------------------- |:------------------------------------ |
| Medio de transporte | Espacio de baja presión                | Material semiconductor               |
| Control             | Campo de una rejilla                   | Unión bipolar o campo de puerta      |
| Calentamiento       | Habitualmente necesita calentador      | No necesita un cátodo incandescente  |
| Integración         | Dispositivos relativamente voluminosos | Gran número de dispositivos por chip |

Las válvulas tienen aplicaciones especializadas, pero el tamaño, el calentamiento y la potencia necesaria hicieron que fueran sustituidas por transistores en gran parte de la informática. El paralelismo entre rejilla, cátodo y ánodo y los terminales de un FET ayuda a entender la idea de controlar una corriente mediante una señal eléctrica, aunque los mecanismos físicos no son iguales.
