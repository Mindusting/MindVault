---
aliases: [Conductores y aislantes]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-02 03:57:49
rating:
tags: [Electricity]
---

# CONDUCTORES Y AISLANTES

> [!seealso]- MIRA TAMBIÉN
> - [Carga eléctrica](electric_charge.md)
> - [Ley de Gauss](gauss_law.md)
> - [Potencial eléctrico y diferencia de potencial](electric_potential.md)

> [!important] CONCEPTOS IMPORTANTES
> - Los conductores permiten que sus portadores de carga se desplacen con relativa facilidad.
> - Los aislantes dificultan el transporte de carga, pero pueden polarizarse.
> - En equilibrio electrostático el campo dentro del material conductor es cero.
> - Un conductor en equilibrio electrostático es equipotencial.

## DEFINICIÓN

La capacidad de un material para transportar carga eléctrica depende de la movilidad de sus portadores de carga. En los metales existen electrones que pueden desplazarse por el material. En los aislantes los electrones están más ligados y las cargas no se desplazan libremente a escala macroscópica.

| TIPO                   | COMPORTAMIENTO                                     | EJEMPLOS                   |
|:---------------------- |:-------------------------------------------------- |:-------------------------- |
| Conductor              | Permite transporte de carga con relativa facilidad | Cobre, aluminio            |
| Aislante o dieléctrico | Dificulta el transporte de carga                   | Vidrio, cerámica, plástico |
| Semiconductor          | Conductividad intermedia y controlable             | Silicio                    |

El comportamiento depende, entre otros factores, de la temperatura, la composición y el campo aplicado. Un aislante real no es perfecto.

## CONDUCTORES EN EQUILIBRIO ELECTROSTÁTICO

Si existiera un campo eléctrico dentro del material conductor, los portadores libres experimentarían una fuerza y se moverían. En equilibrio se redistribuyen hasta que el campo total interno es cero.

- La carga neta en exceso reside en las superficies (incluidas las de cavidades si hay cargas internas que inducen una redistribución).
- El potencial es constante a lo largo de un mismo conductor conectado.
- El campo inmediatamente fuera de una superficie es perpendicular a ella. Una componente tangencial movería las cargas.
- En un conductor con corriente y resistencia, no se puede asumir este equilibrio.

## INDUCCIÓN ELECTROSTÁTICA

Una carga positiva próxima a un conductor neutro atrae sus electrones. La zona cercana se vuelve negativa y la lejana positiva; el conductor sigue siendo neutro en conjunto si está aislado.

```text
Carga externa    Conductor aislado
    (+)            [ - - | + + ]
```

Si el conductor se conecta a tierra, puede intercambiar cargas con ella. El proceso de cargar un conductor mediante redistribución y conexión temporal a tierra no requiere tocar el cuerpo cargado.

## POLARIZACIÓN DE UN DIELÉCTRICO

En un aislante, un campo externo puede desplazar ligeramente las cargas ligadas o alinear dipolos moleculares. Esto genera un campo adicional que, en un dieléctrico lineal y homogéneo situado entre placas, reduce el campo interno para una carga libre fija.

> [!abstract] PERMITIVIDAD
> 
> $$\varepsilon=\varepsilon_r\varepsilon_0$$
> 
> - $\varepsilon$: permitividad del medio ($\mathrm{F/m}$).
> - $\varepsilon_r$: permitividad relativa (sin unidades).
> 
> En un medio lineal, homogéneo e ilimitado, la ley de Coulomb usa $k=1/(4\pi\varepsilon)$.

Si el campo supera cierto valor, el aislante puede sufrir una ruptura dieléctrica y volverse conductor. El umbral es un campo (V/m), no un voltaje aislado de la distancia y geometría. El del aire seco suele ser del orden de $3\times10^6\ \mathrm{V/m}$ en condiciones ordinarias, aunque varía.

> [!example] EJEMPLO
> Dos cargas puntuales en un dieléctrico ideal de $\varepsilon_r=4$ experimentan una fuerza cuatro veces menor que en el vacío, si conservan sus cargas y separación.
> 
> $$F_{\mathrm{medio}}=\frac{F_{\mathrm{vacio}}}{4}$$
