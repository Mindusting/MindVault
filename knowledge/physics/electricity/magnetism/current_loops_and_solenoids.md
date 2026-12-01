---
aliases: [Espiras, imanes y solenoides]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-01 06:24:45
rating:
tags: [Electricity]
---

# ESPIRAS, IMANES Y SOLENOIDES

> [!seealso]- MIRA TAMBIÉN
> - [Campo magnético](magnetic_field.md)
> - [Fuerza magnética y fuerza de Lorentz](magnetic_force.md)
> - [Ley de Biot-Savart](biot_savart_law.md)
> - [Ley de Ampère](ampere_law.md)
> - [Inductancia y energía magnética](../electromagnetic_induction/inductance.md)

> [!important] CONCEPTOS IMPORTANTES
> - Una espira es una vuelta de un conductor que puede transportar corriente.
> - Una espira con corriente se comporta como un dipolo magnético.
> - Un solenoide largo genera un campo aproximadamente uniforme en su interior.
> - El momento del par tiende a alinear el momento magnético con el campo exterior.

## ESPIRA

Una **espira** es un conductor que forma un lazo, por ejemplo circular. Cuando circula corriente por él, se genera un campo magnético. Si enrollamos varias vueltas de conductor, formamos una bobina.

Para determinar el sentido del campo en el centro de una espira, curvamos los dedos de la mano derecha siguiendo la corriente convencional. El pulgar señala el sentido del campo a través de la espira.

> [!abstract] CAMPO EN EL CENTRO DE UNA ESPIRA CIRCULAR
> 
> $$B=\frac{\mu_0 I}{2a}$$
> 
> - $a$: radio (m).
> - $I$: intensidad de corriente (A).
> - $\mu_0$: permeabilidad del vacío.
> 
> Si hay $N$ espiras circulares iguales muy próximas, el campo en su centro se multiplica aproximadamente por $N$.

## MOMENTO MAGNÉTICO

Una espira de área $A$ recorrida por una corriente $I$ posee un momento dipolar magnético. Si la bobina tiene $N$ vueltas:

$$\vec\mu=NIA\hat n$$

La normal $\hat n$ se elige con la regla de la mano derecha. La unidad de $\mu$ es $\mathrm{A\cdot m^2}$.

Cuando se introduce la espira en un campo magnético uniforme, las fuerzas sobre lados opuestos pueden producir un par que la hace girar aunque la fuerza total sea nula.

> [!abstract] MOMENTO DEL PAR Y ENERGÍA
> 
> $$\vec\tau=\vec\mu\times\vec B,\qquad \tau=\mu B\sin\theta$$
> 
> $$U=-\vec\mu\cdot\vec B=-\mu B\cos\theta$$
> 
> $\theta$ es el ángulo entre la normal de la espira y el campo. El mínimo de energía corresponde a los vectores alineados en el mismo sentido.

> [!example] EJEMPLO
> Una bobina de 10 espiras, área $0.01\ \mathrm{m^2}$ por espira y corriente $2\ \mathrm A$ tiene $\mu=10\times2\times0.01=0.2\ \mathrm{A\cdot m^2}$.
> 
> En un campo de $0.5\ \mathrm T$ perpendicular al momento magnético, $\tau=0.2\times0.5=0.1\ \mathrm{N\cdot m}$.

## SOLENOIDE

Un **solenoide** es una bobina alargada con muchas espiras próximas enrolladas en forma de hélice. Las contribuciones magnéticas de las espiras se refuerzan en el interior.

```text
      campo exterior (retorno)
    <--------------------------
   /   ))))))))))))))))))))    \
  |    -------------------->    |
   \   ))))))))))))))))))))    /
    <--------------------------
```

> [!abstract] FÓRMULA
> 
> $$B\approx\mu_0 n I=\mu_0\frac{N}{l}I$$
> 
> - $N$: número de espiras.
> - $l$: longitud de la bobina (m).
> - $n=N/l$: densidad de espiras ($\mathrm{m^{-1}}$).
> 
> Aproximación para un solenoide largo de núcleo de aire o vacío, en su región central. El campo exterior es pequeño en comparación con el interior; cerca de los extremos deja de ser uniforme.

> [!example] EJEMPLO
> Un solenoide de 500 espiras, longitud $0.25\ \mathrm m$ y corriente $2\ \mathrm A$.
> 
> $$n=500/0.25=2000\ \mathrm{m^{-1}}$$
> 
> $$B\approx4\pi\times10^{-7}\times2000\times2\approx5.03\times10^{-3}\ \mathrm T$$

Un núcleo ferromagnético puede aumentar considerablemente el campo. Una bobina con núcleo magnético y corriente controlada permite construir un electroimán. Su respuesta no tiene por qué ser lineal a corrientes elevadas.
