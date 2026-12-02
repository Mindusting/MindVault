---
aliases: ["Transistores de efecto campo (FET)"]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-01 07:08:07
rating:
tags: [Electronics]
---

# TRANSISTORES DE EFECTO CAMPO (FET)

> [!seealso]- MIRA TAMBIÉN
> - [Semiconductores y uniones PN](semiconductors.md)
> - [Transistores bipolares (BJT)](bipolar_junction_transistors.md)
> - [Transistores MOSFET](mosfets.md)
> - [Electrónica y semiconductores](electronics.md)

> [!important] CONCEPTOS IMPORTANTES
> - El FET controla un canal conductor mediante un campo eléctrico.
> - Sus terminales funcionales son puerta, fuente y drenador.
> - El JFET utiliza una unión PN; el MOSFET utiliza una puerta aislada.
> - La tensión de control se mide respecto a la fuente, no necesariamente respecto a tierra.

## DEFINICIÓN

Un **transistor de efecto campo** (*Field-Effect Transistor*, FET) es un semiconductor en el que un campo eléctrico controla la conducción de un canal. Se clasifica habitualmente como dispositivo unipolar porque la conducción del canal se debe principalmente a un tipo de portador mayoritario: electrones en canal N o huecos en canal P.

El campo eléctrico se establece mediante una tensión de puerta, de modo que no es necesario inyectar una corriente de base como en un BJT. Esto permite obtener una resistencia de entrada elevada, aunque todo dispositivo real tiene fugas y capacitancias.

## TERMINALES

- **Puerta (G, *gate*):** electrodo que controla el estado del canal.
- **Fuente (S, *source*):** terminal desde el que se suministran los portadores del canal en el modelo habitual.
- **Drenador (D, *drain*):** terminal que recoge portadores.

En muchos MOSFET existe también un cuarto terminal de cuerpo o sustrato (*bulk/body*, B), que suele conectarse internamente o a una tensión de referencia.

> [!abstract] TENSIONES DE CONTROL
> 
> $$V_{GS}=V_G-V_S,\qquad V_{DS}=V_D-V_S$$
> 
> El campo de puerta depende de las diferencias de potencial, no solo del valor absoluto de $V_G$.

> [!example] EJEMPLO
> Un transistor de canal N tiene la puerta a 5 V y la fuente a 2 V respecto a tierra. La tensión de control es $V_{GS}=5-2=3\ \mathrm V$. Si ambos terminales aumentan 1 V respecto a tierra, $V_{GS}$ no cambia.

## JFET (JUNCTION FET)

En un JFET de canal N existe una región conductora tipo N con terminales en sus extremos. Una región P forma una unión PN con el canal. La puerta controla el ancho de la zona de agotamiento mediante polarización inversa.

```text
          puerta P
           [  G  ]
   +---- zona agotada ----+
S  |       canal N        |  D
o--+----------------------+--o
         zona agotada
```

Al hacer la puerta más negativa respecto a la fuente, la región de agotamiento aumenta y reduce la sección conductora disponible. Si se alcanza una tensión de corte apropiada, el canal se cierra aproximadamente. En un JFET de canal P se invierten las polaridades y los portadores mayoritarios.

### MODELO SIMPLIFICADO

Un JFET de canal N es normalmente conductor a $V_{GS}=0$ (modo de agotamiento). En la región de saturación, un modelo aproximado de transferencia es:

$$I_D=I_{DSS}\left(1-\frac{V_{GS}}{V_P}\right)^2$$

- $I_{DSS}$: corriente de drenador de saturación para $V_{GS}=0$.
- $V_P$ (negativa en canal N): tensión de corte de puerta en este modelo.
- Aplicable aproximadamente para $V_P\le V_{GS}\le0$ y con $V_{DS}$ suficiente para saturación.

> [!example] EJEMPLO
> Si $I_{DSS}=8\ \mathrm{mA}$ y $V_P=-4\ \mathrm V$, para $V_{GS}=-2\ \mathrm V$ se obtiene $I_D\approx8(1-0.5)^2=2\ \mathrm{mA}$. En corte ideal, $V_{GS}=V_P$ y la corriente tiende a cero.

## MOSFET (METAL-OXIDE-SEMICONDUCTOR FET)

En el MOSFET la puerta está aislada del semiconductor mediante un dieléctrico. La tensión de puerta modifica la concentración de portadores cerca de la interfaz y controla la aparición o desaparición de un canal. La puerta se comporta en parte como una capacitancia: puede requerir corriente al cambiar de tensión aunque la corriente continua de entrada sea muy pequeña.

Existen MOSFET de **enriquecimiento** (normalmente apagados a tensión de puerta nula en el modelo ideal) y de **agotamiento** (normalmente conductores). Los primeros son muy importantes en lógica CMOS. Su funcionamiento se desarrolla en [Transistores MOSFET](mosfets.md).

## DIFERENCIAS ENTRE BJT, JFET Y MOSFET

| PROPIEDAD                | BJT                           | JFET                      | MOSFET                        |
|:------------------------ |:----------------------------- |:------------------------- |:----------------------------- |
| Terminal de control      | Base                          | Puerta                    | Puerta                        |
| Mecanismo principal      | Inyección por unión           | Campo de unión PN inversa | Campo a través de dieléctrico |
| Corriente DC de entrada  | Necesaria en operación normal | Fuga pequeña              | Fuga pequeña                  |
| Canal normal sin control | No corresponde                | Generalmente conductor    | Depende del tipo              |

La resistencia de entrada alta y las propiedades de ruido de algunos FET los hacen útiles en circuitos analógicos. Los MOSFET permiten integrar muchos interruptores en un chip, razón por la que se utilizan extensamente en lógica digital y memorias.
