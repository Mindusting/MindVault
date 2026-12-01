---
aliases: [Floating point arithmetic, FPU]
author: Mindusting
corrected: false
creationDate: 2026-12-01 08:38:06
headerFile: false
modificationDate: 2026-12-01 09:21:08
rating: 
tags: [Binary, DigitalLogic]
---

# ARITMÉTICA EN COMA FLOTANTE

> [!seealso]- MIRA TAMBIÉN
> - [Coma flotante IEEE 754](../representation/ieee754.md)
> - [Coma fija](../representation/fixed_point.md)
> - [ALU](alu.md)

> [!important] CONCEPTOS IMPORTANTES
> - Sumar números en coma flotante requiere alinear sus exponentes.
> - Multiplicar y dividir permite operar con los significandos y exponentes por separado.
> - Los resultados deben normalizarse y redondearse al formato de destino.

## DEFINICIÓN

Un número binario normalizado de coma flotante se puede expresar como $x=(-1)^s M\cdot 2^e$, donde $M$ es el significando y $e$ el exponente real. En IEEE 754 los exponentes se almacenan con sesgo y los valores especiales tienen reglas propias. Para explicar las operaciones se usarán exponentes reales y significandos escritos en binario.

## SUMA Y RESTA

Antes de sumar significandos, ambas cantidades deben compartir exponente. Se desplaza hacia la derecha el significando de menor exponente, aumentando su exponente hasta igualarlos. A continuación se suman o restan los significandos teniendo en cuenta sus signos. Se normaliza y redondea el resultado.

> [!example] EJEMPLO
> Sumar 6 y 1.5:
> 
> $$6=1.10_2\cdot 2^2$$
> 
> $$1.5=1.10_2\cdot 2^0=0.0110_2\cdot2^2$$
> 
> $$ (1.1000_2+0.0110_2)\cdot2^2=1.1110_2\cdot2^2=7.5$$
> 
> El desplazamiento puede eliminar bits de baja posición si la precisión interna es limitada. En una implementación correcta se conserva información suficiente para redondear.

## MULTIPLICACIÓN

> [!abstract] FÓRMULA
> 
> $$xy=(-1)^{s_x\oplus s_y}(M_xM_y)2^{e_x+e_y}$$

Se combinan los signos mediante XOR, se multiplican significandos y se suman exponentes reales. Después se normaliza y redondea.

> [!example] EJEMPLO
> 
> $$3\times 6=(1.1_2\cdot2^1)(1.1_2\cdot2^2)$$
> 
> $$=10.01_2\cdot2^3=1.001_2\cdot2^4=18$$

## DIVISIÓN

> [!abstract] FÓRMULA
> 
> $$\frac{x}{y}=(-1)^{s_x\oplus s_y}\frac{M_x}{M_y}2^{e_x-e_y}$$

Para operandos finitos normales con divisor distinto de cero, se dividen significandos y se restan exponentes reales. El cociente se normaliza y redondea. Por ejemplo, $6/1.5=(1.1_2/1.1_2)\cdot2^{2-0}=4$.

## LIMITACIONES

- **Redondeo:** no todos los resultados exactos caben en el significando.
- **Overflow:** el resultado excede el intervalo finito, con tratamiento según el modo de redondeo.
- **Underflow:** un resultado muy pequeño puede ser subnormal o redondearse a cero.
- **Valores especiales:** operaciones con infinitos, NaN y ceros con signo siguen las reglas de IEEE 754.

> [!note] NOTA
> La expresión $(a+b)+c$ puede tener un resultado distinto de $a+(b+c)$ en coma flotante debido a los redondeos intermedios. Muchos procesadores disponen de una unidad de coma flotante (FPU) especializada en estas operaciones.
