---
aliases: ["Transistores bipolares (BJT)"]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-01 07:07:46
rating:
tags: [Electronics]
---

# TRANSISTORES BIPOLARES (BJT)

> [!seealso]- MIRA TAMBIÉN
> - [Semiconductores y uniones PN](semiconductors.md)
> - [Electrónica y semiconductores](electronics.md)
> - [Corriente eléctrica y circuitos de corriente continua](../electricity/electric_circuits/electric_current.md)
> - [Resistencia eléctrica y ley de Ohm](../electricity/electric_circuits/ohms_law.md)
> - [Transistores de efecto campo (FET)](field_effect_transistors.md)

> [!important] CONCEPTOS IMPORTANTES
> - Un BJT tiene emisor, base y colector.
> - Hay transistores NPN y PNP, con polaridades de operación opuestas.
> - En región activa, $I_C$ se relaciona aproximadamente con $I_B$ mediante la ganancia de corriente.
> - El transistor puede funcionar como amplificador o conmutador, pero sus modelos dependen de la región de operación.

## DEFINICIÓN

Un **transistor de unión bipolar** (*Bipolar Junction Transistor*, BJT) es un dispositivo semiconductor que permite controlar una corriente entre dos terminales mediante las condiciones eléctricas de un tercero. Se denomina bipolar porque intervienen electrones y huecos en su funcionamiento.

Sus tres regiones semiconductoras forman dos uniones PN. Según el orden de las regiones, se distingue entre **NPN** y **PNP**.

```text
NPN                         PNP
E      B       C            E       B       C
[ N ] [ P ] [ N ]           [ P ] [ N ] [ P ]
      fina                        fina
```

El dibujo muestra el orden de regiones, no sus proporciones reales. Un BJT no equivale simplemente a dos diodos conectados: la geometría, el dopaje y la base delgada permiten que los portadores inyectados por una unión lleguen a la otra.

## TERMINALES

- **Emisor (E):** inyecta portadores hacia la base.
- **Base (B):** región delgada que controla la inyección y el transporte de portadores.
- **Colector (C):** recoge la mayor parte de los portadores que atraviesan la base.

Los nombres y la disposición física de los pines no son universales: deben consultarse para cada componente. En un NPN típico usado en región activa, la unión base-emisor se polariza directamente y la unión base-colector inversamente. Los electrones del emisor atraviesan la base y gran parte llega al colector. Una fracción contribuye a la corriente de base mediante recombinación y otros procesos.

## CORRIENTES Y GANANCIA

Para un NPN en región activa directa, tomando las magnitudes de corriente en sus sentidos habituales:

> [!abstract] FÓRMULAS
> 
> $$I_E=I_C+I_B$$
> 
> $$I_C\approx\beta I_B,\qquad \alpha=\frac{I_C}{I_E}\approx\frac{\beta}{\beta+1}$$
> 
> - $I_E$: corriente de emisor.
> - $I_C$: corriente de colector.
> - $I_B$: corriente de base.
> - $\beta$: ganancia de corriente en región activa (sin unidad).

La ganancia no es constante universal. Depende de la unidad fabricada, corriente, tensión y temperatura. Además, físicamente la inyección está controlada por la tensión base-emisor; la relación con $I_B$ es un modelo de circuito muy útil para una región de operación.

> [!example] EJEMPLO
> En región activa, con $\beta\approx100$ e $I_B=20\ \mu\mathrm A$:
> 
> $$I_C\approx100\times20\ \mu\mathrm A=2\ \mathrm{mA}$$
> 
> $$I_E\approx2.02\ \mathrm{mA}$$
> 
> La fuente conectada al colector proporciona la mayor parte de esa corriente y energía.

## REGIONES DE FUNCIONAMIENTO

| REGIÓN         | UNIÓN BE                            | UNIÓN BC              | APLICACIÓN HABITUAL            |
|:-------------- |:----------------------------------- |:--------------------- |:------------------------------ |
| Corte          | Sin polarización directa apreciable | Habitualmente inversa | Interruptor abierto aproximado |
| Activa directa | Directa                             | Inversa               | Amplificación                  |
| Saturación     | Directa                             | Directa               | Interruptor cerrado aproximado |

Existe también la región activa inversa, menos habitual. En corte todavía puede haber fugas. En saturación queda una pequeña tensión colector-emisor, dependiente de la corriente y del componente; no equivale a un cortocircuito ideal.

## CONMUTACIÓN

Considérese un NPN con emisor a tierra, colector conectado a una carga resistiva hacia una fuente y base controlada mediante una resistencia.

```text
      Vcc
       |
      [Rc]
       |
       C
Vin-[Rb]-B  NPN
       E
       |
      GND
```

Con una entrada baja, el transistor está aproximadamente en corte; la tensión de colector se aproxima a $V_{CC}$. Con una entrada suficientemente alta, la corriente de base puede llevar al transistor a saturación y el colector queda a una tensión baja. Esto produce una salida inversora.

> [!example] EJEMPLO
> $V_{CC}=5\ \mathrm V$, $R_C=1\ \mathrm{k\Omega}$ y $\beta\approx100$. Si la base recibe una corriente de 0.2 mA, la fórmula de región activa predeciría 20 mA. Sin embargo, la fuente y la resistencia solo permiten cerca de 5 mA. Suponiendo $V_{CE(\mathrm{sat})}=0.2\ \mathrm V$:
> 
> $$I_C\approx\frac{5-0.2}{1000}=4.8\ \mathrm{mA}$$
> 
> El transistor está saturado y no se debe seguir aplicando $I_C=\beta I_B$.

## AMPLIFICACIÓN

Para amplificar, se fija un punto de funcionamiento en región activa (polarización DC) y se superpone una señal variable pequeña. Una variación de corriente de colector produce una variación de tensión sobre la resistencia de carga. En el circuito de emisor común, $V_C=V_{CC}-R_C I_C$: cuando la corriente aumenta, la tensión del colector disminuye.

Si la señal es demasiado grande, puede llevar el transistor a corte o saturación y distorsionar la salida. La potencia adicional de la señal amplificada se obtiene de la alimentación.

> [!note] COMPARACIÓN CON FET
> En los FET el control se realiza mediante un campo eléctrico creado por la tensión de puerta. En los BJT, la unión base-emisor inyecta portadores y existe corriente de base. Ambos pueden amplificar o conmutar, pero sus ecuaciones, regiones de operación y resistencias de entrada son diferentes.
