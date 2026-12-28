---
ai: "x"
aliases: ["Control de trabajos en Bash", "Job Control", "Foreground", "Background", "jobs", "fg", "bg", "disown", "nohup"]
author: Mindusting
corrected: false
creationDate: 2026-12-28
headerFile: false
modificationDate: 2026-12-28
rating:
tags: [BashScript, OS/Linux/BASH, Programming]
---

# CONTROL DE TRABAJOS EN BASH

> [!external-link]- REFERENCIAS WEB
> - [Manual de GNU Bash: fundamentos](https://www.gnu.org/software/bash/manual/html_node/Job-Control-Basics.html) #WWW/GNU
> - [Manual de GNU Bash: comandos de control de trabajos](https://www.gnu.org/software/bash/manual/html_node/Job-Control-Builtins.html) #WWW/GNU
> - [GNU Coreutils: nohup](https://www.gnu.org/software/coreutils/manual/html_node/nohup-invocation.html)

> [!seealso]- MIRA TAMBIÉN
> - [Bash Script](../bash.md)
> - [Procesos y subshells](processes.md)
> - [Ejecución asíncrona y wait](asynchronous_execution.md)
> - [Señales y trap](traps.md)
> - [Redirecciones](../io/redirections.md)

> [!important] CONCEPTOS IMPORTANTES
> - ==🟠Ctrl+Z suspende un trabajo; no lo reanuda en segundo plano.==
> - `bg` reanuda en segundo plano y `fg` devuelve el trabajo al primer plano.
> - El builtin `jobs` consulta los trabajos de la instancia actual de Bash.
> - ==🟣Un trabajo en segundo plano sigue asociado a su entorno de ejecución; no se convierte automáticamente en un servicio independiente.==

## DEFINICIÓN

El control de trabajos (*Job Control*) es el conjunto de mecanismos que permite a un shell interactivo gestionar varios trabajos que comparten un terminal. Un trabajo puede ser una orden, una tubería o un grupo de órdenes.

En una sesión normal de Bash interactivo está habilitado por defecto. Los scripts no interactivos suelen tenerlo deshabilitado. Se puede consultar el estado de la opción `monitor` mediante `set -o`, habilitarlo con `set -m` y deshabilitarlo con `set +m`. Los scripts que solo necesitan concurrencia no necesitan habilitar esta opción para utilizar `&`, `$!` y `wait`.

## PRIMER Y SEGUNDO PLANO

### PRIMER PLANO (FOREGROUND)

Un trabajo en primer plano posee el acceso de primer plano del terminal. Bash espera mientras se ejecuta y, en condiciones normales, el trabajo puede recibir entrada desde el teclado.

```bash
sleep 20
```

Hasta que termine o se detenga no aparece un nuevo prompt para introducir órdenes en esa instancia de Bash.

### SEGUNDO PLANO (BACKGROUND)

Un trabajo en segundo plano no impide que Bash devuelva el prompt. La orden puede seguir ejecutándose mientras introducimos otras.

```bash
sleep 20 &
printf 'Bash puede continuar\n'
```

El operador `&` inicia una lista asíncrona, no suspende el proceso. Estos trabajos también pueden escribir en el terminal si las reglas de acceso lo permiten, por lo que su salida puede mezclarse con el prompt.

### ESTADOS DE UN TRABAJO

| ESTADO  | SIGNIFICADO                                                 |
|:------- |:----------------------------------------------------------- |
| Running | Sigue activo; puede estar esperando E/S o tiempo de CPU.    |
| Stopped | Se encuentra suspendido y no progresa hasta que se reanuda. |
| Done    | Ha terminado.                                               |
| Exit N  | Ha terminado con un estado no nulo, según el aviso de Bash. |

Los nombres exactos de las notificaciones dependen del idioma y de cómo termine el trabajo. Bash puede eliminar las entradas terminadas de la tabla después de notificarlas.

```text
                         Ctrl+Z
Primer plano  -------------------------->  Suspendido
      ^                                         |
      | fg                                      | bg
      |                                         v
      +-------------------------------- Segundo plano
                         fg

Primer plano o segundo plano -> Terminado
```

## JOBS

> [!abstract] SINTAXIS
> 
> ```bash
> jobs [options] [jobspec ...]
> ```

```bash
sleep 30 &
jobs -l
```

Salida ilustrativa (los identificadores concretos varían):

```text
[1]+  18452 Running    sleep 30 &
```

- `1`: número de trabajo.
- `+`: trabajo actual; `-` identifica el anterior.
- `18452`: PID mostrado por `jobs -l`.
- `Running`: estado del trabajo.

| OPCIÓN    | DESCRIPCIÓN                                                            |
|:--------- |:---------------------------------------------------------------------- |
| `jobs`    | Lista los trabajos que conoce el shell.                                |
| `jobs -l` | Incluye información sobre los PID.                                     |
| `jobs -p` | Muestra el PID del líder del grupo de cada trabajo.                    |
| `jobs -r` | Muestra los trabajos en ejecución.                                     |
| `jobs -s` | Muestra los trabajos suspendidos.                                      |
| `jobs -n` | Muestra trabajos cuyo estado ha cambiado desde la última notificación. |

### IDENTIFICADORES DE TRABAJO

| SINTAXIS    | DESCRIPCIÓN                             |
|:----------- |:--------------------------------------- |
| `%1`        | Trabajo número 1.                       |
| `%2`        | Trabajo número 2.                       |
| `%%` o `%+` | Trabajo actual.                         |
| `%-`        | Trabajo anterior.                       |
| `%sleep`    | Trabajo cuya orden empieza por `sleep`. |
| `%?sleep`   | Trabajo cuya orden contiene `sleep`.    |

Los dos últimos formatos fallan si coinciden varios trabajos. Antes de utilizar un número, verifica que corresponda al trabajo deseado. En los ejemplos siguientes se supone una sesión nueva en la que el trabajo obtiene el número 1.

## CTRL+Z, BG Y FG

### SUSPENDER UN TRABAJO

Ejecuta `sleep 30` y pulsa Ctrl+Z mientras está en primer plano.

```text
^Z
[1]+  Stopped    sleep 30
```

Normalmente, el controlador del terminal envía `SIGTSTP` a los procesos del grupo de primer plano. La acción predeterminada de esta señal es detenerlos; ciertos programas pueden manejarla o ignorarla. Bash recupera el prompt al detectar la suspensión.

### BG

> [!abstract] SINTAXIS
> 
> ```bash
> bg [jobspec ...]
> ```

```bash
bg %1
jobs
```

Bash reanuda el trabajo suspendido (mediante `SIGCONT`) y permite que continúe en segundo plano. Si se omite el identificador, se selecciona el trabajo actual. Un retorno de éxito de `bg` significa que la reanudación fue aceptada, no que la orden original haya terminado correctamente.

### FG

> [!abstract] SINTAXIS
> 
> ```bash
> fg [jobspec]
> ```

Si el trabajo anterior sigue activo, ejecuta:

```bash
fg %1
```

Bash le devuelve el primer plano del terminal y lo reanuda si estaba detenido. Se queda a la espera y devuelve el estado del trabajo cuando finaliza, o un estado no nulo si se detiene o se produce un error de gestión.

Esto permite establecer una dependencia sin necesidad de poner el trabajo en segundo plano:

```bash
fg %1 && printf 'Trabajo completado con éxito\n'
```

Si lo que se desea es reanudar en segundo plano y esperar desde Bash, puede utilizarse:

```bash
bg %1 && wait -f %1 && printf 'Trabajo completado con éxito\n'
```

La diferencia es que `fg` entrega el terminal al trabajo y `wait` no; el shell queda esperando igualmente en el segundo ejemplo. Consulta [wait](asynchronous_execution.md#WAIT) para conocer sus estados de salida.

## SUSPENDER LISTAS DE COMANDOS

Una lista sin agrupar como esta se ejecuta de forma secuencial en el Bash interactivo:

```bash
sleep 20 && printf 'Segunda orden\n'
```

Si se pulsa Ctrl+Z durante `sleep 20`, en Bash se suspende el trabajo de `sleep`; la lista AND original no sigue esperando normalmente. Bash vuelve al prompt y la orden de la derecha no queda automáticamente programada para ejecutarse cuando se reanude el trabajo.

En ese caso, es posible reconstruir explícitamente la dependencia:

```bash
fg %1 && printf 'Segunda orden\n'
```

Si se sabe desde el principio que se necesita tratar toda una secuencia como un solo trabajo, se puede agrupar en un subshell:

```bash
(
    sleep 20 &&
    printf 'Segunda orden\n'
)
```

Con el control de trabajos habilitado, la agrupación permite suspender y reanudar la secuencia como un trabajo. Para lanzarla directamente en segundo plano, utiliza `) &` al cierre del grupo o sigue la [sintaxis de listas asíncronas](asynchronous_execution.md).

## ENTRADA Y SALIDA DEL TERMINAL

Normalmente un trabajo en segundo plano no puede leer del terminal de control cuando su grupo no está en primer plano. Si lo intenta, el núcleo puede enviar `SIGTTIN` al grupo, suspendiéndolo.

Ejemplo interactivo:

```bash
cat &
```

Después de un instante, `jobs` suele indicar que está detenido por intentar leer del terminal. Si es el trabajo 1, se puede devolver a primer plano con `fg %1`, escribir una línea y pulsar Ctrl+D con la línea vacía para indicar fin de entrada.

Si el trabajo no necesita entrada, puede conectarse a `/dev/null`:

```bash
cat < /dev/null &
```

La salida estándar y la salida de errores no se redirigen por usar `&`. En configuraciones que habilitan `stty tostop`, escribir desde segundo plano también puede detener el grupo mediante `SIGTTOU`. Para trabajos que pueden funcionar sin interacción, suele ser preferible redirigir sus flujos.

## CERRAR BASH Y MANTENER TRABAJOS

Un proceso en segundo plano no necesariamente sobrevive al cierre del terminal. Bash puede enviar `SIGHUP` a sus trabajos al recibir esa señal, y pueden existir reglas adicionales del gestor de sesiones.

### DISOWN

> [!abstract] SINTAXIS
> 
> ```bash
> disown [options] [jobspec ...]
> ```

- `disown %1`: retira el trabajo número 1 de la tabla del shell.
- `disown -h %1`: lo mantiene en la tabla, pero indica que Bash no debe reenviarle `SIGHUP` cuando el shell reciba dicha señal.

Esto no redirige los flujos, no vuelve inmortal al proceso ni lo convierte en un servicio. Si todavía se necesita coordinar el trabajo con `jobs`, `fg` o `wait`, conviene evitar eliminarlo de la tabla prematuramente.

### NOHUP

`nohup` inicia un comando ignorando `SIGHUP`. Por sí solo no lo inicia en segundo plano; para ello se añade `&`. El comando modifica ciertos flujos cuando detecta un terminal; si se necesitan destinos concretos es preferible declararlos expresamente.

```bash
# Ejecutar de forma interactiva en un Bash de pruebas.
if log_file=$(mktemp); then
    nohup bash -c 'sleep 5; printf "Fin\n"' \
        < /dev/null > "$log_file" 2>&1 &
    printf 'Registro: %s\n' "$log_file"
fi
```

El archivo temporal contiene la salida cuando termina. Este ejemplo no depende de la entrada del terminal y deja el registro para su consulta. Se puede eliminar tras leerlo.

`nohup` y `disown` no garantizan la supervivencia ante un cierre de sesión que mate los procesos, la terminación de un servicio o un apagado. Para tareas que requieren una gestión duradera, utiliza mecanismos apropiados de [automatización](../tools/automation.md) o un multiplexor de terminal como `tmux`.

## EJERCICIOS

1. Inicia `sleep 30`, suspéndelo, comprueba su estado y reanúdalo con `bg`. Después, mientras siga activo, tráelo al primer plano.
2. Suspende el primer comando de `sleep 20 && printf 'Fin\n'`. ¿Se ejecuta `printf` al reanudar `sleep` por sí solo? Repite la prueba agrupando la lista entre paréntesis.
3. Ejecuta `cat &` y explica por qué puede aparecer como detenido cuando no lo has suspendido desde el teclado.
