---
aliases: ["Transistores MOSFET"]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-01 07:15:37
rating:
tags: [Electronics]
---

# TRANSISTORES MOSFET

> [!seealso]- MIRA TAMBIÉN
> - [Semiconductores y uniones PN](semiconductors.md)
> - [Transistores de efecto campo (FET)](field_effect_transistors.md)
> - [Transistores CMOS y puerta NAND](../../computer_science/binary/logic/cmos_nand.md)
> - [Portadores calientes](hot_carriers.md)
> - [Memoria dinámica de acceso aleatorio (DRAM)](../memory/dram.md)
> - [Memoria flash](../memory/flash_memory.md)

> [!important] CONCEPTOS IMPORTANTES
> - El MOSFET tiene una puerta separada del semiconductor mediante un dieléctrico.
> - En un nMOS de enriquecimiento, una tensión de puerta positiva adecuada crea un canal de electrones.
> - La tensión umbral indica el comienzo de formación del canal, no que el transistor esté completamente encendido.
> - Los MOSFET complementarios nMOS y pMOS permiten construir lógica CMOS.

## DEFINICIÓN

El **MOSFET** (*Metal-Oxide-Semiconductor Field-Effect Transistor*) es un transistor de efecto campo cuya puerta está aislada del semiconductor por una capa dieléctrica. La estructura clásica utiliza silicio, dióxido de silicio y un electrodo de puerta; los dispositivos modernos pueden utilizar otros dieléctricos y materiales de puerta.

La puerta y el semiconductor forman una estructura semejante a un condensador. Al aplicar tensión, el campo eléctrico atraviesa el dieléctrico y modifica la distribución de cargas sin que sea necesario un flujo continuo de electrones a través del aislante.

## MOSFET DE ENRIQUECIMIENTO DE CANAL N

En un nMOS idealizado, dos regiones fuertemente dopadas tipo N forman fuente y drenador sobre un sustrato tipo P. Encima de la zona que las separa se coloca el dieléctrico y la puerta.

```text
       G (puerta)
       ==========
        aislante
  S                 D
  |                 |
[ N+ ]           [ N+ ]
+---------------------+
|     sustrato P      |
+---------------------+
          B
```

### SIN TENSIÓN DE PUERTA SUFICIENTE

Las regiones N+ están separadas por material P y no existe un canal de inversión fuerte que las conecte. Idealmente la corriente es muy pequeña. En dispositivos reales hay conducción subumbral y otras corrientes de fuga.

### FORMACIÓN DEL CANAL

Al aplicar una tensión positiva a la puerta respecto a la fuente y el cuerpo, el campo repele huecos de la zona próxima a la superficie y atrae electrones. Si la tensión supera suficientemente el umbral, se forma un canal de inversión de tipo N que conecta fuente y drenador.

```text
         G (+)
        ========
        aislante
  S                 D (+)
[ N+ ]=============[ N+ ]
+----- canal N ---------+
|      sustrato P       |
+-----------------------+
```

Una diferencia de potencial $V_{DS}>0$ permite el flujo de corriente convencional de drenador a fuente; los electrones se desplazan en sentido contrario. La magnitud de $V_{GS}$ controla la densidad de carga del canal.

## REGIONES DE FUNCIONAMIENTO

Para un nMOS de enriquecimiento, suponiendo cuerpo conectado a fuente, modelo de canal largo y $V_{DS}\ge0$:

| REGIÓN          | CONDICIÓN IDEALIZADA                          | COMPORTAMIENTO                                               |
|:--------------- |:--------------------------------------------- |:------------------------------------------------------------ |
| Corte           | $V_{GS}\le V_{th}$                            | Corriente de canal despreciable en el modelo ideal           |
| Lineal o triodo | $V_{GS}>V_{th}$ y $0\le V_{DS}<V_{GS}-V_{th}$ | Conducción aproximadamente resistiva para $V_{DS}$ pequeño   |
| Saturación      | $V_{GS}>V_{th}$ y $V_{DS}\ge V_{GS}-V_{th}$   | Corriente controlada principalmente por la tensión de puerta |

En saturación se produce un estrechamiento del canal cerca del drenador, pero sigue existiendo corriente: los portadores atraviesan esa región por acción del campo.

> [!abstract] MODELO IDEAL DE CANAL LARGO
> 
> $$k_n=\mu_n C_{\mathrm{ox}}\frac{W}{L}$$
> 
> En región lineal:
> 
> $$I_D=k_n\left[(V_{GS}-V_{th})V_{DS}-\frac{V_{DS}^2}{2}\right]$$
> 
> En saturación (sin modulación de longitud de canal):
> 
> $$I_D=\frac{k_n}{2}(V_{GS}-V_{th})^2$$
> 
> - $V_{th}$: tensión umbral (V).
> - $C_{\mathrm{ox}}$: capacitancia de puerta por unidad de área ($\mathrm{F/m^2}$).
> - $W$, $L$: anchura y longitud del canal.
> - $\mu_n$: movilidad de electrones.
> 
> Este modelo explica tendencias; no describe exactamente los transistores nanométricos ni reemplaza las especificaciones de un componente real.

> [!example] EJEMPLO
> Sea $V_{th}=1\ \mathrm V$, $V_{GS}=3\ \mathrm V$ y $k_n=2\ \mathrm{mA/V^2}$. La sobretensión de puerta es 2 V. Para $V_{DS}=0.5\ \mathrm V$ está en región lineal y:
> 
> $$I_D=2(2\times0.5-0.5^2/2)=1.75\ \mathrm{mA}$$
> 
> Para $V_{DS}=3\ \mathrm V$ entra en saturación y el modelo da $I_D=2\times2^2/2=4\ \mathrm{mA}$.

> [!note] NOTA
> La palabra saturación en un MOSFET no tiene el mismo significado práctico que en un BJT. Como interruptor cerrado, interesa normalmente que el MOSFET opere en región lineal con una resistencia de conducción pequeña; no basta con que $V_{GS}$ alcance el umbral.

## CANAL P Y TECNOLOGÍA CMOS

Un pMOS de enriquecimiento utiliza un canal de huecos y opera con polaridades opuestas. Se activa al hacer la puerta suficientemente negativa respecto a su fuente. En lógica digital, la tecnología **CMOS** combina nMOS y pMOS.

```text
  VDD
   |
[ pMOS ] <- A
   |
   +-------- Y
   |
[ nMOS ] <- A
   |
  GND
```

En un inversor CMOS ideal, entrada baja activa el pMOS y desactiva el nMOS, de modo que la salida es alta. Entrada alta activa el nMOS y desactiva el pMOS, por lo que la salida es baja. La puerta NAND CMOS amplía esta idea con redes de transistores en serie y paralelo; véase [Transistores CMOS y puerta NAND](../../computer_science/binary/logic/cmos_nand.md).

## CAPACITANCIAS Y CONSUMO

La puerta aislada tiene capacitancias y debe cargarse y descargarse al conmutar. Para una carga capacitiva $C_L$ que alterna entre 0 y $V_{DD}$, la energía tomada de la fuente en una transición completa de carga y descarga es aproximadamente $C_L V_{DD}^2$. Un modelo de potencia dinámica media de lógica CMOS es:

$$P_{\mathrm{din}}\approx\alpha C_L V_{DD}^2 f$$

Aquí $\alpha$ es el número medio de transiciones de carga por periodo de reloj, $C_L$ la capacitancia efectiva y $f$ la frecuencia. También existen consumo por fugas y corriente durante la conmutación.

> [!example] EJEMPLO
> Una carga de $10\ \mathrm{pF}$ que se carga una vez por periodo a 1 MHz con $V_{DD}=3.3\ \mathrm V$ presenta $P_{\mathrm{din}}\approx10^{-11}\times3.3^2\times10^6=108.9\ \mu\mathrm W$. Reducir la tensión a la mitad reduce esta contribución a una cuarta parte si se mantienen los demás factores.

## APLICACIONES Y LIMITACIONES

La puerta aislada, la posibilidad de fabricar muchos transistores en un sustrato y la baja potencia estática de CMOS ideal favorecen circuitos de gran integración. Los MOSFET también se emplean como transistores de acceso en DRAM y en celdas no volátiles de puerta flotante.

Los dieléctricos no son perfectos. Pueden existir trampas de carga, desgaste, fugas y efectos de campos eléctricos intensos, como los [Portadores calientes](hot_carriers.md). Las capacitancias, la tensión máxima y la resistencia de conducción limitan el comportamiento real.
