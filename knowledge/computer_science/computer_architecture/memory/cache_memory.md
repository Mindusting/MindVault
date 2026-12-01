---
aliases: [Cache memory]
author: Mindusting
corrected: false
creationDate: 2026-12-01 10:35:01
headerFile: false
modificationDate: 2026-12-01 11:37:36
rating: 
tags: [ComputerArchitecture]
---

# MEMORIA CACHÉ

> [!seealso]- MIRA TAMBIÉN
> - [Jerarquía](memory_hierarchy.md)
> - [Correspondencia](cache_mapping.md)
> - [Políticas de caché](cache_policies.md)

> [!important] CONCEPTOS IMPORTANTES
> - Un acierto se resuelve en caché; un fallo requiere buscar el bloque en un nivel inferior.
> - Una línea contiene datos y metadatos de identificación.
> - El tiempo medio depende del coste del acierto, la tasa de fallos y la penalización del fallo.

## DEFINICIÓN

La **memoria caché** es una memoria relativamente pequeña y rápida que almacena copias de bloques de otro nivel de la jerarquía. Reduce el tiempo medio de acceso aprovechando la localidad. Su funcionamiento suele ser transparente al programa.

```text
 CPU <--> Cache L1 <--> Cache L2 <--> Memoria principal
             |              |
         pocas lineas    mas lineas
```

## TERMINOLOGÍA

- **Bloque:** unidad de información transferida entre niveles.
- **Línea o partición:** espacio de caché capaz de contener un bloque.
- **Etiqueta (tag):** identifica qué bloque ocupa una línea.
- **Bit válido:** indica si la información de la línea puede utilizarse.
- **Acierto (hit):** bloque presente y válido.
- **Fallo (miss):** bloque no presente o no válido.

## LECTURA

La CPU solicita una dirección. La lógica de caché identifica las líneas candidatas, comprueba la etiqueta y el bit válido. Si hay acierto, selecciona el dato dentro de la línea. Si hay fallo, solicita un bloque al siguiente nivel, selecciona un lugar donde almacenarlo y devuelve el dato solicitado.

> [!example] EJEMPLO
> Con líneas de 16 bytes, leer la dirección 37 puede traer el bloque de direcciones 32 a 47. Si después se lee 40 y el bloque no ha sido expulsado, hay acierto. La dirección 48 pertenece a otro bloque.

## RENDIMIENTO

> [!abstract] TASA DE ACIERTOS Y FALLOS
> 
> $$h=\frac{N_{aciertos}}{N_{accesos}},\qquad f=1-h$$
> 
> En una consulta secuencial a la caché, con coste de acierto $t_c$ y penalización adicional de fallo $P$:
> 
> $$t_a=t_c+(1-h)P$$
> 
> Si $t_p$ representa el tiempo **total** de un acceso que falla (incluida la consulta a caché), la media ponderada equivalente es:
> 
> $$t_a=h\,t_c+(1-h)t_p$$
> 
> No se deben mezclar ambas convenciones.

> [!example] EJEMPLO
> Una caché tarda 5 ns y un fallo añade 200 ns. Con tasa de aciertos del 95 %:
> 
> $$t_a=5+0.05\times200=15\ \mathrm{ns}$$
> 
> Para exigir $t_a=20$ ns, despejamos $1-h=(20-5)/200=0.075$; luego $h=92.5\%$.

Si se compara con una memoria sin caché de latencia $t_p$, el índice de mejora es $\lambda=t_p/t_a$. En el modelo de media ponderada, con $\tau=t_c/t_p$, se obtiene $\lambda=1/(h\tau+1-h)$.

## TAMAÑO DEL BLOQUE

Un bloque demasiado pequeño desaprovecha localidad espacial. Uno demasiado grande tarda más en transferirse y, para una capacidad de caché fija, reduce el número de bloques que caben. También puede cargar datos que nunca se utilizarán. El tamaño óptimo depende de la carga de trabajo y de la jerarquía.

## VARIOS NIVELES

Las cachés L1 suelen ser pequeñas y rápidas; las L2 y L3 suelen ofrecer mayor capacidad. Se distingue tasa de fallos local (respecto a accesos al nivel) y global (respecto a las peticiones originales). Por ejemplo, si L1 falla el 10 % y L2 falla en el 20 % de las peticiones recibidas, solo el 2 % de las peticiones originales llega al siguiente nivel, en ese modelo.

Con penalizaciones adicionales de 8 ns para consultar L2 y 100 ns para memoria, y L1 de 1 ns:

$$t_a=1+0.10(8+0.20\times100)=3.8\ \mathrm{ns}$$

## MODELO DE MEDIA PONDERADA

En el modelo que toma $t_p$ como tiempo total de una referencia que falla, la expresión $t_a=h\,t_c+(1-h)t_p$ permite despejar directamente la razón $\tau=t_c/t_p$. Para $t_c=10$ ns, $t_p=100$ ns y $h=0.8$, se obtiene $t_a=28$ ns, $\tau=0.1$ y $\lambda=100/28\approx3.57$. Si el acceso principal de 100 ns se añade después de los 10 ns de consulta, el resultado pasa a 30 ns. La diferencia procede de la definición del coste del fallo, no de una discrepancia algebraica.
