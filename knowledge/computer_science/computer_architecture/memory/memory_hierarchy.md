---
aliases: [Memory hierarchy]
author: Mindusting
corrected: false
creationDate: 2026-12-01 10:35:01
headerFile: false
modificationDate: 2026-12-01 11:39:30
rating: 
tags: [ComputerArchitecture]
---

# JERARQUÍA DE MEMORIA

> [!seealso]- MIRA TAMBIÉN
> - [Unidad de memoria](memory.md)
> - [Memoria caché](cache_memory.md)
> - [Almacenamiento secundario](secondary_storage.md)

> [!important] CONCEPTOS IMPORTANTES
> - No existe una tecnología óptima en velocidad, capacidad y coste a la vez.
> - La localidad temporal favorece reutilizar datos recientes; la espacial favorece traer datos próximos.
> - Cada nivel tiene su propia unidad de transferencia.

## DEFINICIÓN

La **jerarquía de memoria** organiza el almacenamiento en niveles. Los recursos cercanos a la CPU son rápidos, pequeños y costosos por bit. Los más alejados suelen ser más grandes y baratos por bit, pero presentan mayor latencia. El objetivo es que la mayor parte de los accesos se resuelvan en niveles rápidos sin renunciar a una gran capacidad total.

```text
Registros         menor capacidad
Cache L1          menor latencia
Cache L2/L3
Memoria principal
SSD / HDD         mayor capacidad
Archivo externo   menor coste por bit (tendencia)
```

La ubicación física de los niveles depende del computador. Las cachés suelen ser SRAM; la memoria principal suele ser DRAM; el almacenamiento persistente utiliza flash o soportes magnéticos.

## PRINCIPIO DE LOCALIDAD

La **localidad temporal** es la tendencia a volver a usar una posición de memoria en un intervalo corto. La **localidad espacial** es la tendencia a utilizar posiciones cercanas a una que acaba de usarse. Son propiedades estadísticas de los programas, no garantías.

> [!example] EJEMPLO EN C
> 
> ```c
> int sum = 0;
> for (int i = 0; i < 100; ++i) {
>     sum += values[i];
> }
> ```
> Las instrucciones del bucle y el acumulador se reutilizan (localidad temporal). Los elementos consecutivos de `values` ocupan direcciones próximas (localidad espacial). Una línea de caché que contiene varios elementos permite que los siguientes accesos sean aciertos.

## INTERCAMBIO ENTRE NIVELES

- CPU y registros: valores de operaciones individuales.
- Caché y memoria principal: bloques o líneas de caché.
- Memoria principal y almacenamiento: bloques del dispositivo o páginas gestionadas por el sistema operativo.

Una caché mantiene copias de una parte de los datos de otro nivel. Un fallo obliga a consultar un nivel inferior. La gestión de memoria virtual, cuando existe, usa además traducción de direcciones y puede mover páginas; no es lo mismo que una caché de datos.

## EJEMPLO DE COSTE

Si un nivel rápido resuelve 95 de cada 100 accesos, solo cinco tienen que bajar al siguiente nivel. El rendimiento depende tanto de esa proporción como de la penalización de cada fallo. Por eso una pequeña reducción del porcentaje de fallos puede ser importante cuando el nivel inferior es mucho más lento.

## NOTAS

- Aumentar la capacidad de un nivel puede reducir fallos, pero también aumentar latencia y coste.
- Las capacidades no siempre se suman: una misma información puede estar presente en varios niveles.
- El acceso aleatorio no implica latencia nula y el almacenamiento no volátil no es necesariamente lento en todos los casos.
