---
aliases: ["Memoria magnetorresistiva (MRAM)"]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-01 07:07:25
rating:
tags: [Memory]
---

# MEMORIA MAGNETORRESISTIVA (MRAM)

> [!seealso]- MIRA TAMBIÉN
> - [Fundamentos físicos de las memorias](memory.md)
> - [Características de los dispositivos de memoria](memory_characteristics.md)
> - [Magnetorresistencia gigante (GMR) y de túnel (TMR)](giant_magnetoresistance.md)
> - [Efecto túnel cuántico](../electronics/quantum_tunneling.md)
> - [Materiales magnéticos e histéresis](magnetic_materials.md)
> - [Transistores MOSFET](../electronics/mosfets.md)

> [!important] CONCEPTOS IMPORTANTES
> - Una MRAM utiliza estados de magnetización persistentes.
> - Una unión magnética de túnel contiene dos capas ferromagnéticas separadas por un aislante delgado.
> - La resistencia depende de la orientación magnética relativa de las capas.
> - La MRAM es memoria de acceso aleatorio no volátil.

## DEFINICIÓN

La **memoria magnetorresistiva de acceso aleatorio** (MRAM, *Magnetoresistive Random-Access Memory*) almacena bits utilizando estados magnéticos y lee el dato mediante una resistencia eléctrica dependiente de ese estado. En muchas arquitecturas, el elemento de almacenamiento es una unión magnética de túnel (MTJ, *Magnetic Tunnel Junction*).

A diferencia de la DRAM, no necesita mantener cargado un condensador para representar el bit. A diferencia de la flash, no necesita retener electrones en una puerta flotante para conservar el dato. La orientación de la magnetización permanece estable sin alimentación dentro de sus condiciones de retención.

## UNIÓN MAGNÉTICA DE TÚNEL

Una MTJ típica contiene:

- **Capa de referencia:** magnetización fijada por el diseño de la estructura magnética.
- **Barrera de túnel:** aislante muy delgado que permite cierta transmisión de electrones por efecto túnel.
- **Capa libre:** magnetización capaz de cambiar de orientación durante la escritura.

```text
            estado P               estado AP
 referencia  >>>>>>>                >>>>>>>
 barrera     -------                -------
 capa libre  >>>>>>>                <<<<<<<

           resistencia baja       resistencia alta
```

En la magnetorresistencia de túnel habitual, la configuración paralela (P) presenta menor resistencia que la antiparalela (AP). Cada una puede asociarse a un valor lógico. La capa de referencia no tiene que ser un imán permanente macroscópico situado en el extremo de la celda: su magnetización estable se obtiene mediante una estructura microscópica diseñada para ello.

## LECTURA DE LA CELDA

En una arquitectura clásica 1T1MTJ, un transistor selecciona la unión que se desea leer. Se aplica una señal eléctrica que permite medir su resistencia sin modificar deliberadamente la magnetización.

```text
            linea de bit
                 |
               [ MTJ ]
                 |
               [ MOS ] <--- linea de palabra
                 |
            linea de fuente
```

Si la corriente de lectura es suficientemente pequeña dentro del diseño, el estado magnético permanece estable. La diferencia de resistencia produce una diferencia de tensión (a corriente fija) o de corriente (a tensión fija), que el amplificador de detección compara con una referencia.

> [!abstract] RELACIÓN TMR
> 
> $$\mathrm{TMR}=\frac{R_{AP}-R_P}{R_P}$$
> 
> Para expresarla como porcentaje se multiplica por 100.

> [!example] EJEMPLO
> Una unión ilustrativa presenta $R_P=1000\ \Omega$ y $R_{AP}=2000\ \Omega$. La TMR según la fórmula anterior es 100 %. Si se aplica una corriente de lectura ideal de $10\ \mu\mathrm A$:
> 
> $$V_P=10\times10^{-6}\times1000=0.01\ \mathrm V$$
> 
> $$V_{AP}=10\times10^{-6}\times2000=0.02\ \mathrm V$$
> 
> La diferencia es 10 mV. El ejemplo ilustra la conversión de resistencia en tensión; no especifica parámetros de operación de una memoria real.

## ESCRITURA

### ESCRITURA MEDIANTE CAMPO MAGNÉTICO

En diseños clásicos, corrientes en líneas próximas a la celda generan campos capaces de cambiar la magnetización de la capa libre. La combinación de campos y la selección espacial permiten actuar sobre una celda concreta. La capa de referencia se mantiene fija dentro de las condiciones previstas.

### TRANSFERENCIA DE ESPÍN (STT-MRAM)

Una corriente de electrones polarizada en espín puede transferir momento angular a la magnetización de la capa libre. El efecto se denomina **par de transferencia de espín** (*spin-transfer torque*, STT). En una celda diseñada para ello, la corriente de escritura permite favorecer uno de los dos estados magnéticos. La dirección de corriente y la estructura determinan la orientación final.

Otros diseños, como SOT-MRAM, utilizan pares inducidos por corrientes en capas adyacentes. El principio común es conmutar la magnetización de forma controlada y después leer la resistencia.

## ESTABILIDAD Y FIABILIDAD

La barrera energética de anisotropía mantiene la capa libre en un estado preferido. Si su volumen se reduce, la agitación térmica puede aumentar la probabilidad de inversiones espontáneas. La retención, el consumo de escritura, el margen de lectura y la resistencia a ciclos deben equilibrarse.

La lectura y escritura no son ideales: una señal demasiado perturbadora puede provocar errores, y las propiedades de la barrera de túnel y la capa magnética cambian entre dispositivos. El diseño debe asegurar suficiente separación entre las distribuciones de resistencia de ambos estados.

## COMPARACIÓN CON OTRAS RAM

| PROPIEDAD          | DRAM                   | SRAM                    | MRAM                     |
|:------------------ |:---------------------- |:----------------------- |:------------------------ |
| Estado físico      | Carga                  | Circuito biestable      | Magnetización            |
| Volátil            | Sí                     | Sí                      | No                       |
| Refresco periódico | Sí                     | No                      | No                       |
| Lectura            | Detección de carga     | Detección de nivel      | Detección de resistencia |
| Escritura          | Transferencia de carga | Forzar estado eléctrico | Conmutar magnetización   |

La MRAM combina acceso electrónico direccionable y retención magnética. No es un disco duro miniaturizado: no necesita mover un cabezal ni un plato. También difiere de la memoria histórica de ferrita, que emplea núcleos toroidales y lectura inductiva destructiva. El término RAM no determina si una memoria es volátil.
