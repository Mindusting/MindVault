---
aliases: [Capacidad de discos, Disk capacity]
author: Mindusting
corrected: false
creationDate: 2026-12-02 04:27:00
headerFile: false
modificationDate: 2026-12-02 01:10:33
rating:
tags: [ComputerArchitecture]
---

# CAPACIDAD Y RENDIMIENTO DE DISCOS MAGNÉTICOS

> [!seealso]- MIRA TAMBIÉN
> - [Almacenamiento secundario](secondary_storage.md)
> - [Organización y características](memory_organization.md)
> - [Entrada y salida](../input_output/input_output.md)

> [!important] CONCEPTOS IMPORTANTES
> - Una pista pertenece a una superficie; un cilindro agrupa pistas del mismo radio.
> - La capacidad se calcula contando sectores y multiplicando por los bytes útiles de cada sector.
> - La latencia rotacional media corresponde a media vuelta bajo el supuesto de posición angular uniforme.
> - La velocidad de lectura del soporte no equivale necesariamente a la del controlador o a la del bus.

## DEFINICIÓN

Un disco magnético almacena datos sobre superficies giratorias. En un modelo geométrico simplificado, cada superficie tiene pistas concéntricas divididas en sectores. Las pistas situadas a la misma distancia del eje en distintas superficies constituyen un cilindro.

```text
Superficie 0: pista 0, pista 1, pista 2, ...
Superficie 1: pista 0, pista 1, pista 2, ...
                |         |
            cilindro 0 cilindro 1
```

No se debe multiplicar por el número de platos y por el número de superficies si este último ya es el total de superficies de grabación. En el modelo clásico hay una pista por cilindro y superficie.

## CAPACIDAD

> [!abstract] FÓRMULA
> 
> $$C=N_s\cdot N_c\cdot N_p\cdot B_s$$
> 
> - $N_s$: número total de superficies utilizadas.
> - $N_c$: número de cilindros (pistas por superficie).
> - $N_p$: sectores por pista.
> - $B_s$: bytes útiles por sector.
> - $C$: capacidad en bytes.

> [!example] EJEMPLO
> Un soporte tiene dos superficies, 80 cilindros, 18 sectores por pista y 512 bytes por sector.
> 
> $$C=2\times80\times18\times512=1474560\ \mathrm{B}$$
> 
> Su capacidad es 1440 KiB, es decir, 1.40625 MiB. En unidades decimales equivale a 1.47456 MB. La diferencia procede de la base utilizada para expresar los múltiplos de byte.

## VELOCIDAD DE TRANSFERENCIA

Si el disco gira a $v$ revoluciones por minuto (rpm), su frecuencia de rotación en revoluciones por segundo es $f=v/60$.

Una cabeza que lee una pista completa por revolución, sin pausas ni sobrecostes, puede leer:

$$R=f\cdot N_p\cdot B_s$$

> [!example] EJEMPLO
> Si el soporte del ejemplo anterior gira a 360 rpm, realiza seis vueltas por segundo. Una pista contiene $18\times512=9216$ bytes útiles.
> 
> $$R=6\times9216=55296\ \mathrm{B/s}$$
> 
> Esto equivale a 54 KiB/s. No se multiplica por dos superficies: en este ejemplo solo una cabeza transmite datos a la vez. La capacidad cuenta todas las superficies; el caudal depende de las que pueden leer simultáneamente.

## TIEMPO DE ACCESO

Un dispositivo con cabezas móviles necesita situarlas sobre el cilindro, esperar al sector y transferir sus datos.

> [!abstract] FÓRMULAS
> 
> $$T_{vuelta}=\frac{60}{v}$$
> 
> $$t_{rot,medio}=\frac{30}{v}$$
> 
> $$t_{total}=t_{busqueda}+t_{rot}+t_{transferencia}$$

Los tiempos se expresan en segundos cuando v está en rpm. El tiempo de transferencia de $D$ bytes a una tasa constante R es $D/R$. Los tiempos del controlador y las colas se añaden si el enunciado los incluye.

> [!example] EJEMPLO
> A 7200 rpm, una vuelta tarda 8.333 ms y la espera rotacional media es 4.167 ms. Si el posicionamiento medio tarda 8 ms y la transferencia 0.5 ms, la operación tarda aproximadamente 12.667 ms en promedio.

## CANTIDAD DE SOPORTES PARA UNA COPIA

Para almacenar $D$ bytes en soportes con capacidad útil $C$:

$$N=\left\lceil\frac D C\right\rceil$$

Se redondea hacia arriba porque la última unidad puede estar parcialmente ocupada. Por ejemplo, 20 MiB repartidos en soportes de 1440 KiB requieren $\lceil20480/1440\rceil=15$ unidades. Esto no incluye metadatos ni redundancia adicional.

> [!note] NOTA
> La geometría uniforme es un modelo de ejercicios. Los discos modernos pueden tener distinto número de sectores por pista según la zona y utilizar direccionamiento lógico LBA. No debe inferirse la geometría física real a partir de una dirección lógica. En un SSD no existen búsqueda mecánica ni latencia rotacional.

## EJERCICIOS

> [!question] EJERCICIO 1
> Calcula la capacidad de un soporte de cuatro superficies, 100 cilindros, 32 sectores por pista y 512 bytes por sector.

> [!success]- SOLUCIÓN
> $4\times100\times32\times512=6553600$ bytes, equivalentes a 6400 KiB o 6.25 MiB.

> [!question] EJERCICIO 2
> Calcula la latencia rotacional media a 6000 rpm.

> [!success]- SOLUCIÓN
> Una vuelta dura $60/6000=0.01$ s. La latencia media es 5 ms.
