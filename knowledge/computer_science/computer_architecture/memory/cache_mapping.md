---
aliases: [Cache mapping]
author: Mindusting
corrected: false
creationDate: 2026-12-01 10:35:01
headerFile: false
modificationDate: 2026-12-01 11:36:02
rating: 
tags: [ComputerArchitecture]
---

# CORRESPONDENCIA DE MEMORIA CACHÉ

> [!seealso]- MIRA TAMBIÉN
> - [Memoria caché](cache_memory.md)
> - [Políticas de reemplazo](cache_policies.md)

> [!important] CONCEPTOS IMPORTANTES
> - La correspondencia determina en qué líneas puede residir un bloque.
> - La dirección se divide en etiqueta, índice y desplazamiento, según la organización.
> - El desplazamiento depende de la unidad direccionable: byte o palabra.

## DEFINICIÓN

Como la caché tiene menos líneas que bloques de memoria principal, se necesita una regla de **correspondencia** que determine dónde puede guardarse cada bloque. Las tres organizaciones básicas son directa, completamente asociativa y asociativa por conjuntos.

## CÁLCULO GENERAL

Sea $A$ una dirección expresada en unidades direccionables (bytes o palabras), $B$ el tamaño del bloque en esas unidades y $S$ el número de conjuntos.

> [!abstract] CAMPOS DE DIRECCIÓN
> 
> $$b=\left\lfloor\frac{A}{B}\right\rfloor,\quad d=A\bmod B$$
> 
> $$i=b\bmod S,\quad t=\left\lfloor\frac{b}{S}\right\rfloor$$
> 
> - $b$: número de bloque.
> - $d$: desplazamiento dentro del bloque.
> - $i$: conjunto.
> - $t$: etiqueta.
> 
> Para una caché de capacidad de datos $C$, líneas de $B$ unidades y $W$ vías: $L=C/B$ líneas, $S=L/W$ conjuntos. Si $B$ y $S$ son potencias de dos y la dirección tiene $n$ bits:
> 
> $$n_d=\log_2 B,\quad n_i=\log_2 S,\quad n_t=n-n_i-n_d$$

```text
+-----------------+----------+---------------+
| Etiqueta        | Conjunto | Desplazamiento|
+-----------------+----------+---------------+
        bits altos                  bits bajos
```

## CORRESPONDENCIA DIRECTA

Cada bloque solo puede almacenarse en una línea. Equivale a $W=1$. La línea se obtiene calculando $b\bmod L$. Es sencilla y permite consultar una única etiqueta, pero bloques diferentes que comparten índice pueden expulsarse mutuamente.

> [!example] EJEMPLO
> Memoria principal de $64\mathrm{K}\times16$ bits y caché de $1\mathrm{K}\times16$ bits, ambas direccionadas por palabras, con 4 palabras por línea.
> - Dirección: 16 bits.
> - Líneas: $1024/4=256$.
> - Desplazamiento: 2 bits; índice: 8; etiqueta: 6.
> Para la dirección `0x1234`, $b=1165$, $d=0$, $i=141$, $t=4$.

## CORRESPONDENCIA COMPLETAMENTE ASOCIATIVA

Un bloque se puede colocar en cualquier línea. Hay un único conjunto ($S=1$) y tantas vías como líneas. No existe campo de índice. Para encontrar el dato se comparan las etiquetas candidatas, habitualmente en paralelo. Se reducen fallos por conflicto, a cambio de más hardware de comparación y lógica de reemplazo.

## CORRESPONDENCIA ASOCIATIVA POR CONJUNTOS

La caché se divide en conjuntos de varias vías. El bloque solo puede ir en su conjunto, pero puede ocupar cualquiera de sus vías. Se consulta el índice y se comparan las etiquetas de ese conjunto.

> [!example] EJEMPLO
> Caché de 64 líneas y 4 vías, memoria de 4096 bloques de 128 palabras.
> - $S=64/4=16$ conjuntos, 4 bits de índice.
> - Cada bloque tiene 128 palabras, 7 bits de desplazamiento.
> - La memoria contiene $4096\times128=2^{19}$ palabras, 19 bits de dirección.
> - Etiqueta: $19-7-4=8$ bits.
> 
> ```text
> etiqueta (8) | conjunto (4) | palabra (7)
> ```

## EJEMPLO CON DIRECCIONES DE BYTE

Para 32 bits de dirección, caché de 256 KiB, líneas de 64 bytes y 4 vías:

- Líneas: $2^{18}/2^6=4096$.
- Conjuntos: $4096/4=1024$.
- Desplazamiento: 6 bits, índice: 10 bits, etiqueta: 16 bits.

La capacidad nominal de 256 KiB se refiere a datos. La memoria física necesaria es mayor por etiquetas, bits válidos, información de reemplazo y, si procede, bits sucios.

## NOTAS

Si un ejercicio ofrece capacidad en bytes pero direcciones en palabras, convierte primero todas las cantidades a la misma unidad. El número de vías no se suma al número de bits de índice: se selecciona una vía comparando etiquetas.
