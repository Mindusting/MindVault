---
aliases: ["Escritura y lectura magnética"]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-01 07:05:35
rating:
tags: [Memory]
---

# ESCRITURA Y LECTURA MAGNÉTICA

> [!seealso]- MIRA TAMBIÉN
> - [Materiales magnéticos e histéresis](magnetic_materials.md)
> - [Fundamentos físicos de las memorias](memory.md)
> - [Ley de Faraday](../electricity/electromagnetic_induction/faradays_law.md)
> - [Espiras y solenoides](../electricity/magnetism/current_loops_and_solenoids.md)
> - [Efecto magnetorresistivo (MR)](magnetoresistance.md)
> - [Magnetorresistencia gigante (GMR) y de túnel (TMR)](giant_magnetoresistance.md)
> - [Discos duros magnéticos (HDD)](hard_disk_drives.md)

> [!important] CONCEPTOS IMPORTANTES
> - La escritura magnética modifica la orientación de la magnetización mediante un campo aplicado.
> - Una cabeza inductiva genera un campo al circular corriente por su bobina.
> - La lectura inductiva se basa en una variación del flujo magnético.
> - El dato digital se recupera mediante codificación y procesamiento de la señal, no necesariamente leyendo una orientación aislada por cada bit.

## DEFINICIÓN

La **grabación magnética** almacena información utilizando estados de magnetización de un soporte. En discos duros y cintas, se deposita una capa de material magnetizable sobre un sustrato mecánico. Las propiedades del medio permiten conservar patrones magnéticos tras retirar la energía de escritura.

Un **transductor** convierte una forma de energía o señal en otra. La cabeza de escritura convierte corriente eléctrica en campo magnético; la cabeza de lectura transforma la respuesta del medio en una señal eléctrica que la electrónica puede interpretar.

## MEDIO MAGNÉTICO

Las capas de un soporte pueden incluir el sustrato, capas de crecimiento y ajuste de la estructura magnética, el medio grabable, una protección superficial y un lubricante. Su composición y grosor dependen de la tecnología. La capa protectora ayuda a minimizar daños mecánicos y contaminación.

```text
    cabeza (muy cerca del medio)
    ----------------------------
      espacio de separacion
    ============================  proteccion
    >>>><<<<>>>>><<<<>>>>>>>>>    medio magnetico
    ============================  capas auxiliares
    ############################  sustrato
```

En una representación simplificada, dos orientaciones opuestas pueden asociarse a `0` y `1`. Una región sin magnetización neta no representa necesariamente un tercer dato válido. En soportes reales, los bits pueden codificarse mediante patrones de transiciones distribuidos en muchos granos, y se necesitan técnicas de sincronización, detección y corrección de errores.

## ESCRITURA INDUCTIVA

Una cabeza inductiva contiene un devanado alrededor de un núcleo magnético con una región de entrehierro o un polo de escritura. Cuando circula corriente, el núcleo guía el flujo y concentra el campo cerca del soporte. Si el campo local y las condiciones son adecuados, se modifica la magnetización de los granos bajo la cabeza.

```text
       corriente en bobina
             (((((
         +---- nucleo ----+
         |                |
         +---+        +---+
              \ campo /
    -----------v-----v------------- medio movil ->
              >>>>>>>
```

Al invertir el sentido de la corriente de escritura se invierte el campo generado. Esta es la idea de la grabación por conmutación de corriente. Una vez que el medio abandona la zona del campo, conserva una magnetización remanente.

### ORIENTACIÓN LONGITUDINAL Y PERPENDICULAR

En la grabación **longitudinal**, la magnetización se orienta principalmente a lo largo de la superficie. En la **perpendicular**, las orientaciones relevantes son aproximadamente normales a ella. La geometría del cabezal y del medio permite concentrar el campo y mejorar la estabilidad o la densidad de grabación. Son dos geometrías distintas, no dos nombres para el efecto magnetorresistivo.

## LECTURA INDUCTIVA

La cabeza de lectura inductiva contiene un devanado que enlaza parte del flujo generado por el medio. Cuando el medio se mueve bajo la cabeza, los cambios espaciales de magnetización se convierten en cambios temporales de flujo.

> [!abstract] LEY DE FARADAY
> 
> $$\mathcal E=-N\frac{d\Phi_B}{dt}$$
> 
> - $N$: número de espiras.
> - $\Phi_B$: flujo por una espira (Wb).
> - $\mathcal E$: fuerza electromotriz inducida (V).

Una zona de magnetización uniforme no produce necesariamente una señal continua en un lector inductivo, pues el flujo debe variar. Las transiciones entre regiones generan señales cuya forma, polaridad y amplitud dependen de la orientación, la velocidad, la geometría y la electrónica de lectura.

> [!example] EJEMPLO
> En un modelo simplificado, el flujo por espira aumenta en $2\times10^{-9}\ \mathrm{Wb}$ durante $10^{-5}\ \mathrm s$ y la cabeza tiene 20 espiras. La fem media es:
> 
> $$\mathcal E_{\mathrm{media}}=-20\frac{2\times10^{-9}}{10^{-5}}=-0.004\ \mathrm V$$
> 
> Su magnitud es 4 mV. Al invertir la variación de flujo, cambia el signo de la fem.

Si el flujo depende de la posición $x$ del medio y este se mueve con velocidad $v=dx/dt$, entonces $d\Phi_B/dt=v\,d\Phi_B/dx$. A igual patrón espacial, aumentar la velocidad incrementa la magnitud de la fem ideal.

## LECTURA MAGNETORRESISTIVA

En lugar de detectar una fem inducida en una bobina, un sensor magnetorresistivo cambia su resistencia según el campo del medio. Una corriente de polarización permite convertir ese cambio de resistencia en una variación de tensión. Esto mejora la sensibilidad a campos pequeños y permite utilizar cabezales de lectura y escritura optimizados por separado.

El lector MR puede responder a un campo estático, aunque el movimiento sigue siendo necesario para recorrer los datos almacenados en un disco. Las tecnologías GMR y TMR explotan el transporte dependiente del espín.

## DE LA SEÑAL AL DATO

```mermaid
flowchart LR
    A[Datos binarios] --> B[Codificacion]
    B --> C[Corriente de escritura]
    C --> D[Patron magnetico]
    D --> E[Sensor de lectura]
    E --> F[Amplificacion y deteccion]
    F --> G[Decodificacion y correccion]
```

La lectura física produce una señal analógica, afectada por ruido e interacción entre regiones cercanas. La electrónica recupera símbolos, verifica su coherencia y aplica códigos de corrección de errores. De este modo, una tecnología magnética puede presentar una interfaz digital fiable sin que cada señal analógica sea perfecta.
