---
aliases: ["Semiconductores y uniones PN"]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-01 07:16:27
rating:
tags: [Electronics]
---

# SEMICONDUCTORES Y UNIONES PN

> [!seealso]- MIRA TAMBIÉN
> - [Electrónica y semiconductores](electronics.md)
> - [Conductores y aislantes](../electricity/electrostatics/conductors_and_insulators.md)
> - [Fotones y efecto fotoeléctrico](../optics/photoelectric_effect.md)
> - [Transistores bipolares (BJT)](bipolar_junction_transistors.md)
> - [Transistores de efecto campo (FET)](field_effect_transistors.md)
> - [Transistores MOSFET](mosfets.md)

> [!important] CONCEPTOS IMPORTANTES
> - Un semiconductor tiene una conductividad que depende de temperatura, dopaje y campos aplicados.
> - Los electrones y los huecos pueden transportar carga.
> - El dopaje tipo N aumenta los electrones mayoritarios; el tipo P aumenta los huecos mayoritarios.
> - La región de agotamiento de una unión PN controla la conducción.

## DEFINICIÓN

Un **semiconductor** es un material cuya estructura electrónica permite controlar su conductividad eléctrica. El silicio es un ejemplo fundamental en electrónica. Sus propiedades no se explican solo diciendo que conduce peor que un metal y mejor que un aislante: es la posibilidad de modificar la concentración y el movimiento de sus portadores lo que permite fabricar diodos, transistores y sensores.

## BANDAS DE ENERGÍA

En un sólido cristalino, las interacciones entre muchos átomos producen conjuntos de estados energéticos permitidos llamados **bandas**. La banda de valencia contiene estados ligados relevantes para los enlaces; la banda de conducción contiene estados que permiten el transporte de electrones. Entre ambas puede existir una **banda prohibida** de energía $E_g$.

```text
Energia ^
        |
        |   banda de conduccion
        |  =====================
        |           Eg
        |  =====================
        |   banda de valencia
        +------------------------
```

En un semiconductor intrínseco ideal a temperatura muy baja, la banda de valencia está llena y la de conducción vacía. La energía térmica o la absorción de fotones pueden excitar electrones hacia la banda de conducción. La banda prohibida del silicio cerca de temperatura ambiente es aproximadamente 1.12 eV; su valor depende de la temperatura.

## ELECTRONES Y HUECOS

Cuando un electrón abandona un estado ocupado de la banda de valencia, deja una ausencia denominada **hueco**. Otros electrones pueden ocupar esa vacante, haciendo que la ausencia se desplace como un portador efectivo de carga positiva.

```text
Movimiento de electrones de valencia: <-
[ e ][ e ][   ][ e ][ e ]
[ e ][ e ][ e ][   ][ e ]
Movimiento efectivo del hueco:        ->
```

En un semiconductor intrínseco se generan electrones y huecos en pares. Un electrón y un hueco pueden recombinarse, liberando energía, por ejemplo, en forma de calor o luz según el material y el proceso.

### CONDUCTIVIDAD

Una aproximación para la conductividad en campos moderados es:

> [!abstract] FÓRMULA
> 
> $$\sigma=e(n\mu_n+p\mu_p)$$
> 
> - $\sigma$: conductividad (S/m).
> - $n$, $p$: concentraciones de electrones y huecos ($\mathrm{m^{-3}}$).
> - $\mu_n$, $\mu_p$: movilidades ($\mathrm{m^2/(V\cdot s)}$).
> - $e$: magnitud de la carga elemental (C).

Tanto los electrones como los huecos contribuyen a la corriente convencional en la dirección del campo, aunque se muevan en sentidos opuestos. La resistividad es $\rho=1/\sigma$.

## DOPAJE

El **dopaje** consiste en introducir cantidades controladas de otros átomos para modificar las concentraciones de portadores. Un átomo de silicio participa normalmente en cuatro enlaces covalentes.

- **Tipo N:** un dopante donador, como fósforo en silicio, proporciona electrones disponibles con relativa facilidad. Los electrones son los portadores mayoritarios y los huecos, minoritarios.
- **Tipo P:** un dopante aceptor, como boro en silicio, favorece la existencia de huecos. Los huecos son mayoritarios y los electrones, minoritarios.

> [!note] NOTA
> N y P no significan que el material completo tenga carga neta negativa o positiva. El portador móvil y el ion dopante de signo contrario se compensan aproximadamente en el volumen del semiconductor.

## UNIÓN PN

Al poner en contacto una región P con una N, parte de los electrones se difunde hacia P y parte de los huecos hacia N, recombinándose cerca de la unión. Quedan iones dopantes inmóviles: aceptores negativos en P y donadores positivos en N. Se forma una **región de agotamiento** (o de deplexión) con pocos portadores móviles y un campo eléctrico interno que se opone a la difusión adicional.

```text
  region P       agotamiento        region N
huecos (+)      - - - | + + +     electrones (-)
                      <--- E
```

En equilibrio no hay corriente neta: el transporte por difusión y por el campo interno se compensan.

### POLARIZACIÓN DIRECTA

Si se aplica una tensión positiva a P respecto a N, disminuye la barrera de la unión y aumenta la inyección de portadores. La corriente puede crecer considerablemente. Este es el funcionamiento directo de un diodo.

### POLARIZACIÓN INVERSA

Si P está a potencial negativo respecto a N, aumenta la barrera y se ensancha la región de agotamiento. Solo circula normalmente una pequeña corriente de fuga hasta que se alcanza una condición de ruptura, dependiente del dispositivo.

| POLARIZACIÓN | CONEXIÓN EXTERNA | COMPORTAMIENTO                     |
|:------------ |:---------------- |:---------------------------------- |
| Directa      | P a +, N a -     | Mayor conducción                   |
| Inversa      | P a -, N a +     | Corriente pequeña antes de ruptura |

La corriente directa de un diodo no es proporcional a la tensión: no es una resistencia óhmica. En un modelo idealizado puede escribirse $I=I_s(e^{V/(n_d V_T)}-1)$, donde $V_T=k_B T/e$, $I_s$ es la corriente de saturación y $n_d$ el factor de idealidad. El valor de tensión directa depende de la corriente y la temperatura; no existe un umbral universal exacto de 0.7 V.

> [!example] EJEMPLO
> Una fuente ideal de 5 V alimenta un diodo de silicio en serie con una resistencia de 1 kiloohmio. Si en ese punto de trabajo se aproxima la caída del diodo a 0.7 V, quedan 4.3 V en la resistencia y circulan unos 4.3 mA. El valor exacto debe obtenerse de la curva del diodo y sus condiciones.

## RELACIÓN CON OTROS DISPOSITIVOS

La unión PN es fundamental para los [Transistores bipolares (BJT)](bipolar_junction_transistors.md), los transistores JFET y los fotodiodos. Un MOSFET utiliza además un aislante de puerta para controlar electrostáticamente una región de semiconductor. El dopaje permite definir terminales, canales y zonas de aislamiento en circuitos integrados.
