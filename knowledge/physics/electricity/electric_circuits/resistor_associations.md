---
aliases: ["Asociaciones de resistencias"]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-01 07:19:42
rating:
tags: [Electricity]
---

# ASOCIACIONES DE RESISTENCIAS

> [!seealso]- MIRA TAMBIÉN
> - [Resistencia eléctrica y ley de Ohm](ohms_law.md)
> - [Corriente eléctrica y circuitos de corriente continua](electric_current.md)
> - [Leyes de Kirchhoff](kirchhoff_laws.md)

> [!important] CONCEPTOS IMPORTANTES
> - En serie circula la misma corriente por todos los componentes.
> - En paralelo los componentes tienen la misma diferencia de potencial.
> - La resistencia equivalente conserva el comportamiento eléctrico visto desde los terminales.
> - La forma del dibujo no determina si dos resistencias están en serie o en paralelo; importan sus conexiones.

## DEFINICIÓN

Una **resistencia equivalente** es una resistencia única que, conectada en lugar de un conjunto de resistencias, produce la misma relación entre tensión y corriente en sus dos terminales. No reproduce necesariamente las tensiones y corrientes internas del conjunto.

## ASOCIACIÓN EN SERIE

Dos resistencias están en serie si comparten un nodo sin otras ramas conectadas a él. La corriente que sale de una entra íntegramente en la otra, por conservación de carga.

```text
A ----[ R1 ]----[ R2 ]----[ R3 ]---- B
                   I ->
```

La tensión total es la suma de las caídas:

$$V=V_1+V_2+\cdots+V_n=I(R_1+R_2+\cdots+R_n)$$

> [!abstract] FÓRMULA
> 
> $$R_{\mathrm{eq}}=\sum_{k=1}^n R_k$$
> 
> Para $n$ resistencias iguales de valor $R$, $R_{\mathrm{eq}}=nR$.

### DIVISOR DE TENSIÓN

En dos resistencias en serie alimentadas por $V_s$:

$$V_2=V_s\frac{R_2}{R_1+R_2}$$

Esta fórmula supone que no hay una carga adicional conectada en paralelo con $R_2$. Si se conecta otra resistencia, se debe recalcular la equivalente de esa rama.

> [!example] EJEMPLO
> Se conectan $2\ \Omega$, $4\ \Omega$ y $6\ \Omega$ en serie a 12 V. La resistencia equivalente es $12\ \Omega$ y la corriente 1 A. Las caídas son 2, 4 y 6 V, respectivamente. Suman los 12 V de la fuente.

## ASOCIACIÓN EN PARALELO

Dos resistencias están en paralelo si ambos terminales están conectados a los mismos dos nodos. Las corrientes se reparten entre las ramas, pero todas tienen la misma tensión.

```text
       +----[ R1 ]----+
A -----+----[ R2 ]----+----- B
       +----[ R3 ]----+
```

Como $I=I_1+\cdots+I_n$ y cada $I_k=V/R_k$:

> [!abstract] FÓRMULA
> 
> $$\frac{1}{R_{\mathrm{eq}}}=\sum_{k=1}^n\frac{1}{R_k}$$
> 
> Para dos resistencias:
> 
> $$R_{\mathrm{eq}}=\frac{R_1R_2}{R_1+R_2}$$
> 
> Para $n$ resistencias iguales, $R_{\mathrm{eq}}=R/n$.

La resistencia equivalente de varias resistencias positivas y finitas en paralelo es menor que cualquiera de ellas. Se añaden caminos para el transporte de carga.

### DIVISOR DE CORRIENTE

Para dos resistencias en paralelo, la corriente en $R_1$ es:

$$I_1=I_{\mathrm{total}}\frac{R_2}{R_1+R_2}$$

La rama de menor resistencia conduce más corriente. También puede calcularse directamente $I_1=V/R_1$ una vez conocida la tensión común.

> [!example] EJEMPLO
> Dos resistencias de $6\ \Omega$ y $3\ \Omega$ están en paralelo a 12 V.
> 
> $$R_{\mathrm{eq}}=\frac{6\times3}{6+3}=2\ \Omega$$
> 
> Las corrientes de rama son 2 A y 4 A. Su suma, 6 A, coincide con $12/2$.

## ASOCIACIÓN MIXTA

En una asociación mixta se reducen primero los grupos cuya conexión es inequívocamente serie o paralelo, hasta obtener una resistencia equivalente. Después se deshacen las reducciones para recuperar corrientes y tensiones originales.

> [!example] EJEMPLO
> Fuente de 12 V; $R_1=2\ \Omega$ en serie con un paralelo de $R_2=6\ \Omega$ y $R_3=3\ \Omega$.
> 
> ```text
> A --[ R1 ]--+--[ R2 ]--+-- B
>             |          |
>             +--[ R3 ]--+
> ```
> 
> 1. $R_{23}=6\times3/(6+3)=2\ \Omega$.
> 2. $R_{\mathrm{eq}}=2+2=4\ \Omega$.
> 3. $I_{\mathrm{total}}=12/4=3\ \mathrm A$.
> 4. La caída en $R_1$ es 6 V y en el paralelo quedan 6 V.
> 5. $I_2=6/6=1\ \mathrm A$; $I_3=6/3=2\ \mathrm A$.
> 
> La potencia total es $12\times3=36\ \mathrm W$. Las resistencias absorben $18+6+12=36\ \mathrm W$.

## CUÁNDO NO SE PUEDE REDUCIR

Un puente resistivo con una rama que une los puntos intermedios de dos divisores no es, en general, reducible solo con estas dos reglas. Los nodos intermedios tienen más de dos ramas. En tales casos se aplican las [Leyes de Kirchhoff](kirchhoff_laws.md).
