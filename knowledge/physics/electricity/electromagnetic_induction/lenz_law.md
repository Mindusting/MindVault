---
aliases: [Ley de Lenz]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-01 06:23:58
rating:
tags: [Electricity]
---

# LEY DE LENZ

> [!seealso]- MIRA TAMBIÉN
> - [Ley de Faraday](faradays_law.md)
> - [Flujo magnético](magnetic_flux.md)
> - [Espiras, imanes y solenoides](../magnetism/current_loops_and_solenoids.md)

> [!important] CONCEPTOS IMPORTANTES
> - La corriente inducida genera un campo que se opone a la variación del flujo que la origina.
> - El campo inducido no se opone siempre al campo original: se opone a su cambio de flujo.
> - El signo negativo de la ley de Faraday expresa la ley de Lenz.
> - La oposición a la variación es coherente con la conservación de la energía.

## DEFINICIÓN

La **ley de Lenz** determina el sentido de la fem inducida y, si el circuito es conductor y está cerrado, el sentido de la corriente inducida en respuesta a una variación del flujo magnético externo.

$$\mathcal E=-\frac{d\Psi}{dt}$$

Si el flujo externo aumenta en un sentido, el campo producido por la corriente inducida contribuye con flujo en el sentido contrario. Si el flujo externo disminuye, la corriente inducida intenta mantenerlo, generando campo en el mismo sentido que el flujo que está desapareciendo.

## PROCEDIMIENTO

1. Determinar la dirección del campo externo que atraviesa la espira.
2. Decidir si su flujo aumenta, disminuye o permanece constante.
3. Elegir el sentido del campo inducido que se opone a esa variación.
4. Aplicar la regla de la mano derecha de una espira para obtener el sentido de la corriente.

Para una espira observada de frente:

- Campo inducido saliente (hacia el observador): corriente antihoraria.
- Campo inducido entrante (alejándose del observador): corriente horaria.

```text
CAMPO SALIENTE         CAMPO ENTRANTE
. . . . .              x x x x x
corriente              corriente
antihoraria            horaria
```

Los puntos representan un vector que sale de la página; las letras `x` representan uno que entra.

| CAMPO EXTERNO | VARIACIÓN DEL MÓDULO | CAMPO INDUCIDO | CORRIENTE   |
|:------------- |:-------------------- |:-------------- |:----------- |
| Entrante      | Aumenta              | Saliente       | Antihoraria |
| Entrante      | Disminuye            | Entrante       | Horaria     |
| Saliente      | Aumenta              | Entrante       | Horaria     |
| Saliente      | Disminuye            | Saliente       | Antihoraria |

La tabla supone una espira fija, observada de frente, sin otras fuentes de corriente, y un campo externo perpendicular a su plano.

## EJEMPLOS

> [!example] EJEMPLO 1 - IMÁN Y ESPIRA
> Se aproxima el polo norte de un imán a una espira conductora cerrada, a lo largo de su eje. El flujo del imán aumenta. La cara próxima al imán de la espira actúa como un polo norte, por lo que aparece una repulsión. Vista desde el imán, la corriente es antihoraria.
> 
> Si el imán se aleja, el flujo disminuye y se invierte la corriente. La espira tiende a atraer al imán, oponiéndose a su alejamiento.

> [!example] EJEMPLO 2 - DOS ESPIRAS
> Dos espiras concéntricas están en el mismo plano. En la exterior comienza a circular una corriente horaria vista desde arriba. El campo entrante aumenta a través de la interior.
> 
> En la interior se induce una corriente antihoraria que genera un campo saliente. Si la corriente exterior se estabiliza y las espiras no se mueven, deja de haber una fem debida a esa variación.

> [!example] EJEMPLO 3 - CABLE Y ESPIRA
> Un cable horizontal muy largo conduce corriente hacia la derecha. Una espira está debajo del cable, en el plano de la página. Por la regla de la mano derecha, el campo del cable entra en la página en la región de la espira.
> 
> Si la corriente del cable aumenta, el flujo entrante aumenta: la corriente inducida es antihoraria. Si solo movemos la espira paralelamente al cable infinito manteniendo su distancia, el flujo permanece constante y no se induce una fem neta.

## CONSERVACIÓN DE LA ENERGÍA

La corriente inducida puede disipar energía como calor en la resistencia del conductor. Cuando movemos un imán respecto a una espira, debemos realizar trabajo contra la reacción magnética. La energía disipada procede de ese trabajo o de la fuente eléctrica que está causando la variación del campo, no aparece de la nada.
