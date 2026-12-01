---
aliases: ["Corriente eléctrica y circuitos de corriente continua"]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-01 07:19:04
rating:
tags: [Electricity]
---

# CORRIENTE ELÉCTRICA Y CIRCUITOS DE CORRIENTE CONTINUA

> [!seealso]- MIRA TAMBIÉN
> - [Circuitos eléctricos](electric_circuits.md)
> - [Carga eléctrica](../electrostatics/electric_charge.md)
> - [Potencial eléctrico](../electrostatics/electric_potential.md)
> - [Resistencia eléctrica y ley de Ohm](ohms_law.md)
> - [Leyes de Kirchhoff](kirchhoff_laws.md)

> [!important] CONCEPTOS IMPORTANTES
> - La intensidad mide la cantidad de carga que atraviesa una sección por unidad de tiempo.
> - El sentido convencional de la corriente es el del movimiento de cargas positivas.
> - Una diferencia de potencial no garantiza corriente si no existe un camino conductor cerrado.
> - La fuente suministra energía, no crea las cargas que circulan por el circuito.

## DEFINICIÓN

La **corriente eléctrica** es el transporte ordenado de carga eléctrica. En los metales, los portadores móviles son principalmente electrones; en un electrolito también pueden desplazarse iones positivos y negativos. El campo eléctrico ejerce una fuerza sobre los portadores y produce un movimiento medio, superpuesto a su movimiento térmico.

La **intensidad de corriente** indica cuánta carga neta atraviesa una sección orientada del conductor por unidad de tiempo. No indica la velocidad individual de cada electrón.

> [!abstract] FÓRMULA
> 
> $$I_{\mathrm{media}}=\frac{\Delta Q}{\Delta t},\qquad I(t)=\frac{dQ}{dt}$$
> 
> - $I$: intensidad (A).
> - $\Delta Q$: carga neta que cruza la sección en el sentido de referencia (C).
> - $\Delta t$: intervalo de tiempo (s).
> 
> $$1\ \mathrm{A}=1\ \mathrm{C/s}$$

Cuando $I$ es constante, $\Delta Q=I\Delta t$. Si cambia, la carga transferida se obtiene mediante la integral $\Delta Q=\int I(t)\,dt$.

> [!example] EJEMPLO
> Por un conductor pasan $12\ \mathrm C$ en $4\ \mathrm s$.
> 
> $$I=12/4=3\ \mathrm A$$
> 
> Si el transporte se debe solo a electrones, el número neto de electrones que cruza la sección en sentido contrario a la corriente es $12/(1.602\times10^{-19})\approx7.49\times10^{19}$.

## SENTIDO DE LA CORRIENTE

El sentido convencional se estableció antes de conocer la naturaleza de los electrones. Por ello, en el circuito externo de una pila, la corriente se representa desde el terminal positivo hacia el negativo. Los electrones se desplazan, en promedio, al contrario.

```text
          corriente convencional ->
       +--------- [R] ------------+
       |                          |
       +---- (+) fuente (-) ------+
          <- movimiento electrones
```

La flecha es una referencia elegida para plantear las ecuaciones. Una intensidad negativa significa que el sentido real es el contrario, no que exista una corriente físicamente imposible.

## ELEMENTOS DE UN CIRCUITO

- **Fuente:** mantiene una diferencia de potencial transformando otra forma de energía (química, mecánica, etc.) en eléctrica.
- **Conductores:** conectan los terminales; en el modelo ideal no tienen caída de tensión.
- **Carga o receptor:** transforma o almacena energía eléctrica. Por ejemplo, una resistencia, un motor o un condensador.
- **Interruptor:** abre o cierra un camino conductor.
- **Nodo:** conjunto de puntos unidos por conductores ideales, todos al mismo potencial.
- **Rama:** camino entre nodos por el que circula una corriente; **malla:** lazo elemental cerrado en un circuito plano.

## CORRIENTE CONTINUA (DC)

En **corriente continua** (*direct current*, DC) la corriente no invierte su sentido. Puede ser constante o variar sin cambiar de signo. Una pila conectada a una resistencia fija produce aproximadamente una corriente constante. Un condensador durante la carga produce corriente continua transitoria, que disminuye con el tiempo.

En un **circuito abierto**, el camino está interrumpido e idealmente no circula corriente. En un **cortocircuito**, dos puntos quedan conectados por una resistencia muy pequeña, por lo que la corriente puede ser muy grande si hay una fuente. En una fuente real la corriente queda limitada por resistencias internas y mecanismos de protección.

## FUERZA ELECTROMOTRIZ Y ENERGÍA

La **fuerza electromotriz** ($\mathcal E$) es la energía que una fuente entrega por unidad de carga; se expresa en voltios, no en newtons. Para una fuente ideal, coincide con la diferencia de potencial entre sus terminales. Una fuente real con resistencia interna $r$ que entrega corriente tiene tensión terminal $V=\mathcal E-Ir$.

La energía transferida por una carga $Q$ que atraviesa una diferencia de potencial $V$ es, en magnitud, $W=QV$. Para un receptor con la convención pasiva (la corriente entra por el terminal positivo):

> [!abstract] FÓRMULA
> 
> $$P=VI,\qquad W=Pt\quad\text{(si P es constante)}$$
> 
> - $P$: potencia absorbida (W).
> - $W$: energía transferida (J).

> [!example] EJEMPLO
> Una fuente ideal de 5 V alimenta un receptor con una corriente constante de 0.2 A durante 10 s. El receptor absorbe $P=5\times0.2=1\ \mathrm W$ y $W=1\times10=10\ \mathrm J$. Han circulado 2 C, pero esa carga no se ha consumido: ha transportado energía.

## MEDIDA

Un amperímetro se conecta en serie con la rama cuya corriente se quiere medir; un voltímetro se conecta en paralelo entre los dos puntos cuya diferencia de potencial interesa. Idealmente, el primero tiene resistencia nula y el segundo infinita. Las medidas reales alteran ligeramente el circuito.

> [!note] NOTA
> No confundir la intensidad (A), la tensión (V), la potencia (W) y la energía (J). Son magnitudes diferentes, aunque estén relacionadas.
