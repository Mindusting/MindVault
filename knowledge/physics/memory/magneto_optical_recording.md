---
aliases: ["Grabación magneto-óptica"]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-01 07:06:54
rating:
tags: [Memory]
---

# GRABACIÓN MAGNETO-ÓPTICA

> [!seealso]- MIRA TAMBIÉN
> - [Materiales magnéticos e histéresis](magnetic_materials.md)
> - [Escritura y lectura magnética](magnetic_recording.md)
> - [Luz láser y emisión estimulada](../optics/laser.md)
> - [Polarización y birrefringencia](../optics/birefringence.md)
> - [Fotodetectores y sensores CCD y CMOS](../optics/image_sensors.md)
> - [Discos duros magnéticos (HDD)](hard_disk_drives.md)

> [!important] CONCEPTOS IMPORTANTES
> - La grabación magneto-óptica combina un campo magnético y luz láser.
> - El calentamiento local puede reducir la coercitividad del medio y facilitar la escritura.
> - El efecto Kerr magneto-óptico modifica la polarización de la luz reflejada según la magnetización.
> - El haz de lectura se utiliza a una potencia que no debe alterar el estado magnético.

## DEFINICIÓN

La **grabación magneto-óptica** (MO) utiliza un soporte con estados magnéticos persistentes y un sistema óptico para acceder a ellos. En un disco magneto-óptico regrabable, la escritura suele combinar calor localizado con un campo magnético y la lectura utiliza la polarización de la luz reflejada.

Esta técnica es diferente de un CD de solo lectura, donde la señal depende de la estructura óptica del soporte, y de un disco óptico regrabable de cambio de fase, donde se detectan diferencias de propiedades ópticas entre estados del material. El estado almacenado en un medio MO es magnético.

## ESCRITURA ASISTIDA POR CALOR

Para mantener la información durante un periodo largo, interesa que la magnetización del medio sea estable ante campos moderados. Sin embargo, esta estabilidad hace más difícil invertirla deliberadamente. El calentamiento local permite disminuir temporalmente la coercitividad.

En un proceso idealizado:

1. El sistema enfoca un haz láser sobre una pequeña región del medio.
2. La temperatura local aumenta hasta un rango en que la magnetización puede modificarse con mayor facilidad, próximo a una temperatura característica del material (en determinados diseños, la de Curie).
3. Un campo magnético aplicado favorece la orientación que debe conservarse.
4. Al enfriarse, se recupera la estabilidad magnética y queda escrita la información.

```text
            laser de escritura
                    |
                    v
   campo H --> [ zona caliente ]
   ============================== medio
                  enfriamiento -> estado remanente
```

No se necesita que los cristales se desplacen mecánicamente o se fundan: cambia la orientación de la magnetización. La temperatura y los pulsos concretos dependen del material y del dispositivo.

## EFECTO KERR MAGNETO-ÓPTICO (MOKE)

El **efecto Kerr magneto-óptico** es la modificación del estado de polarización de la luz reflejada por un material magnetizado. Puede aparecer una rotación de la dirección de polarización y una modificación de su elipticidad. La señal depende de la orientación de la magnetización y de la geometría óptica.

En una configuración de lectura adecuada, magnetizaciones opuestas producen rotaciones de signo contrario. Un analizador de polarización transforma estas pequeñas diferencias angulares en diferencias de intensidad medibles por fotodetectores.

```text
  laser de lectura
         |
         v
  divisor de haz
         |
         v
  medio magnetizado
         |
         ^ luz reflejada (polarizacion modificada)
         |
  divisor --> analizador --> fotodetector(es)
```

El láser de lectura debe proporcionar señal suficiente sin calentar el medio hasta una región en que se altere el estado. En general no se pretende modificar la magnetización durante la lectura.

### MODELO SIMPLIFICADO DE DETECCIÓN

Supongamos luz inicialmente lineal y rotaciones de Kerr de $+\theta_K$ y $-\theta_K$ para los dos estados. Con un analizador orientado a 45 grados respecto a la polarización de referencia, la ley de Malus proporciona, según la convención de orientación elegida:

$$I_+=I_0\cos^2(45^\circ-\theta_K)$$

$$I_-=I_0\cos^2(45^\circ+\theta_K)$$

La diferencia ideal es $\Delta I=I_0\sin(2\theta_K)$, aproximadamente $2I_0\theta_K$ para ángulos pequeños en radianes. Esta conversión permite detectar rotaciones pequeñas.

> [!example] EJEMPLO
> Si $\theta_K=0.5^\circ$ y $I_0$ es la intensidad reflejada antes del analizador, la diferencia normalizada es $\Delta I/I_0=\sin(1^\circ)\approx0.01745$. Un detector adecuado distingue una diferencia de intensidad de aproximadamente 1.75 % de $I_0$ entre ambos estados.

Los diseños reales pueden emplear detección diferencial para reducir ruido común y deben considerar elipticidad, pérdidas, alineación y respuesta de los detectores.

## RESOLUCIÓN Y DENSIDAD

El tamaño de la región a la que accede el sistema óptico depende de la longitud de onda, la apertura numérica y las propiedades del medio. Una región más pequeña permite aumentar la densidad potencial de grabación, siempre que los estados permanezcan estables y se puedan distinguir.

La **superresolución magnética inducida** (MSR) emplea capas magnéticas y calentamiento localizado para que solo una parte de la región iluminada contribuya efectivamente a la señal de lectura. De este modo se puede obtener información de regiones menores que la mancha óptica convencional sin reducir necesariamente la longitud de onda. Es una selección espacial efectiva por respuesta del medio; no equivale simplemente a enfocar toda la luz en un punto arbitrariamente pequeño.

## COMPARACIÓN CON OTROS SISTEMAS

| SISTEMA | ESCRITURA | LECTURA |
|:--|:--|:--|
| HDD magnético | Campo de cabezal (a veces asistido) | Sensor magnético |
| Magneto-óptico | Calor y campo magnético | Polarización de luz reflejada |
| Disco óptico de cambio de fase | Pulsos de calentamiento que cambian fase estructural | Contraste óptico |

La grabación magnética asistida por calor (HAMR) también puede utilizar un láser para facilitar la escritura de un disco magnético, pero su lectura se realiza mediante un sensor magnético y no mediante el efecto Kerr. Compartir calentamiento localizado no convierte a ambos sistemas en la misma tecnología.
