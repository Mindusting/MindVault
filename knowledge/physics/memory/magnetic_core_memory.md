---
aliases: ["Memoria de núcleos de ferrita"]
author: Mindusting
corrected: false
creationDate: 2026-12-01 06:04:00
headerFile: false
modificationDate: 2026-12-01 07:04:56
rating:
tags: [Memory]
---

# MEMORIA DE NÚCLEOS DE FERRITA

> [!seealso]- MIRA TAMBIÉN
> - [Materiales magnéticos e histéresis](magnetic_materials.md)
> - [Escritura y lectura magnética](magnetic_recording.md)
> - [Características de los dispositivos de memoria](memory_characteristics.md)
> - [Ley de Faraday](../electricity/electromagnetic_induction/faradays_law.md)
> - [Memoria dinámica de acceso aleatorio (DRAM)](dram.md)

> [!important] CONCEPTOS IMPORTANTES
> - La memoria de ferrita utiliza pequeños núcleos magnéticos toroidales.
> - La histéresis permite conservar dos estados de magnetización remanente.
> - La escritura clásica se realiza mediante corrientes coincidentes en filas y columnas.
> - La lectura clásica es destructiva y requiere restaurar el dato.

## DEFINICIÓN

La **memoria de núcleos magnéticos** (*magnetic core memory*) almacena bits en pequeños anillos de material magnético, normalmente ferrita. Los núcleos están dispuestos en una matriz atravesada por conductores que permiten seleccionar, magnetizar y leer cada núcleo. Fue una tecnología importante de memoria principal antes de las memorias semiconductoras.

La ferrita adecuada presenta un ciclo de histéresis con dos estados de remanencia bien diferenciados. La magnetización se orienta a lo largo del anillo en uno de dos sentidos. Por convenio, uno puede representar `0` y el otro `1`.

```text
  nucleo 0                  nucleo 1
    .----<----.               .---->----.
   /           \             /           \
   v           ^             ^           v
   \           /             \           /
    '---->----'               '----<----'
```

La magnetización circula alrededor del toroide; no es necesario asignar un polo norte visible a un extremo del anillo. La remanencia permite conservar información incluso sin alimentación.

## MATRIZ DE NÚCLEOS

En un esquema clásico de corrientes coincidentes, los conductores de filas y columnas atraviesan núcleos. Cada núcleo se identifica mediante la intersección de una fila y una columna.

```text
            columnas Y
            Y0  Y1  Y2
             |   |   |
 fila X0 --- (o)-(o)-(o) ---
             |   |   |
 fila X1 --- (o)-(X)-(o) ---
             |   |   |
 fila X2 --- (o)-(o)-(o) ---
             |   |   |
               X1,Y1 seleccionado
```

El dibujo es conceptual: los conductores pasan por el interior de los toroides. Existen además líneas de detección y, según el diseño, de inhibición. La selección por intersección reduce el número de conexiones necesarias para acceder a las celdas.

## ESCRITURA MEDIANTE CORRIENTES COINCIDENTES

Cada conductor seleccionado produce un campo magnético en los núcleos que atraviesa. Se elige una corriente tal que el campo producido por una única línea sea insuficiente para invertir el estado de los núcleos. En la intersección seleccionada, los campos de ambas líneas se suman y permiten invertir la magnetización.

En una aproximación simplificada, si $H_w$ es el campo requerido para una inversión fiable y $H_h$ el producido por cada línea:

$$H_h<H_w,\qquad 2H_h>H_w$$

Se necesita un margen suficiente frente a variaciones entre núcleos, temperatura y pulsos anteriores. El valor real requerido no coincide necesariamente con la coercitividad nominal de una gráfica de laboratorio.

> [!example] EJEMPLO CONCEPTUAL
> Supongamos que un núcleo requiere un campo de 100 A/m para invertir su estado dentro del modelo de umbral. Una línea produce 60 A/m. Los núcleos atravesados por una sola línea reciben 60 A/m y no se invierten; la intersección recibe 120 A/m y puede cambiar de estado. Invirtiendo los sentidos adecuados de las corrientes puede escribirse la magnetización opuesta.

En matrices reales, las líneas de inhibición pueden impedir una inversión durante la escritura de determinados bits. Pueden utilizarse varios planos de núcleos para almacenar distintos bits de una palabra.

## LECTURA DESTRUCTIVA

Un método clásico de lectura aplica un pulso que intenta colocar el núcleo en un estado conocido, por ejemplo `0`. Si previamente estaba en `1`, su magnetización se invierte y se produce una variación importante de flujo magnético. Si ya estaba en `0`, el cambio de flujo es mucho menor.

Una línea de detección recoge la fem inducida de acuerdo con Faraday:

$$\mathcal E=-N\frac{d\Phi}{dt}$$

La electrónica distingue un pulso de inversión de las señales menores asociadas a otros cambios de flujo. El valor previo se recupera, pero el núcleo ha quedado en el estado de lectura.

| ESTADO ANTERIOR | ESTADO FORZADO EN LECTURA | SEÑAL DE INVERSIÓN | DATO RECUPERADO |
|:--:|:--:|:--:|:--:|
| `0` | `0` | No | `0` |
| `1` | `0` | Sí | `1` |

Si se ha leído un `1`, es necesario reescribirlo. Por ello, la operación de lectura suele incluir una restauración automática. Esta lectura destructiva no se debe confundir con el efecto fotoeléctrico ni con el principio de incertidumbre cuántico: es una consecuencia del mecanismo de lectura empleado.

## COMPARACIÓN CON DRAM

Ambas memorias pueden necesitar restaurar el dato tras la lectura, pero su almacenamiento físico es diferente.

| PROPIEDAD | FERRITA | DRAM |
|:--|:--|:--|
| Estado | Magnetización remanente | Carga de condensador |
| Retención sin alimentación | No volátil | Volátil |
| Refresco periódico | No necesario en operación normal | Necesario |
| Restauración tras lectura | Sí, en diseño clásico | Sí, mediante amplificador de detección |
| Fabricación | Núcleos y conductores | Circuito integrado semiconductor |

> [!note] NOTA
> Aunque fue utilizada como RAM principal, la memoria de ferrita es no volátil. RAM significa memoria de acceso aleatorio, no necesariamente memoria que pierde datos al apagar el equipo.
