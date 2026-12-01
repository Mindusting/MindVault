---
aliases: ["Fotodetectores y sensores CCD y CMOS"]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-01 07:03:14
rating:
tags: [Optics]
---

# FOTODETECTORES Y SENSORES CCD Y CMOS

> [!seealso]- MIRA TAMBIÉN
> - [Fotones y efecto fotoeléctrico](photoelectric_effect.md)
> - [Semiconductores y uniones PN](../electronics/semiconductors.md)
> - [Capacitancia y condensadores](../electricity/electric_circuits/capacitance.md)
> - [Óptica](optics.md)
> - [Lentes delgadas y formación de imágenes](thin_lenses.md)

> [!important] CONCEPTOS IMPORTANTES
> - Un fotodetector convierte luz absorbida en una señal eléctrica.
> - Los sensores CCD y CMOS usan semiconductores y matrices de elementos fotosensibles.
> - En un CCD se transfiere la carga entre celdas; en CMOS normalmente se lee la señal de cada píxel mediante transistores.
> - El mosaico de Bayer es un filtro de color, no una propiedad obligatoria de CCD o CMOS.

## DEFINICIÓN

Un **fotodetector** es un dispositivo sensible a la radiación electromagnética. En una cámara digital, muchos fotodetectores dispuestos en una matriz convierten la distribución espacial de luz en señales eléctricas que pueden digitalizarse.

Un fotodiodo semiconductor absorbe fotones y genera pares electrón-hueco si la energía y las condiciones de absorción son adecuadas. El campo interno de la unión ayuda a separar los portadores para que la carga recogida represente la luz recibida.

## INTEGRACIÓN DE CARGA

Durante el tiempo de exposición, el píxel acumula una señal proporcional al número de fotones detectados, mientras no se sature. Si inciden $N_\gamma$ fotones, y la eficiencia cuántica externa es $\eta$ electrones recogidos por fotón incidente en promedio:

> [!abstract] FÓRMULA
> 
> $$N_e\approx\eta N_\gamma,\qquad Q=eN_e$$
> 
> - $N_e$: número medio de electrones de señal.
> - $Q$: magnitud de la carga recogida (C).
> - $e$: carga elemental.

Si la carga se convierte en una variación de tensión sobre una capacitancia $C_s$, su magnitud es $|\Delta V|=Q/C_s$.

> [!example] EJEMPLO
> Un píxel recibe 10000 fotones durante una exposición con eficiencia cuántica de 0.6. Se esperan unos 6000 electrones de señal, cuya carga tiene magnitud $9.61\times10^{-16}\ \mathrm C$. Con $C_s=10\ \mathrm{fF}=10^{-14}\ \mathrm F$ se obtiene una variación de tensión de unos 0.096 V.

## CCD (CHARGE-COUPLED DEVICE)

Un **CCD** es un dispositivo de carga acoplada. Los electrones generados por la luz se almacenan en pozos de potencial bajo electrodos. Mediante secuencias de tensiones de reloj, los paquetes de carga se trasladan ordenadamente hacia un registro y uno o varios nodos de salida.

```text
 [px][px][px]     paquetes de carga
  |   |   |
 [px][px][px]
  |   |   |
 [px][px][px]
  v   v   v
 [ registro ] --> amplificador --> ADC
```

En el nodo de salida, la carga se convierte en tensión y se amplifica. Un convertidor analógico-digital (ADC) produce finalmente valores numéricos. La transferencia ordenada facilita una lectura con pocos amplificadores de salida, pero exige desplazar la carga con alta eficiencia y sincronización.

## CMOS (COMPLEMENTARY METAL-OXIDE-SEMICONDUCTOR)

En un sensor de imagen **CMOS** de píxel activo, cada píxel normalmente incorpora un fotodiodo y transistores para controlar el reinicio, la conversión de carga a tensión y la selección de lectura. La matriz se direcciona por filas y columnas.

```text
 [px][px][px] -- seleccion de fila
 [px][px][px] -- seleccion de fila
 [px][px][px] -- seleccion de fila
   |   |   |
  amplificadores y ADC de columna
           |
      salida digital
```

A diferencia del CCD, no suele ser necesario trasladar los paquetes de carga por toda la matriz hasta un único nodo. Los ADC pueden integrarse en el mismo chip, con frecuencia en columnas o bloques; no es obligatorio que exista un ADC dentro de cada píxel.

| CARACTERÍSTICA | CCD | CMOS DE PÍXEL ACTIVO |
|:--|:--|:--|
| Lectura | Transferencia de paquetes de carga | Selección y lectura electrónica de píxeles |
| Conversión a tensión | Uno o varios nodos de salida | En el píxel o en circuitos asociados |
| Integración de lógica | Habitualmente más separada | Fácil de integrar junto al sensor |
| Consumo y velocidad | Dependen de la arquitectura | Suele favorecer integración y lectura paralela |

La calidad de imagen no depende únicamente de estas siglas. Influyen el área del píxel, la eficiencia cuántica, el ruido, el diseño del ADC y el procesamiento.

## MOSAICO DE BAYER Y COLOR

Un fotodiodo normalmente mide la cantidad de luz absorbida, no proporciona por sí solo tres canales RGB independientes. El **mosaico de Bayer** coloca filtros rojos, verdes y azules sobre los píxeles. Su patrón típico repite un bloque de dos por dos con dos verdes, un rojo y un azul.

```text
 R G R G
 G B G B
 R G R G
 G B G B
```

El procesamiento denominado **demosaicing** estima los canales que faltan en cada posición usando píxeles vecinos. El patrón tiene más muestras verdes para favorecer la información de luminancia. Existen sensores monocromos y otras distribuciones de color.

## DIGITALIZACIÓN, RUIDO Y SATURACIÓN

El ADC aproxima la señal analógica mediante valores discretos. Un ADC de $b$ bits dispone idealmente de $2^b$ niveles; por ejemplo, 12 bits permiten 4096 códigos (de 0 a 4095). Más bits no garantizan más información si el ruido o la saturación dominan la señal.

- **Ruido de disparo:** procede de la llegada estadística de fotones y la generación de portadores. Su desviación típica ideal es aproximadamente $\sqrt{N_e}$ electrones.
- **Corriente oscura:** carga generada incluso sin luz por procesos térmicos.
- **Ruido de lectura:** añadido por los circuitos de conversión y amplificación.
- **Capacidad de pozo lleno:** máximo número de electrones que puede recoger el píxel antes de saturarse.

> [!example] EJEMPLO
> Si un píxel recoge en promedio 10000 electrones y solo existe ruido de disparo, su desviación típica es unos 100 electrones. La relación señal/ruido es $10000/100=100$. Si se recogen cuatro veces más electrones sin saturar, dicha relación se duplica.

## DE LA ESCENA AL ARCHIVO

```mermaid
flowchart TD
    A[Luz de la escena] --> B[Lente y filtros]
    B --> C[Fotodiodos]
    C --> D[Carga y tension analogica]
    D --> E[Conversion ADC]
    E --> F[Procesamiento de imagen]
    F --> G[Datos digitales]
```

El archivo resultante es una representación numérica de la señal recogida. La información que se pierde por saturación, desenfoque o falta de fotones no se recupera simplemente aumentando la resolución del archivo.
