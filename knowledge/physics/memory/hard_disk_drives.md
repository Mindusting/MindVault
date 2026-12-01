---
aliases: ["Discos duros magnéticos (HDD)"]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-01 07:04:50
rating:
tags: [Memory]
---

# DISCOS DUROS MAGNÉTICOS (HDD)

> [!seealso]- MIRA TAMBIÉN
> - [Fundamentos físicos de las memorias](memory.md)
> - [Características de los dispositivos de memoria](memory_characteristics.md)
> - [Escritura y lectura magnética](magnetic_recording.md)
> - [Efecto magnetorresistivo (MR)](magnetoresistance.md)
> - [Magnetorresistencia gigante (GMR) y de túnel (TMR)](giant_magnetoresistance.md)
> - [Materiales magnéticos e histéresis](magnetic_materials.md)

> [!important] CONCEPTOS IMPORTANTES
> - Un HDD almacena datos en superficies magnéticas giratorias.
> - Las cabezas se desplazan hasta la pista y el giro lleva los sectores bajo ellas.
> - El tiempo de búsqueda y la latencia rotacional son contribuciones distintas al acceso.
> - La latencia rotacional media ideal es la mitad del tiempo de una vuelta.

## DEFINICIÓN

Un **disco duro magnético** (HDD, *Hard Disk Drive*) es un dispositivo de almacenamiento no volátil que registra información en una o varias superficies magnéticas giratorias. Combina mecanismos de posicionamiento de precisión, cabezas de lectura y escritura, y circuitos de control.

A diferencia de una cinta, permite acceder a bloques situados en distintas regiones sin leer todos los bloques anteriores. El acceso sigue teniendo un coste mecánico: es necesario posicionar la cabeza y esperar a que el giro coloque la información bajo ella.

## COMPONENTES PRINCIPALES

- **Platos:** discos rígidos recubiertos por capas magnéticas. Pueden utilizarse una o ambas caras.
- **Motor y eje:** mantienen el conjunto de platos girando a una velocidad controlada.
- **Cabezas:** transductores de lectura y escritura asociados a las superficies útiles.
- **Brazo actuador:** desplaza las cabezas radialmente para alcanzar las pistas.
- **Sistema de posicionamiento:** utiliza información de servo grabada en el medio y realimentación para mantener la cabeza alineada con la pista.
- **Controladora:** interpreta las solicitudes de bloques, gestiona errores, direccionamiento y memoria auxiliar.

Las cabezas de un HDD convencional en funcionamiento se mantienen a una separación muy pequeña de la superficie gracias al diseño del deslizador y a la dinámica del gas interno. El contacto no es el mecanismo normal de lectura o escritura y puede dañar el medio.

## ORGANIZACIÓN FÍSICA

### PISTAS

Una **pista** es un recorrido aproximadamente circular de regiones grabadas sobre una superficie. Las pistas se distribuyen de forma concéntrica. El brazo selecciona su posición radial.

### SECTORES

Un **sector** es una unidad física de organización de datos dentro de una pista. El giro desplaza los sectores por delante de la cabeza. No todas las pistas contienen necesariamente el mismo número de sectores: en la grabación por zonas, las pistas exteriores pueden contener más que las interiores.

### CILINDROS Y DIRECCIONAMIENTO

El conjunto de pistas situadas aproximadamente en el mismo radio sobre diferentes superficies se denomina **cilindro**. El direccionamiento CHS (cilindro, cabeza, sector) describe una geometría clásica. Los sistemas actuales normalmente utilizan direcciones lógicas de bloque (LBA); la controladora traduce esas direcciones a ubicaciones físicas y puede reasignar sectores defectuosos.

```text
 Vista conceptual superior de un plato
       .-----------------.
      /   .---------.     \
     |   /  .---.    \     |       brazo
     |  |   | o |     |    |<------======o
     |   \  '---'    /     | cabeza
      \   '---------'     /
       '-----------------'
       pistas concentricas
```

## TIEMPO DE ACCESO

Para una solicitud que no puede responderse desde la memoria auxiliar, el tiempo total puede descomponerse aproximadamente como:

> [!abstract] FÓRMULA
> 
> $$t_{\mathrm{total}}\approx t_{\mathrm{búsqueda}}+t_{\mathrm{rot}}+t_{\mathrm{transferencia}}+t_{\mathrm{control}}$$
> 
> El último término representa otros retrasos, como procesamiento y cola de solicitudes.

### TIEMPO DE BÚSQUEDA (SEEK TIME)

Es el tiempo empleado en mover las cabezas a la pista deseada y estabilizar su posición. Depende de la distancia entre pistas, el movimiento del actuador y el control. No puede calcularse únicamente con las revoluciones por minuto.

### LATENCIA ROTACIONAL

Una vez seleccionada la pista, puede ser necesario esperar a que el sector solicitado pase bajo la cabeza. Si la velocidad es $n$ revoluciones por minuto (rpm), el periodo de una vuelta es:

> [!abstract] FÓRMULA
> 
> $$T_{\mathrm{vuelta}}=\frac{60}{n}\ \mathrm s$$
> 
> Si la posición angular solicitada está uniformemente distribuida:
> 
> $$t_{\mathrm{rot,media}}=\frac{T_{\mathrm{vuelta}}}{2}=\frac{30}{n}\ \mathrm s=\frac{30000}{n}\ \mathrm{ms}$$

| VELOCIDAD (rpm) | UNA VUELTA (ms) | LATENCIA MEDIA (ms) |
|--:|--:|--:|
| 5400 | 11.11 | 5.56 |
| 7200 | 8.33 | 4.17 |
| 10000 | 6.00 | 3.00 |
| 15000 | 4.00 | 2.00 |

> [!example] EJEMPLO
> Para un disco de 15000 rpm, $60/15000=0.004\ \mathrm s=4\ \mathrm{ms}$ por vuelta. La espera rotacional media ideal es 2 ms. Eso no significa que cada acceso tarde 2 ms: todavía puede ser necesario mover las cabezas y transferir los datos.

### TIEMPO DE TRANSFERENCIA

Si una región de tamaño $D$ se transfiere a una tasa efectiva $v_D$:

$$t_{\mathrm{transferencia}}=\frac{D}{v_D}$$

Se deben utilizar unidades coherentes. Las velocidades máximas de interfaz no necesariamente coinciden con la velocidad de lectura del soporte.

> [!example] EJEMPLO
> Un disco de 7200 rpm tiene un tiempo de búsqueda de 8 ms para cierta solicitud y una tasa efectiva de 150 MB/s. Para leer 1 MB contiguo, la transferencia tarda $1/150\approx6.67\ \mathrm{ms}$. Con latencia rotacional media de 4.17 ms:
> 
> $$t_{\mathrm{total}}\approx8+4.17+6.67=18.84\ \mathrm{ms}$$
> 
> Se han despreciado retrasos de cola y controladora. Si se leen muchos bloques contiguos, el coste inicial de búsqueda se amortiza; con bloques dispersos puede repetirse.

## CAPACIDAD Y DENSIDAD

En un modelo geométrico simplificado con $N_s$ superficies, $N_p$ pistas por superficie, $N_{sec}$ sectores por pista y $b$ bytes útiles por sector:

$$D=N_sN_pN_{sec}b$$

> [!example] EJEMPLO
> Cuatro superficies, 100000 pistas por superficie, 1000 sectores por pista y 4096 bytes útiles por sector darían $4\times100000\times1000\times4096=1.6384\times10^{12}$ bytes, unos 1.64 TB decimales. Este cálculo supone pistas uniformes y no incluye sobrecargas, reservas ni particularidades de una controladora real.

La **densidad areal** mide bits por unidad de superficie. Aumentarla requiere reducir el espacio necesario por dato, pero está limitada por la estabilidad térmica de la magnetización, los campos de escritura, la resolución del lector y la relación señal/ruido.

## ALMACENAMIENTO MAGNÉTICO Y ESTADO SÓLIDO

Un SSD basado en flash no necesita girar platos ni desplazar cabezas. El acceso se realiza electrónicamente, pero tiene sus propias restricciones de programación, borrado y gestión de bloques. Un almacenamiento híbrido puede combinar un disco magnético con memoria de estado sólido para acelerar datos de uso frecuente.

El tiempo de respuesta de un sistema de almacenamiento depende de sus características y de la carga de trabajo, no únicamente de la tecnología. Las lecturas secuenciales grandes y los accesos aleatorios pequeños ejercen exigencias diferentes.
